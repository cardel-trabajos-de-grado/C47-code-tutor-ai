# Code Tutor AI

Tutor de programación con inteligencia artificial: chat explicativo, ejercicios generados y evaluados por un modelo, y seguimiento del progreso de cada usuario.

| Dato | Detalle |
|---|---|
| Trabajo de grado | Diseño y desarrollo de un chatbot basado en inteligencia artificial generativa para apoyar el aprendizaje de programación funcional en Ingeniería de Sistemas de la Universidad del Valle sede Tuluá |
| Autor | Juan Esteban López Aránzazu |
| Director | Carlos Andrés Delgado Saavedra |
| Universidad y programa | Universidad del Valle, sede Tuluá. Ingeniería de Sistemas |
| Año | 2026 |
| Repositorios del trabajo | [C47-tutor-fp](https://github.com/cardel-trabajos-de-grado/C47-tutor-fp): tutor de programación funcional, versión descrita en el documento<br>[C47-code-tutor-ai](https://github.com/cardel-trabajos-de-grado/C47-code-tutor-ai): versión anterior, para varios lenguajes |
| Repositorio original | [JuanLopezAranzazu/code-tutor-ai](https://github.com/JuanLopezAranzazu/code-tutor-ai) |
| Versión en línea | https://cardel-trabajos-de-grado.github.io/C47-tutor-fp-web/ |

## De qué trata

El trabajo desarrolla un chatbot que apoya el aprendizaje de programación funcional. Este repositorio es una versión anterior y más general: cubre Python, JavaScript, TypeScript, Go, Rust y Java, y no consulta material de un curso. La versión descrita en el documento, con enfoque socrático y contenidos de la asignatura, está en [C47-tutor-fp](https://github.com/cardel-trabajos-de-grado/C47-tutor-fp).

## Cómo funciona

- **Módulos.** Hay uno por lenguaje, con tres o cuatro temas. El backend los carga al iniciar.
- **Tutor.** Cada módulo tiene su propia instrucción para el modelo. El historial del chat se reenvía en cada petición para mantener el contexto.
- **Ejercicios.** El modelo devuelve un JSON con título, enunciado, código inicial y pistas, en dificultad fácil, media o difícil. Cuando el usuario envía su solución, otra instrucción la evalúa y devuelve si es correcta, un puntaje y comentarios.
- **Progreso.** Se guardan los intentos, los aciertos y el puntaje promedio por usuario y módulo.

| Endpoint | Uso |
|---|---|
| `POST /auth/register`, `POST /auth/login`, `GET /auth/me` | Registro, ingreso y usuario actual |
| `GET /modules` | Módulos disponibles |
| `POST /tutor/chat` | Mensaje al tutor |
| `GET` y `DELETE /tutor/history/{module_id}` | Historial del chat |
| `POST /exercises/generate`, `POST /exercises/submit` | Generar un ejercicio y enviar la solución |
| `GET /exercises/{id}`, `GET /exercises/history/{module_id}` | Consultar ejercicios |
| `GET /progress/me` | Progreso del usuario |

### Autenticación

- El registro guarda la contraseña con hash argon2 y devuelve un JWT.
- El ingreso valida las credenciales y devuelve un JWT que vence según `JWT_EXPIRE_MINUTES`, por defecto a los 7 días.
- El frontend guarda el token en `localStorage` y lo envía como `Authorization: Bearer <token>` en cada petición.
- Los endpoints de tutor, ejercicios y progreso identifican al usuario por el token, sin `user_id` en el cuerpo.
- Si el token vence o no es válido, el backend responde 401 y el frontend cierra la sesión y lleva a `/login`.

## Tecnologías

- **Backend:** Python, FastAPI, SQLAlchemy, PostgreSQL y JWT
- **Modelo:** `openai/gpt-oss-120b`, a través de Groq
- **Frontend:** React, TypeScript, Vite, Tailwind CSS, Radix UI y el editor de código CodeMirror

## Estructura del repositorio

| Ruta | Contenido |
|---|---|
| `backend/app/routers/` | Autenticación, módulos, tutor, ejercicios y progreso |
| `backend/app/models.py` | Las siete tablas de la base de datos |
| `backend/app/seed.py` | Módulos y temas iniciales |
| `frontend/src/pages/`, `frontend/src/components/` | Pantallas y componentes |
| `docker-compose.yml` | PostgreSQL para desarrollo |

## Cómo ejecutarlo

Estas son las instrucciones del autor, contrastadas con el código. No se volvieron a probar.

### 1. Base de datos

```bash
docker compose up -d db
```

Esto inicia PostgreSQL en `localhost:5432` con los datos de acceso de `docker-compose.yml`. Con un PostgreSQL propio se ajusta `DATABASE_URL` en el `.env` del backend.

### 2. Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload --port 8000
```

Antes de iniciar el servidor se editan en `.env`:

- `DATABASE_URL`, si no se usan los valores de `docker-compose.yml`
- `GROQ_API_KEY`, que se obtiene en <https://console.groq.com/keys>
- `JWT_SECRET_KEY`, una cadena larga y aleatoria, por ejemplo la que produce `openssl rand -hex 32`

Al arrancar, el backend crea las tablas que no existan. Para producción, el autor recomienda reemplazar ese paso por migraciones de Alembic, que ya está en `requirements.txt`. La documentación interactiva queda en `http://localhost:8000/docs`.

### 3. Frontend

```bash
cd frontend
npm install
cp .env.example .env   # por defecto apunta a http://localhost:8000
npm run dev
```

En `http://localhost:5173` se crea una cuenta o se inicia sesión para ver el panel.

## Limitaciones

- El modelo evalúa los ejercicios leyendo el código, sin ejecutarlo.
- No hay migraciones de base de datos ni pruebas automáticas.

## Licencia

El repositorio no declara licencia.
