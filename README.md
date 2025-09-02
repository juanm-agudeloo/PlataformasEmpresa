# Proyecto Tareas (Vue 3 + Vite + TailwindCSS, Express, Prisma, PostgreSQL)

## Features
- Listar tareas
- Crear tarea
- Marcar como completada
- Editar título de tarea
- Eliminar tarea
- Estilos con TailwindCSS
- Frontend Vite + Vue 3 (SPA)
- Backend Express con CORS
- Persistencia PostgreSQL con Prisma ORM

## Arquitectura
- Frontend: Vue 3 + Vite + TailwindCSS
  - UI minimalista con operaciones CRUD básicas contra la API
  - Configurable vía `VITE_API_BASE`
- Backend: Express + Prisma
  - Endpoints REST (`/tasks`, `/tasks/:id`, `/tasks/:id/complete`)
  - CORS configurado por `FRONTEND_ORIGIN`
- Base de datos: PostgreSQL
  - Esquema gestionado por Prisma Migrate
- Comunicación: HTTP/JSON con CORS permitido del frontend

## Estructura del proyecto
```
Proyecto/
├─ backend/
│  ├─ package.json
│  ├─ src/
│  │  └─ server.js
│  └─ prisma/
│     └─ schema.prisma
├─ frontend/
│  ├─ package.json
│  ├─ index.html
│  ├─ vite.config.js
│  ├─ postcss.config.js
│  ├─ tailwind.config.js
│  └─ src/
│     ├─ main.js
│     ├─ App.vue
│     └─ style.css
 └─ README.md
```

## Requisitos
- Node.js 22+
- PostgreSQL 17+

## 1) Instalación de herramientas (Windows)
- Node.js LTS: `https://nodejs.org/`
- PostgreSQL: `https://www.postgresql.org/download/windows/`

Verifica versiones en PowerShell:
```powershell
node -v
npm -v
psql --version  # si no funciona, ver Troubleshooting
```

## 2) Backend (Express + Prisma)
1. Crea el archivo `backend/.env` con tus datos (por defecto contraseña 1234):
```
DATABASE_URL=postgresql://postgres:1234@localhost:5432/tasks_db?schema=public
PORT=3000
FRONTEND_ORIGIN=http://localhost:5173
```
Nota: para este proyecto el `.env` se subirá al repo con esa contraseña por defecto para facilitar pruebas, pero es recomendable cambiarla y NO subir `.env` en entornos reales.

2. Instala dependencias y prepara Prisma (Prisma creará automáticamente las tablas al migrar, no necesitas crear nada manualmente):
```powershell
cd backend
npm install
npm run prisma:generate
npm run prisma:migrate -- --name init
```
3. Ejecuta en desarrollo:
```powershell
npm run dev
```
- API por defecto: `http://localhost:3000`

### Endpoints
- GET `/tasks` → lista todas las tareas
- POST `/tasks` body: `{ "title": "string" }` → crea tarea
- PUT `/tasks/:id/complete` → marca como completada
- PUT `/tasks/:id` body: `{ "title": "string" }` → actualiza título
- DELETE `/tasks/:id` → elimina tarea

## 3) Frontend (Vue 3 + Vite + Tailwind)
1. Instala dependencias:
```powershell
cd ../frontend
npm install
```
2. (Opcional) `.env` del frontend si cambias la URL del backend:
```
VITE_API_BASE=http://localhost:3000
```
3. Arranca Vite:
```powershell
npm run dev
```
- App por defecto: `http://localhost:5173`

## 4) Start All (raíz del proyecto)
Ejecuta backend y frontend en paralelo desde la raíz (usa `concurrently`):
```powershell
cd ..   # si estás dentro de alguna carpeta
npm install
npm run dev
```
- Lanza: API en `http://localhost:3000` y Web en `http://localhost:5173`

## 5) CORS
- El backend permite el origen configurado en `FRONTEND_ORIGIN` (por defecto `http://localhost:5173`).
- Cambia ese valor en `backend/.env` según tu caso.

## 6) Prisma (ORM)
- Esquema: `backend/prisma/schema.prisma`
- Modelo `Task`:
```
model Task {
  id        Int      @id @default(autoincrement())
  title     String
  completed Boolean  @default(false)
  createdAt DateTime @default(now())
}
```
- Comandos útiles:
```powershell
npm run prisma:generate   # Genera el cliente
npm run prisma:migrate -- --name <nombre>  # Nueva migración
```

## 7) Scripts
### Backend (`backend/package.json`)
- `npm run dev` → inicia servidor con nodemon
- `npm start` → inicia servidor con node
- `npm run prisma:generate` → prisma generate
- `npm run prisma:migrate` → prisma migrate dev

### Frontend (`frontend/package.json`)
- `npm run dev` → Vite dev server
- `npm run build` → build de producción
- `npm run preview` → previsualiza build

### Raíz (`package.json`)
- `npm run dev` → arranca backend y frontend en paralelo
- `npm run dev:backend` → solo backend
- `npm run dev:frontend` → solo frontend

## 8) Troubleshooting
- `psql no se reconoce`:
  - Agrega al PATH (PowerShell temporal):
    ```powershell
    $env:Path = "C:\\Program Files\\PostgreSQL\\16\\bin;" + $env:Path
    psql --version
    ```
  - O ejecuta con ruta completa:
    ```powershell
    & "C:\\Program Files\\PostgreSQL\\16\\bin\\psql.exe" -U postgres -h localhost -p 5432
    ```
- Puerto ocupado (3000 o 5173):
  - Cambia `PORT` en `backend/.env` o el puerto del dev server de Vite en `frontend/vite.config.js`.
- Frontend en blanco al abrir `index.html` directamente:
  - Debes usar `npm run dev` (Vite). Abre la URL que imprime (ej. `http://localhost:5173`).
- Error de CORS:
  - Asegúrate de que `FRONTEND_ORIGIN` coincide exactamente con la URL del frontend.

## 9) Flujo rápido de ejecución
```powershell
# 1) Backend
cd backend
npm install
npm run prisma:generate
npm run prisma:migrate -- --name init
npm run dev

# 2) Frontend (en otra terminal)
cd ../frontend
npm install
npm run dev
```
