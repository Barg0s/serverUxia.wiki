## ARQUITECTURA GENERAL

El proyecto UXIA se trata de un sistema de acompañamiento por exposiciones basado en un dispositivo wearable, en este caso unas gafas inteligentes que dispondrán de cámara y altavoces, para que nos vaya explicando lo que estamos viendo. La imagen de la cámara se enviará, mediante una app móvil, a los servidores del centro, donde disponemos de motores de IA

<img width="918" height="618" alt="image" src="https://github.com/user-attachments/assets/ec5002b7-c5e0-492b-bfaf-423350f7b68b" />

## ESTRUCTURA DEL PROYECTO
## 📁 Estructura del Proyecto

```
serverUxia/
├── src/
│   ├── server.js           # Punto de entrada principal
│   ├── config/
│   │   └── database.js     # Conexión a MySQL con Sequelize
│   ├── routes/
│   │   └── api.js          # Definición de endpoints
│   ├── middleware/
│   │   └── auth.js         # Verificación de tokens
│   ├── models/
│   │   ├── index.js        # Exporta todos los modelos
│   │   ├── User.js         # Modelo de usuario
│   │   ├── AnalysisRequest.js
│   │   └── Response.js
│   └── utils/
│       └── response.js     # Helper para respuestas JSON
├── .env                    # Variables de entorno
├── package.json
```


## DIAGRAMA DE LA BD
<img width="1053" height="514" alt="image" src="https://github.com/user-attachments/assets/a5fd1187-c089-43ba-9280-a262365b5865" />

## DESCRIPCIO DE LES TAULES
### Tabla `Users`

Almacena usuarios del sistema (tanto administradores como usuarios móviles).

| Campo        | Tipo    | Descripción                                            |
| :----------- | :------ | :------------------------------------------------------ |
| `id`       | INTEGER | Identificador único, auto-incremental                  |
| `nickname` | STRING  | Nombre visible del usuario                              |
| `email`    | STRING  | Correo electrónico (único), usado para login de admin |
| `password` | STRING  | Contraseña hasheada                                    |
| `telefon`  | STRING  | Número de teléfono para validación                   |
| `role`     | ENUM    | `admin` (acceso total) o `normal` (usuario móvil)  |
| `api_key`  | STRING  | Token de sesión activo                                 |
| `validat`  | BOOLEAN | `true` si el usuario ha validado su teléfono         |
| `tos`      | BOOLEAN | `true` si ha aceptado términos de servicio           |

### Tabla `AnalysisRequests`

Registra las solicitudes de análisis de imagen enviadas por usuarios.

| Campo         | Tipo     | Descripción                       |
| :------------ | :------- | :--------------------------------- |
| `id`        | INTEGER  | Identificador único               |
| `userId`    | INTEGER  | FK → Users.id (quién solicitó)  |
| `imageId`   | STRING   | Ruta o UUID de la imagen analizada |
| `timestamp` | DATETIME | Momento de la solicitud            |

### Tabla `Responses`

Almacena las respuestas del modelo de IA para cada análisis.

| Campo              | Tipo    | Descripción                    |
| :----------------- | :------ | :------------------------------ |
| `id`             | INTEGER | Identificador único            |
| `requestId`      | INTEGER | FK → AnalysisRequests.id       |
| `description`    | TEXT    | Descripción generada por la IA |
| `tags`           | TEXT    | Etiquetas en formato JSON       |
| `processingTime` | STRING  | Tiempo que tardó el análisis  |
| `modelUsed`      | STRING  | Modelo de IA utilizado          |

