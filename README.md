# NutriBox API

![Node.js](https://img.shields.io/badge/Node.js-%3E%3D20-339933?style=flat&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?style=flat&logo=express&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-Cobertura%2080%25-C21325?style=flat&logo=jest&logoColor=white)
![ESLint](https://img.shields.io/badge/ESLint-SAST-4B32C3?style=flat&logo=eslint&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Producci%C3%B3n-2496ED?style=flat&logo=docker&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-DevSecOps-D24939?style=flat&logo=jenkins&logoColor=white)

API REST de pedidos de **NutriBox SpA** — laboratorio de **CI/CD con Jenkins**
(**ISY1102 · Actividad 3.2**). Expone catálogo de boxes y creación de pedidos
con validación de RUT, control de stock, cupones de descuento y cálculo de IVA
y tarifa de despacho.

El proyecto aplica un pipeline **DevSecOps** completo: build, pruebas con
cobertura (mínimo 80 %), SAST (ESLint + plugin security), SCA (npm audit),
Quality Gate de SonarQube (opcional), imagen Docker, deploy a staging y smoke
test, con política **"Broken Build"** (si una etapa falla, el despliegue queda
bloqueado).

---

## 🏗️ Arquitectura

API monolítica con inyección de dependencias (fácil de testear con mocks):

```
┌─────────────────────────────────────────────┐
│            Express 5 (src/app.js)           │
│  ┌─────────┐ ┌──────────┐ ┌──────────────┐  │
│  │  Rutas  │ │  Middle- │ │   Swagger /  │  │
│  │  /api   │ │  ware    │ │   health     │  │
│  └────┬────┘ └──────────┘ └──────────────┘  │
│       │                                      │
│  ┌────▼─────────────────────────────────┐    │
│  │ Services: carrito · despacho · rut   │    │
│  │ Clients: tarifasClient               │    │
│  │ Repositories: productosRepo          │    │
│  └──────────────────────────────────────┘    │
└─────────────────────────────────────────────┘
```

- **Inyección de dependencias:** la app se crea con `crearApp({ productosRepo,
  servicioDespacho })`, permitiendo reemplazar dependencias por stubs en las
  pruebas de integración.
- **Hardening:** `helmet()`, desactivar `x-powered-by`, límite de 10 kb en el
  body JSON.

---

## 📡 Endpoints

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/health` | Estado del servicio |
| GET | `/api/productos` | Catálogo de boxes |
| GET | `/api/productos/:id` | Detalle de un producto |
| POST | `/api/pedidos` | Crea un pedido (valida RUT, stock, cupón, calcula IVA y despacho) |

### Ejemplo de pedido

```json
POST /api/pedidos
{
  "rut": "12.345.678-5",
  "region": "RM",
  "items": [{ "productoId": 1, "cantidad": 2 }],
  "cupon": "BIENVENIDA10"
}
```

---

## 📁 Estructura

```
Nutri_Box/
├── src/
│   ├── server.js            # Punto de entrada
│   ├── app.js               # Fábrica de la app (Express)
│   ├── errors.js            # Errores de negocio
│   ├── services/
│   │   ├── carrito.js       # Cálculo de subtotal/IVA/totales
│   │   ├── despacho.js      # Tarifa de despacho por región
│   │   └── rut.js           # Validación y formateo de RUT
│   ├── clients/
│   │   └── tarifasClient.js # Cliente de tarifas externas
│   └── repositories/
│       └── productosRepo.js # Repositorio de productos (mock)
├── tests/
│   ├── unit/                # carrito, despacho, rut, tarifas
│   └── integration/         # API completa con supertest
├── Dockerfile               # Imagen de producción (node:22-alpine)
├── Jenkinsfile              # Pipeline DevSecOps
├── sonar-project.properties # Config de SonarQube
└── eslint.config.mjs        # Lint + seguridad
```

---

## 🛠️ Stack tecnológico

| Capa | Tecnología |
|---|---|
| Runtime | Node.js ≥ 20 |
| Framework | Express 5 |
| Seguridad | Helmet · eslint-plugin-security · npm audit (SCA) |
| Pruebas | Jest 30 · supertest · cobertura ≥ 80 % (branches, functions, lines, statements) |
| CI/CD | Jenkins · Docker · SonarQube (opcional) |

---

## 🚀 Instalación y ejecución

### Con npm

```bash
# 1. Clonar y entrar
git clone https://github.com/danibhern/Nutri_Box.git
cd Nutri_Box

# 2. Dependencias
npm install

# 3. Pruebas (unitarias + integración)
npm test

# 4. Levantar el servidor
npm start        # http://localhost:3000
```

### Con Docker

```bash
# Imagen de producción (node:22-alpine, usuario no-root, healthcheck)
docker build -t nutribox-api .
docker run -p 3000:3000 nutribox-api
```

---

## ✅ Calidad, pruebas y pipeline

```bash
npm test              # pruebas unitarias + integración
npm run test:coverage # con cobertura
npm run lint          # SAST (ESLint + eslint-plugin-security)
npm run audit:gate    # SCA (falla si hay vulnerabilidades críticas)
```

El `Jenkinsfile` orquesta el pipeline completo:

```
Checkout → Build → Tests+Cobertura → (SCA ∥ SAST) → (SonarQube opcional)
        → Imagen Docker → Deploy Staging → Smoke Test
```

> **Política "Broken Build":** si una etapa falla, las siguientes no se ejecutan
> y el despliegue queda bloqueado.

### SonarQube (opcional)

Configurado en `sonar-project.properties`. Habilitar con el parámetro
`EJECUTAR_SONARQUBE=true` del pipeline.

---

## 🔐 Seguridad

- **SAST:** ESLint + `eslint-plugin-security`.
- **SCA:** `npm audit --audit-level=high` como puerta de calidad.
- **Hardening de runtime:** Helmet, `x-powered-by` desactivado, límite de body,
  contenedor Docker como usuario `node` (no root) con healthcheck.

---

## 📄 Licencia

Uso académico/laboral (ISY1102) — ver `package.json` (`license: UNLICENSED`).