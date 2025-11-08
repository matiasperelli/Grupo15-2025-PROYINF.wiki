# Servicios (API del Prototipo – Grupo 15)

**Ámbito:** hasta HU4 (sin incluir H5 ni H6)
**Base URL (Docker local):** `http://localhost:3000`
**Formato:** JSON (`Content-Type: application/json`)
**Auth:** No requerida (prototipo)

---

## Resumen de endpoints

| Método | Ruta                    | HU        | Descripción breve                                        |
| :----: | ----------------------- | --------- | -------------------------------------------------------- |
|   GET  | `/`                     | —         | Landing del prototipo (HTML estático).                   |
|   GET  | `/api`                  | —         | Descripción compacta de la API (nombre, versión, rutas). |
|   GET  | `/api/health`           | —         | Healthcheck de servicio y base de datos.                 |
|  POST  | `/api/evaluar`          | HU1 / HU4 | Calcula cuota y score; determina estado y **persiste**.  |
|   GET  | `/api/simulaciones`     | HU3       | Lista simulaciones (paginado y filtros básicos).         |
|   GET  | `/api/simulaciones/:id` | HU3       | Obtiene una simulación por ID.                           |

> Nota: la vista HTML de `/` no es parte del API; solo facilita probar el flujo.

---

## Esquema de datos (DB)

**Tabla `simulaciones`**

```sql
CREATE TABLE IF NOT EXISTS simulaciones (
  id         SERIAL PRIMARY KEY,
  monto      NUMERIC(12,2) NOT NULL,
  plazo      INT           NOT NULL,   -- meses
  ingreso    NUMERIC(12,2) NOT NULL,
  score      INT           NOT NULL,
  estado     TEXT          NOT NULL,   -- 'Preaprobado' | 'Rechazado'
  cuota      NUMERIC(12,2) NOT NULL,
  created_at TIMESTAMP     NOT NULL DEFAULT NOW()
);
```

---

## 1) GET `/api/health`

**Descripción**
Ping de salud para orquestación y pruebas; además verifica conexión a PostgreSQL.

**Parámetros:** N/A

**Ejemplo – solicitud**

```bash
curl -X GET http://localhost:3000/api/health
```

**Ejemplo – respuesta 200**

```json
{ "status": "ok", "db": "up" }
```

**Errores**

* `500` si el proceso está caído o la DB no responde.

**Cómo/por qué se usa**

* Para readiness/liveness (Docker/monitoreo) y pruebas rápidas.

---

## 2) POST `/api/evaluar`  (HU1 / HU4)

**Descripción**
Recibe `monto`, `plazo` (meses) e `ingreso`; calcula **cuota**, **score** y **estado** (“Preaprobado”/“Rechazado”). **Guarda** la simulación en `simulaciones`.

**Body (JSON)**

| Campo     | Tipo   | Requerido | Validación básica             |
| --------- | ------ | --------- | ----------------------------- |
| `monto`   | number | sí        | `monto >= 100000`             |
| `plazo`   | number | sí        | meses (p. ej. 12, 24, 36, 48) |
| `ingreso` | number | sí        | `ingreso > 0`                 |

**Reglas de negocio (prototipo)**

* Tasa mensual fija: **1.5%**.
* Cuota:
  [
  \text{cuota} = \frac{\text{monto}\cdot \text{tasa}}{1 - (1+\text{tasa})^{-\text{plazo}}}
  ]
* Porcentaje de carga: `cuota / ingreso`.
* **Score:** `round(100 - porcentaje*100)` con piso en 0.
* **Estado:** “Preaprobado” si `score >= 60`, de lo contrario “Rechazado”.
* Persistencia: `INSERT INTO simulaciones (monto, plazo, ingreso, score, estado, cuota)`.

**Ejemplo – solicitud**

```bash
curl -X POST http://localhost:3000/api/evaluar \
  -H "Content-Type: application/json" \
  -d '{ "monto": 1000000, "plazo": 24, "ingreso": 800000 }'
```

**Ejemplo – respuesta 200**

```json
{
  "monto": 1000000,
  "plazo": 24,
  "ingreso": 800000,
  "cuota": "46915.87",
  "score": 94,
  "estado": "Preaprobado"
}
```

**Errores**

* `400` datos faltantes/invalidación:

  ```json
  { "error": "Faltan datos requeridos." }
  ```
* `500` error no controlado (p. ej., DB):

  ```json
  { "error": "Error interno del servidor." }
  ```

**Cómo/por qué se usa**

* **HU1/HU4:** la pantalla “Simula tu Préstamo” envía estos datos, muestra cuota/score/estado y deja registro para análisis y consulta posterior.

---

## 3) GET `/api/simulaciones`  (HU3)

**Descripción**
Lista simulaciones ordenadas por `created_at` (desc), con paginado y filtro opcional por `estado`.

**Query params (opcionales)**

| Param    | Tipo   | Ejemplo       | Descripción                          |
| -------- | ------ | ------------- | ------------------------------------ |
| `limit`  | number | `20`          | Máximo de registros (por defecto 50) |
| `offset` | number | `0`           | Desplazamiento                       |
| `estado` | string | `Preaprobado` | Filtra por estado                    |

**Ejemplo – solicitud**

```bash
curl "http://localhost:3000/api/simulaciones?limit=10&offset=0&estado=Preaprobado"
```

**Ejemplo – respuesta 200**

```json
{
  "items": [
    {
      "id": 41,
      "monto": 800000,
      "plazo": 12,
      "ingreso": 900000,
      "cuota": "72035.66",
      "score": 92,
      "estado": "Preaprobado",
      "created_at": "2025-11-07T21:20:11.002Z"
    }
  ],
  "pagination": { "limit": 10, "offset": 0, "total": 1 }
}
```

**Errores**

* `500` error DB:

  ```json
  { "error": "Error interno del servidor." }
  ```

**Cómo/por qué se usa**

* **HU3 (apoyo interno):** revisión/validación del flujo y métricas simples.

---

## 4) GET `/api/simulaciones/:id`  (HU3)

**Descripción**
Devuelve una simulación por su identificador.

**Parámetros de ruta**

* `id` (number) – requerido.

**Ejemplo – solicitud**

```bash
curl -X GET http://localhost:3000/api/simulaciones/42
```

**Ejemplo – respuesta 200**

```json
{
  "id": 42,
  "monto": 1000000,
  "plazo": 24,
  "ingreso": 800000,
  "cuota": "46915.87",
  "score": 94,
  "estado": "Preaprobado",
  "created_at": "2025-11-07T21:35:22.342Z"
}
```

**Errores**

* `404` no existe:

  ```json
  { "error": "Simulación no encontrada" }
  ```
* `500` error DB:

  ```json
  { "error": "Error interno del servidor." }
  ```

**Cómo/por qué se usa**

* **HU3:** consulta de estado por identificador que se muestra/almacena tras la evaluación.

---

## Códigos de respuesta (global)

| Código | Significado                                                              |
| :----: | ------------------------------------------------------------------------ |
|   200  | Operación exitosa.                                                       |
|   400  | Faltan o no cumplen validación los campos requeridos.                    |
|   404  | Recurso no encontrado (p. ej., simulación inexistente).                  |
|   500  | Error no controlado (revisar logs del contenedor `node_app`/`postgres`). |

---

## Integración y consideraciones

* **Flujo UI** (HTML en `/`):

  1. Usuario ingresa `monto`, `plazo`, `ingreso`.
  2. Se realiza `POST /api/evaluar`.
  3. Se muestran `cuota`, `score`, `estado` y (opcional) el `id` para consulta HU3.
* **CORS**: habilitado en el backend para pruebas locales del front.
* **Consistencia de nombres**: en DB se usa `created_at` (no `creado_en`).
* **Persistencia mínima**: suficiente para HU1–HU4.
* **Sin autenticación** por tratarse de un prototipo académico.

---

## Pruebas rápidas (cURL)

```bash
# Health
curl http://localhost:3000/api/health

# Evaluar
curl -X POST http://localhost:3000/api/evaluar \
  -H "Content-Type: application/json" \
  -d '{ "monto": 750000, "plazo": 18, "ingreso": 600000 }'

# Lista (paginado + filtro)
curl "http://localhost:3000/api/simulaciones?limit=5&offset=0&estado=Preaprobado"

# Detalle
curl http://localhost:3000/api/simulaciones/1
```