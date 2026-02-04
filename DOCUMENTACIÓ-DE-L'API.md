## API ENDPOINTS

### AUTENTICACION ADMIN

`POST /api/admin/usuaris/login`
Login para administradores:
**Request:**

```json
{
  "email": "admin@example.com",
  "password": "password"
}
```

**Response (200 OK):**

```json
{
  "status": "OK",
  "message": "Usuari autenticat correctament",
  "data": {
    "token": "ADMIN1234567890TOKEN"
  }
}
```

**Response (401 Error):**

```json
{
  "status": "ERROR",
  "message": "Credencials incorrectes"
}
```
### Gestión de Usuarios

#### `GET /api/admin/usuaris`

Lista todos los usuarios registrados. **Requiere autenticación**.

**Headers:**

```
Authorization: Bearer <token>
```

**Response (200 OK):**

```json
{
  "status": "OK",
  "message": "Usuaris obtinguts correctament",
  "data": [
    {
      "id": 1,
      "nickname": "admin",
      "email": "admin@example.com",
      "telefon": "123456789",
      "role": "admin",
      "validat": false
    }
  ]
}
```

---

### 📱 Registro y Validación (App Móvil)

#### `POST /api/registrar`

Registra un nuevo usuario desde la app móvil.

**Request:**

```json
{
  "nickname": "usuario1",
  "telefon": "600123456"
}
```

**Response (200 OK):**

```json
{
  "status": "OK",
  "message": "Usuari registrat correctament",
  "data": {
    "id": 2,
    "nickname": "usuario1",
    "telefon": "600123456",
    "validat": false
  }
}
```

---

#### `POST /api/validar`

Valida el teléfono del usuario (simulado).

**Request:**

```json
{
  "telefon": "600123456",
  "codi": "1234"
}
```

**Response (200 OK):**

```json
{
  "status": "OK",
  "message": "Usuari validat correctament",
  "data": {
    "id": 2,
    "validat": true,
    "api_key": "TOKEN123456789"
  }
}
```

---

#### `GET /api/perfil`

Obtiene el perfil del usuario autenticado.

**Headers:**

```
Authorization: Bearer <api_key>
```

**Response (200 OK):**

```json
{
  "status": "OK",
  "message": "Perfil obtingut correctament",
  "data": {
    "id": 2,
    "nickname": "usuario1",
    "telefon": "600123456",
    "validat": true
  }
}
```

---

### 🖼️ Análisis de Imágenes (IA)

#### `POST /api/analitzar-imatge`

Envía una imagen para ser analizada por el modelo de IA.

**Headers:**

```
Authorization: Bearer <api_key>
```

**Request:**

```json
{
  "image": "base64_encoded_image_data",
  "prompt": "Descriu aquesta imatge",
  "model": "qwen2.5vl:7b"
}
```

**Response (200 OK):**

```json
{
  "status": "OK",
  "message": "Imatge analitzada correctament",
  "data": {
    "description": "La imagen muestra un paisaje montañoso...",
    "tags": ["montaña", "naturaleza", "paisaje"],
    "processing_time": "2.3s",
    "model_used": "qwen2.5vl:7b"
  }
}
```