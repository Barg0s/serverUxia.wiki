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