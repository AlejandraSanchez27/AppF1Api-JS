# AppF1API

Aplicación móvil Android y API REST para consultar información actual de Fórmula 1.

La aplicación permite visualizar:

- Clasificación actual del campeonato
- Puntos de pilotos
- Victorias por piloto
- Información de pilotos
- Próxima carrera del calendario

## Tecnologías

### Backend
- Node.js
- Express
- PostgreSQL

### Android
- Kotlin
- Jetpack Compose
- Retrofit



# Configuración Backend

## 1. Instalar dependencias

```bash
cd backend
npm install
```

## 2. Configurar variables de entorno

Copiar:

```bash
.env.example
```

a:

```bash
.env
```

y completar las variables necesarias.

## 3. Crear base de datos

Crear una base de datos PostgreSQL y ejecutar:

```sql
schema.sql
```

para generar las tablas iniciales.

## 4. Ejecutar servidor

```bash
npm run dev
```

Servidor disponible en:

```text
http://localhost:3000
```

---

# Configuración Android

## Cambiar BASE_URL

Ubicar el archivo de configuración donde se define:

```kotlin
BASE_URL
```

### Emulador Android Studio

```text
http://10.0.2.2:3000/
```

### Dispositivo físico

Utilizar la IP local del computador:

```text
http://192.168.x.x:3000/
```

El teléfono y el computador deben estar conectados a la misma red Wi‑Fi.

---

# Endpoints

| Método | Endpoint | Descripción |
|----------|----------|----------|
| GET | /drivers | Lista de pilotos |
| GET | /standings | Clasificación actual |
| GET | /wins | Victorias por piloto |
| GET | /next-race | Próxima carrera |
| GET | /health | Estado del servidor |

---

# Base de datos

PostgreSQL almacena:

- Users
---

#  Problemas comunes

### ConnectException

Posibles causas:

- IP incorrecta
- Firewall bloqueando el puerto
- Backend apagado
- Teléfono fuera de la misma red

### Error de conexión a PostgreSQL

Verificar:

- Usuario
- Contraseña
- Puerto
- Nombre de la base de datos

---

# Capturas

Agregar aquí imágenes de:

- Login
  <img width="738" height="1600" alt="image" src="https://github.com/user-attachments/assets/ba33650d-c1e7-413a-98a8-d676a490f607" />
  <img width="738" height="1600" alt="image" src="https://github.com/user-attachments/assets/f6c169e0-5f70-40a5-812f-ca2f9c203194" />
- Pantalla principal
  <img width="738" height="1600" alt="image" src="https://github.com/user-attachments/assets/c90e65fc-f40a-4448-8abf-ec2a9a5fbbfc" />
- Clasificación de pilotos
  <img width="738" height="1600" alt="image" src="https://github.com/user-attachments/assets/79abe0ad-9929-491b-8fed-b83cc11267d2" />
- Detalle de piloto
  <img width="738" height="1600" alt="image" src="https://github.com/user-attachments/assets/09f54e27-3306-4440-95f6-02fa4c8e2b41" />
---

# Mejoras futuras

- Historial de temporadas
- Clasificación de constructores
- Resultados por carrera
- Notificaciones de Grandes Premios
- Modo oscuro
- Widgets Android

---

# Autor

Alejandra

Proyecto de Android, APIs REST y PostgreSQL.
