## ARQUITECTURA GENERAL

El projecte UXIA es tracta d’un sistema ­d’acompanyament per exposicions basat en un dispositiu wearable, en aquest cas unes ulleres intel·ligents que disposaran de càmera i altaveus, per tal que ens vagi explicant què estem veient. La imatge de la càmera s’enviarà, mitjançant una app mòbil, als servidors del centre, on disposem de motors de IA

<img width="918" height="618" alt="image" src="https://github.com/user-attachments/assets/ec5002b7-c5e0-492b-bfaf-423350f7b68b" />

## DIAGRAMA DE LA BD
erDiagram
    USERS {
        int id PK "Auto-increment"
        string nickname "Nombre de usuario"
        string email UK "Único, para login admin"
        string password "Hasheada con bcrypt"
        string telefon "Validación móvil"
        enum role "admin | normal"
        string api_key "Token de sesión"
        boolean validat "¿Teléfono validado?"
        boolean tos "Términos aceptados"
        datetime createdAt
        datetime updatedAt
    }
    
    ANALYSIS_REQUESTS {
        int id PK "Auto-increment"
        int userId FK "Usuario que solicita"
        string imageId "Path o UUID de imagen"
        datetime timestamp "Fecha de solicitud"
    }
    
    RESPONSES {
        int id PK "Auto-increment"
        int requestId FK "Petición asociada"
        text description "Descripción IA de imagen"
        text tags "Etiquetas JSON"
        string processingTime "Tiempo de proceso"
        string modelUsed "Modelo IA usado"
    }
    
    USERS ||--o{ ANALYSIS_REQUESTS : "hace"
    ANALYSIS_REQUESTS ||--|| RESPONSES : "genera"


