# Proyecto de Gestión de Tickets PanalSuite (Frontend)
- Observaciones
--
Emulacion funcional exclusivamente en API <= 36

## Intregrantes

- [Jose Corredor](https://github.com/MementoMoriReload)
- [Matias Yanac](https://github.com/Matiasdyv)

## Información General

### Arquitectura
 Base de Datos MySQL **panalsuite_db** → Panalsuite (Puerto 8081) → api-gateway-base (Puerto 8080) → Frontend Kotlin


### Instrucciones de instalación paso a paso
    
  - Clona el repositorio Backend: git clone https://github.com/MementoMoriReload/Backend_Proyecto_Corredor_Yanac

  - Inicia MySQL (en XAMPP, botón Start en la fila MySQL). La base panalsuite_db se creará automáticamente.

  - En la carpeta Panalsuite   (Puerto 8081) ejecuta:  
      ```http
      .\mvnw.cmd spring-boot:run.
      ```



  - En la carpeta api-gateway-base (Puerto 8081) ejecuta: 
    ```http
    .\mvnw.cmd spring-boot:run.
      ```

  - Clona el repositorio Frontend: git clone https://github.com/MementoMoriReload/Proyecto_Corredor_Yanac

  - Utilizar emuladores con nivel de API <= 36

  - Runnear la APP    

### Documentación Swagger

[Panalsuite Swagger](http://localhost:8081/doc/swagger-ui/index.html#/)

### Roles
- Administrador (ADMIN)
- Gerente (MANAGER) 
- Supervisor (SUPERVISOR)
- Resolutor (RESOLVER)  
- Solicitante (REQUESTER)


## Endpoints

#### AuthController
#### Login

```http
  POST /auth/login
```

| Parameter | Type     | Description                |
| :-------- | :------- | :------------------------- |
| `email` | `string` | **Required**. Correo|
| `password` | `string` | **Required**. Contraseña|

#### UserController
#### Get all Users

```http
  GET /api/v1/user
```

#### Get User by ID

```http
  GET /api/v1/user/{id}
```
| Parameter | Type     | Description                |
| :-------- | :------- | :------------------------- |
| `userId` | `Long` | **Required**. Id de usuario |


#### Post User

```http
  POST /api/v1/user/
```

| Parameter | Type     | Description                |
| :-------- | :------- | :------------------------- |
| `name` | `string` | **Required**. Nombre|
| `email` | `string` | **Required**. Correo|
| `password` | `string` | **Required**. Contraseña|
| `department` | `string` |  Correo|
| `Role` | `UserRole(Enum)` |  Rol|

#### Update User Role

```http
  PATCH /api/v1/user/{id}/role
```

| Parameter | Type     | Description                |
| :-------- | :------- | :------------------------- |
| `Role` | `UserRole(Enum)` |  **Required**. Rol|

#### Delete User by ID

```http
  DELETE /api/v1/user/{id}/
```

| Parameter | Type     | Description                |
| :-------- | :------- | :------------------------- |
| `userId` | `Long` | **Required**. Id de usuario |

#### TicketController
#### Get all Tickets
```http
  GET /api/v1/ticket
```
#### Get Ticket by ID

```http
  GET /api/v1/ticket/{id}
```
| Parameter | Type     | Description                |
| :-------- | :------- | :------------------------- |
| `ticketId` | `Long` | **Required**. Id de ticket |

#### Post Ticket

```http
  POST /api/v1/ticket/
```

| Parameter | Type     | Description                |
| :-------- | :------- | :------------------------- |
| `title` | `string` | **Required**. Titulo|
| `description` | `string` | **Required**. Descripcion|
| `location` | `string` | **Required**. Ubicación|
| `category` | `TicketCategory(Enum)` | **Required**. Categoria|
| `priority` | `TicketPriority(Enum)` | Prioridad|
| `requesterId` | `Long` | **Required**. ID del solicitante del Ticket|
| `assignedID` | `Long` | ID del resolutor asignado al Ticket|


#### Post Ticket comment

```http
  POST /api/v1/ticket/{id}/comment
```

| Parameter | Type     | Description                |
| :-------- | :------- | :------------------------- |
| `author` | `string` | **Required**. Autor|
| `Text` | `string` | **Required**. Contenido del comentario|

#### Update Ticket Status

```http
  PATCH /api/v1/user/{id}/role
```

| Parameter | Type     | Description                |
| :-------- | :------- | :------------------------- |
| `status` | `TicketStatus(Enum)` |  **Required**. Estado|

#### Assign Ticket Resolver

```http
  PATCH /api/v1/user/{id}/assign
```

| Parameter | Type     | Description                |
| :-------- | :------- | :------------------------- |
| `assignedId` | `Long` | ID del resolutor asignado al Ticket|

#### Delete Ticket by Id 

```http
  DELETE /api/v1/ticket/{id}/
```

| Parameter | Type     | Description                |
| :-------- | :------- | :------------------------- |
| `ticketId` | `Long` | **Required**. Id de ticket |

## Diagramas
![Arquitectura](https://github.com/MementoMoriReload/Backend_Proyecto_Corredor_Yanac/blob/main/Diagramas/DiagramaDeArquitectura.png?raw=true)
![Flujos](https://github.com/MementoMoriReload/Backend_Proyecto_Corredor_Yanac/blob/main/Diagramas/DiagramaDeFlujo.png?raw=true)

##

![Logo](https://thumb.wikimedia.org/wikipedia/commons/thumb/a/aa/Logo_DuocUC.svg/1280px-Logo_DuocUC.svg.png?utm_source=es.wikipedia.org&utm_campaign=index&utm_content=thumbnail)

