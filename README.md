# RECIPE — Backend API

API REST del ecosistema **RECIPE**, una plataforma universitaria de reciclaje gamificado que convierte el reciclaje en puntos canjeables por productos reales de aliados comerciales.

Este backend es el núcleo lógico del sistema: expone todos los endpoints que consumen las dos aplicaciones frontend (la app de estudiantes y el portal de aliados/operadores), gestiona la autenticación, valida los códigos QR de reciclaje, procesa los canjes del marketplace de forma atómica, integra la generación de descripciones con IA (Google Gemini) y los pagos de la suscripción RECIPE Plus (IziPay).

---

## ¿Qué hace?

- **Autenticación segura** — Login, registro, recuperación de contraseña, refresh de tokens con cookies `HttpOnly`, rate limiting y validación de origen (anti-CSRF).
- **Perfiles y QR** — Generación de códigos QR firmados con JWT (expiración de 60 segundos) que identifican al estudiante ante el operador.
- **Sesiones de reciclaje** — Flujo del operador: crear sesión, agregar materiales (tipo + kg), confirmar entrega y acreditar EcoPuntos al estudiante mediante triggers de base de datos.
- **Marketplace** — Catálogo de productos con filtros, y canjes **atómicos** vía RPC de PostgreSQL para prevenir condiciones de carrera y doble cobro.
- **Sistema de aliados** — CRUD de productos y banners publicitarios, generación de descripciones con IA, y perfil comercial.
- **Publicidad inteligente** — Algoritmo Epsilon-Greedy que optimiza qué banner mostrar según su CTR histórico.
- **Pagos** — Suscripción RECIPE Plus vía IziPay con verificación HMAC del webhook.
- **Wallet, centros de acopio, misiones, notificaciones, rankings y simulador de impacto.**

---

## Tecnologías

| Categoría | Tecnología | Versión |
|---|---|---|
| Lenguaje | Python | 3.11+ |
| Framework web | FastAPI | ≥ 0.111.0 |
| Servidor ASGI | Uvicorn (standard) | ≥ 0.29.0 |
| Validación / Schemas | Pydantic v2 + pydantic-settings | ≥ 2.7.0 |
| Base de datos | Supabase (PostgreSQL + RLS) | client ≥ 2.4.0 |
| Autenticación | Supabase Auth (JWT) | — |
| Rate limiting | slowapi | ≥ 0.1.9 |
| IA | Google Generative AI (Gemini 2.5 Flash) | ≥ 0.5.4 |
| HTTP client | httpx | ≥ 0.27.0 |
| Multipart / uploads | python-multipart | ≥ 0.0.9 |
| Hosting | Railway | — |

---

## Estructura del proyecto

```
recipeBackend/
├── app/
│   ├── main.py                  # FastAPI app + middleware (CORS, rate limit, error handler)
│   ├── core/
│   │   ├── config.py            # Settings desde .env (pydantic-settings)
│   │   ├── supabase.py          # Clientes Supabase (anon + service_role)
│   │   ├── dependencies.py      # Dependencias FastAPI (auth JWT via Bearer)
│   │   └── limiter.py           # Configuración del rate limiter (slowapi)
│   ├── api/
│   │   └── v1/
│   │       ├── router.py        # Router principal, agrupa todos los endpoints
│   │       └── endpoints/       # Un archivo por recurso/módulo
│   │           ├── auth.py          # Login, registro, refresh, logout, recovery
│   │           ├── profiles.py      # Perfil + generación de QR token
│   │           ├── recyclings.py    # Historial y registro manual de reciclaje
│   │           ├── centers.py       # Centros de acopio
│   │           ├── marketplace.py   # Catálogo y canjes atómicos
│   │           ├── coupons.py       # Validación y canje de cupones
│   │           ├── wallet.py        # Balance e historial de EcoPuntos
│   │           ├── aliados.py       # Productos, banners, IA, sesiones de operador
│   │           ├── payments.py      # IziPay / RECIPE Plus
│   │           ├── missions.py      # Misiones gamificadas
│   │           ├── notifications.py # Notificaciones
│   │           ├── rankings.py      # Rankings universitarios
│   │           ├── scans.py         # Historial de escaneos (ScanAI)
│   │           └── simulator.py     # Simulador de impacto
│   └── schemas/                 # Pydantic: validación de input y output
├── tests/                       # Pruebas unitarias (pytest)
├── .env.example
├── requirements.txt             # Dependencias de producción
└── requirements-dev.txt         # Dependencias de desarrollo (pytest)
```

### Flujo de datos

```
Request → Endpoint (api/v1/endpoints/) → Cliente Supabase → PostgreSQL
                 ↕
          Schema (schemas/) valida entrada y salida
```

---

## Requisitos previos

- **Python 3.11 o superior**
- Un proyecto de **Supabase** (URL, anon key y service_role key)
- (Opcional) API key de **Google Gemini** para la generación de descripciones con IA
- (Opcional) Credenciales de **IziPay / micuentaweb.pe** para pagos

---

## Instalación

```bash
# 1. Clonar el repositorio
git clone https://github.com/danieliriartehub/recipeBackend.git
cd recipeBackend

# 2. Crear y activar un entorno virtual
python -m venv .venv
.venv\Scripts\activate          # Windows (PowerShell/CMD)
# source .venv/bin/activate      # macOS / Linux

# 3. Instalar dependencias de producción
pip install -r requirements.txt

# 4. (Opcional) Instalar dependencias de desarrollo para correr tests
pip install -r requirements-dev.txt

# 5. Configurar variables de entorno
copy .env.example .env          # Windows
# cp .env.example .env           # macOS / Linux
```

### Variables de entorno (`.env`)

| Variable | Requerida | Descripción |
|---|---|---|
| `SUPABASE_URL` | ✅ | URL del proyecto Supabase |
| `SUPABASE_KEY` | ✅ | Clave anónima (respeta RLS) |
| `SUPABASE_SERVICE_KEY` | ✅ | Clave service_role (omite RLS, uso interno) |
| `ENVIRONMENT` | — | `development` (Swagger visible) o `production` (Swagger oculto) |
| `ALLOWED_ORIGINS` | — | Orígenes CORS separados por coma. Ej: `http://localhost:3000,https://mi-app.vercel.app` |
| `ADMIN_SECRET_KEY` | — | Clave para firmar QR y operaciones admin. Generar con `python -c "import secrets; print(secrets.token_hex(32))"` |
| `GEMINI_API_KEY` | — | API key de Google Gemini (vacío = usa descripción genérica de fallback) |
| `IZIPAY_HMAC_KEY` | — | Clave HMAC-SHA256 para verificar el webhook de pagos |
| `IZIPAY_SHOP_USERNAME` | — | Usuario/identificador de tienda IziPay |
| `IZIPAY_SHOP_PASSWORD` | — | Contraseña de producción IziPay |
| `COOKIE_SECURE` | — | `true` en producción, `false` en local |
| `COOKIE_SAMESITE` | — | `none` si frontend y backend están en dominios distintos |
| `COOKIE_MAX_AGE` | — | Duración de la cookie de refresh en segundos (por defecto 60 días) |

---

## Ejecución

### Desarrollo (con recarga automática)

```bash
uvicorn app.main:app --reload
```

El servidor arranca en `http://localhost:8000`.

- **Health check:** `http://localhost:8000/`
- **Documentación interactiva (Swagger):** `http://localhost:8000/docs`
- **Documentación ReDoc:** `http://localhost:8000/redoc`

> ⚠️ En producción (`ENVIRONMENT=production`), `/docs`, `/redoc` y `/openapi.json` se deshabilitan automáticamente por seguridad.

### Producción

```bash
uvicorn app.main:app --host 0.0.0.0 --port $PORT
```

En Railway el despliegue es automático al hacer push a `main`; la variable `$PORT` la inyecta la plataforma.

---

## Testing

```bash
# Correr toda la suite de pruebas unitarias
pytest

# Con salida detallada
pytest -v
```

La suite cubre autenticación, perfiles, centros de acopio, reciclaje, marketplace (incluyendo canjes atómicos) y wallet.

---

## Seguridad implementada

- Tokens de acceso JWT verificados vía Bearer en cada endpoint protegido.
- Refresh token en cookie `HttpOnly` + `Secure` (invisible para JavaScript).
- Rate limiting: 5/min en login y registro, 3/min en recuperación de contraseña.
- Validación de `Origin` en `/refresh` (mitigación CSRF).
- Verificación de propiedad (ownership) en actualización de productos/banners (prevención IDOR).
- Swagger deshabilitado en producción.
- Manejo genérico de errores 500 (no expone stack traces).

---

## Convención para agregar un nuevo módulo

1. **Schema** → `app/schemas/<módulo>.py` — clases `Create`, `Update`, `Out`.
2. **Endpoint** → `app/api/v1/endpoints/<módulo>.py` — rutas FastAPI con validación Pydantic.
3. **Registrar** el router en `app/api/v1/router.py`.
4. **Tests** → `tests/test_<módulo>.py`.

---

## Ecosistema RECIPE

| Repositorio | Descripción |
|---|---|
| **recipeBackend** | API REST (este repositorio) |
| [recipefrontend](https://github.com/danieliriartehub/recipefrontend) | App web para estudiantes |
| [recipeAliadosfrontend](https://github.com/danieliriartehub/recipeAliadosfrontend) | Portal para aliados y validadores |
