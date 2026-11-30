# Nébula Rent: correcciones del 29 de noviembre de 2026 y guía de ejecución

Este documento resume los fallos encontrados al revisar el proyecto completo, las correcciones aplicadas y los pasos para levantar todo el sistema en un clúster local de Kubernetes.

## Resumen de la revisión

El proyecto cumple los requisitos del taller: BFF con GraphQL, comunicación por gRPC, Kafka y REST, cinco lenguajes, cuatro motores de base de datos, un Dockerfile por servicio, despliegue en Kubernetes, cobertura sobre el 60 % y un pipeline por repositorio.

El flujo completo (crear piloto, reservar, pagar y ver la reserva en `APROBADO`) funcionó en el clúster kind. Al reiniciar Docker aparecieron fallos de arranque que se corrigen en los parches de la carpeta [`parches/`](parches).

## Problemas encontrados y correcciones

| # | Repositorio | Problema | Corrección |
|---|---|---|---|
| 1 | `nebula-bff` | El BFF se conectaba a Kafka solo al arrancar. Si Kafka aún no estaba listo, `pagarReserva` fallaba hasta reiniciar el pod. Como `/health` seguía en "ok", Kubernetes no lo reiniciaba. | Nueva clase `PagosKafkaReconectable`: si no hay conexión, se vuelve a intentar en el siguiente pago. Si la conexión falla, el productor se cierra para no dejarlo abierto. |
| 2 | `nebula-pagos` | El constructor de `MongoCobroRepositorio` creaba un índice de forma síncrona. Si MongoDB no respondía en 30 s, el proceso terminaba con una excepción no controlada. Se observaron 13 reinicios. | El índice se crea en la primera operación que logra conectarse. El servicio arranca aunque Mongo todavía no esté disponible. |
| 3 | `nebula-pagos` | Si un mensaje de Kafka fallaba por un error transitorio (Mongo o Reservas caídos), el consumidor no volvía a ese mensaje. El pago quedaba `PENDIENTE` hasta reiniciar el pod. | Tras un error, el consumidor hace `Seek` al mensaje fallido y lo reintenta cada 2 s. Los mensajes con JSON inválido se siguen descartando, así que no se reintentan indefinidamente. |
| 4 | `nebula-clima-mcp` | El endpoint `FLR` de NASA DONKI responde 404, y el fallo es del lado de la NASA. Sin datos, la ruta se informaba como "Ventana despejada", lo que es engañoso. | Cuando `origen` es `SIN_DATOS`, la recomendación indica que el riesgo no pudo evaluarse. El despegue sigue autorizado para no bloquear las reservas. |
| 5 | `nebula-infra` | Los manifiestos usaban `ghcr.io/nebula-rent/...`, pero los pipelines publican en `ghcr.io/nachitopopwine/...`. El job `e2e-kind` no podía descargar las imágenes. | Se renombraron las imágenes en `k8s/base`, en el overlay local y en `deploy-local.sh`. El job `e2e-kind` crea un secreto de descarga a partir de `secrets.GHCR_TOKEN`. |
| 6 | `nebula-infra` | Pagos arrancaba antes que MongoDB al levantar el clúster en frío. | Se agregó el `initContainer` `esperar-mongodb`, que espera con `mongosh` hasta que Mongo responde. |
| 7 | `nebula-infra` | Al reiniciar el nodo, Pilotos terminaba sin PostgreSQL y Reservas sin MySQL, y nginx (Frontend) no iniciaba porque no resolvía `bff` (`host not found in upstream`). Se observaron hasta 3 reinicios con `Error/1` por pod. | Se agregaron los `initContainers` `esperar-postgres` (`pg_isready`), `esperar-mysql` (`mysqladmin ping`) y `esperar-dns-bff` (`getent hosts bff`). Usan imágenes que el clúster ya tiene. |

En este repositorio también se actualizó el mensaje final de `publicar-repos.sh` con el nuevo nombre de las imágenes.

### Pruebas realizadas

| Componente | Resultado |
|---|---|
Las seis suites se ejecutaron con los parches aplicados, igual que en su pipeline:

| Componente | Resultado |
|---|---|
| BFF | `ruff` sin errores, 34 tests aprobados, cobertura 98,28 % |
| Pilotos | `go vet` sin errores, tests con PostgreSQL real, cobertura 94,0 % |
| Reservas | `mvn verify` aprobado, cobertura 95,0 % de líneas |
| Pagos | 25 tests aprobados, cobertura 96,5 % de líneas |
| Clima MCP | `tsc` sin errores, 40 tests aprobados, cobertura 98,4 % |
| Frontend | `tsc` sin errores, 12 tests aprobados, cobertura 100 % |
| Infra | `kubectl apply --dry-run=server` sin errores |

`deploy-local.sh` construyó las seis imágenes desde cero y desplegó el sistema en 2 min 21 s.

En el clúster kind se probaron estos escenarios:

- **Reinicio en frío del nodo** (`docker restart nebula-control-plane`, equivalente a reiniciar Docker): todos los pods quedaron listos en 78 s con un solo reinicio cada uno, el del propio nodo, y sin terminaciones con error. Después, sin intervención manual, el flujo piloto → reserva → pago llegó a `APROBADO` en unos 3 s.
- **Kafka caído al iniciar el BFF:** con Kafka detenido, el pago devolvió un error claro. Al volver Kafka, el pago llegó a `APROBADO` sin reiniciar el BFF.
- **MongoDB y Pagos reiniciados a la vez:** Pagos esperó en `Init` y arrancó sin reinicios.
- **MongoDB caído durante un pago:** el pago quedó `PENDIENTE`. Al volver Mongo, Pagos reintentó el mensaje y la reserva pasó a `APROBADO`.
- **NASA sin datos:** `evaluarRuta` devolvió la nueva recomendación.

## Aplicar los parches

Los parches de [`parches/`](parches) deben aplicarse en el repositorio de cada servicio. Se generaron sobre el código del commit `dd54e3f`, que coincide con las imágenes desplegadas. Si un repositorio tiene commits posteriores, usar `git apply -3` para resolver diferencias.

```bash
git clone --recurse-submodules https://github.com/nachitopopwine/Nebula-Rent.git
cd Nebula-Rent

for repo in nebula-bff nebula-clima-mcp nebula-pagos nebula-infra; do
  (cd "$repo" && git checkout main && git pull && git apply "../parches/$repo.patch" \
    && git add -A && git commit -m "Corregir arranque y reintentos (revisión 29-11-2026)" && git push)
done

# Registrar los nuevos commits de los submódulos en el repositorio principal
git add nebula-bff nebula-clima-mcp nebula-pagos nebula-infra
git commit -m "Actualizar submódulos con las correcciones de arranque"
git push
```

Para usar el job manual `e2e-kind` de `nebula-infra`, crear en ese repositorio el secreto `GHCR_TOKEN`: un token de GitHub con permiso `read:packages`.

## Cómo echar a correr todo

### Requisitos

| Herramienta | Uso |
|---|---|
| Docker Desktop (o Docker Engine) | Construir las imágenes y ejecutar kind |
| [kind](https://kind.sigs.k8s.io/) 0.20 o superior | Clúster local de Kubernetes |
| kubectl | Aplicar los manifiestos |
| Git con acceso a los ocho repositorios | Clonar los submódulos |
| Bash | En Windows, usar Git Bash o WSL |

Se recomienda asignar a Docker al menos 8 GB de memoria, porque el clúster ejecuta Kafka, cuatro bases de datos y seis servicios.

### 1. Clonar el proyecto

```bash
git clone --recurse-submodules https://github.com/nachitopopwine/Nebula-Rent.git
cd Nebula-Rent
```

En una copia existente, ejecutar `git submodule update --init --recursive`. Si los submódulos quedan vacíos, la cuenta de GitHub no tiene acceso a los repositorios privados.

### 2. Levantar el clúster

```bash
cd nebula-infra
./deploy-local.sh
```

El script realiza estos pasos:

1. Crea el clúster kind `nebula` con los puertos 80 y 443 expuestos, si no existe.
2. Instala el controlador ingress-nginx.
3. Construye las seis imágenes (`ghcr.io/nachitopopwine/<servicio>:local`) y las carga en kind.
4. Aplica `k8s/overlays/local`: namespace, configuración, PostgreSQL, MySQL, MongoDB, Redis, Kafka, el job de tópicos, los servicios y el Ingress.
5. Espera a que todos los Deployments estén listos.

La primera vez tarda varios minutos, porque compila Go, Java, .NET, Python y dos proyectos Node.

Para comprobar el estado:

```bash
kubectl -n nebula-rent get pods
```

Todos los pods deben estar en `Running` y `kafka-topics` en `Completed`.

### 3. Abrir la aplicación

- Frontend: <http://nebula.localhost>
- GraphQL: <http://nebula.localhost/graphql>

Los navegadores modernos resuelven `*.localhost` a `127.0.0.1` sin configuración. Si no ocurre, agregar `127.0.0.1 nebula.localhost` al archivo hosts (`C:\Windows\System32\drivers\etc\hosts` en Windows o `/etc/hosts` en Linux y macOS).

Alternativa sin Ingress:

```bash
kubectl -n nebula-rent port-forward svc/frontend 8080:80   # http://localhost:8080
kubectl -n nebula-rent port-forward svc/bff 8000:8000      # http://localhost:8000/graphql
```

### 4. Probar el flujo completo por GraphQL

```bash
G=http://nebula.localhost/graphql

# Naves y pilotos
curl -s $G -H 'Content-Type: application/json' \
  -d '{"query":"{ naves { id nombre } pilotos(limite:3) { id nombre licencia } }"}'

# Crear una reserva (usar un id de piloto de la consulta anterior)
curl -s $G -H 'Content-Type: application/json' \
  -d '{"query":"mutation { crearReserva(input:{pilotoId:\"<ID_PILOTO>\", naveId:\"NV-001\", destino:\"Luna\", dias:2}) { reserva { id montoTotal estadoPago } evaluacionRuta { riesgo recomendacion } } }"}'

# Pagar la reserva
curl -s $G -H 'Content-Type: application/json' \
  -d '{"query":"mutation { pagarReserva(reservaId:\"<ID_RESERVA>\", tokenTarjeta:\"tok_visa_ok\") { estado mensaje } }"}'

# Consultar el estado del pago a los pocos segundos: debe quedar APROBADO
curl -s $G -H 'Content-Type: application/json' \
  -d '{"query":"{ reserva(id:\"<ID_RESERVA>\") { estado estadoPago } }"}'
```

### 5. Detener y volver a levantar

- **Detener:** cerrar Docker Desktop o ejecutar `docker stop nebula-control-plane`. Los datos quedan en los volúmenes.
- **Reanudar:** iniciar Docker. El clúster vuelve solo y, con las correcciones, los servicios se recuperan sin reinicios manuales.
- **Redesplegar tras cambiar código:** volver a ejecutar `./deploy-local.sh` y luego `kubectl -n nebula-rent rollout restart deploy`. El reinicio es necesario porque las imágenes conservan la etiqueta `:local`: sin él, Kubernetes ve el Deployment `unchanged` y los pods siguen con la imagen anterior.
- **Eliminar todo:** `kind delete cluster --name nebula`.

### Ejecutar las pruebas de un servicio

| Servicio | Comando (dentro de su carpeta) |
|---|---|
| nebula-bff | `pip install -r requirements-dev.txt && bash scripts/gen_proto.sh && pytest` |
| nebula-pilotos | `make cover` (requiere `protoc` y PostgreSQL en `TEST_DATABASE_URL`) |
| nebula-reservas | `mvn -B verify` |
| nebula-pagos | `dotnet test tests/NebulaPagos.Tests` |
| nebula-clima-mcp | `npm install && npm run test:cov` |
| nebula-frontend | `npm install && npm run test:cov` |

Cada comando falla si la cobertura baja del 60 %.

## Problemas conocidos

- **Docker Hub inestable.** Si `docker build` falla al descargar `python:3.12-slim` u otras imágenes base con `httpReadSeeker: failed open`, usar el espejo de Google y volver a etiquetar la imagen:
  ```bash
  docker pull mirror.gcr.io/library/python:3.12-slim
  docker tag mirror.gcr.io/library/python:3.12-slim python:3.12-slim
  ```
- **NASA DONKI `FLR` responde 404.** Es un fallo externo. Mientras dure, el clima aparece con `origen: SIN_DATOS` y riesgo `BAJO`, por lo que no se puede demostrar el bloqueo por riesgo `EXTREMO` con datos reales.
- **Crear reservas requiere Kafka.** Reservas publica `reservas.creadas` al confirmar. Si Kafka está caído, la mutación `crearReserva` responde "El servicio de reservas no está disponible".
