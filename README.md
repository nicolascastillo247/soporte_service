# Microservicio Soporte (soporte_service)

Microservicio del sistema **EcoMarket SPA** encargado de la gestion de tickets de soporte. Permite a los usuarios crear tickets, listarlos, consultarlos y cerrarlos, validando que el usuario exista en el microservicio de Usuario.

## Tecnologias

- Java 25
- Spring Boot 4.1.0
- Spring Data JPA
- MySQL (produccion) / H2 (pruebas)
- Lombok
- Maven

## Puerto

```
9091
```

## Estructura del paquete

`com.example.soporte_service`

## Modelo de datos

### Entidad: Soporte (tabla `soporte`)

| Campo | Tipo | Descripcion |
|---|---|---|
| idSoporte | Long | Identificador, autogenerado |
| idUsuario | Long | Referencia al usuario que abre el ticket, debe ser valido (obligatorio) |
| asunto | String | Asunto del ticket (obligatorio) |
| descripcion | String | Descripcion del problema, hasta 1000 caracteres (obligatorio) |
| estado | boolean | `true` = ticket abierto, `false` = ticket cerrado |

### DTO: UsuarioDTO

Datos que se reciben de Usuario: `idUsuario`, `nombre`, `apellido`.

## Endpoints

Ruta base: `/api/v1/soporte`

| Metodo | Ruta | Descripcion | Respuestas |
|---|---|---|---|
| POST | `/api/v1/soporte` | Crea un ticket (valida el usuario, estado queda en abierto) | 200 OK / 404 NOT FOUND / 409 CONFLICT |
| GET | `/api/v1/soporte` | Lista todos los tickets | 200 OK / 404 NOT FOUND |
| GET | `/api/v1/soporte/{id}` | Obtiene un ticket por id | 200 OK / 404 NOT FOUND |
| PUT | `/api/v1/soporte/{id}/cerrar` | Cierra un ticket (estado pasa a cerrado) | 200 OK / 404 NOT FOUND |

## Logica destacada

- Al crear un ticket, se valida contra el microservicio de Usuario que el `idUsuario` exista. Si no existe, responde 404. Si el servicio de Usuario no responde, responde 409 CONFLICT.
- Un ticket nuevo siempre nace con `estado = true` (abierto).
- Cerrar un ticket cambia su `estado` a `false`.

## Comunicacion con otros microservicios

Mediante `RestTemplate`:

- **Usuario** (`http://localhost:8081/api/v1/usuarios/{idUsuario}`): valida la existencia del usuario antes de crear el ticket.


## Como ejecutar las pruebas

```bash
./mvnw test
```

Las pruebas usan H2 en memoria (perfil `test`). Incluye pruebas unitarias del service (Mockito), del controller (`@WebMvcTest`) y de integracion (`@SpringBootTest` con H2).
