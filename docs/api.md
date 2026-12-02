# API

- **Estado:** borrador v0 (2026-12-01). Rutas y campos propuestos; se ajustan en el PR.
- **Lo usan:** API (implementa), front (consume). Con este documento el front se puede hacer contra datos de prueba antes de que la API exista.
- **Decisiones:** el navegador habla solo con la API; el broker no se expone (#19, *propuesto, a confirmar*).

## Convenciones

- Base: `/api`. Todo en JSON, salvo el export CSV.
- Horas en ISO 8601 UTC: `"2026-12-01T22:15:00.000Z"`.
- **Autenticación:** sesión con cookie (`HttpOnly`, y `Secure` cuando haya HTTPS). Todas las rutas salvo `POST /api/login` requieren sesión.
- **Roles:** `admin` puede configurar; `usuario` solo puede ver y editar sus propios canales.
- **Errores:** código HTTP + `{"error": "mensaje legible"}`.

| Código | Cuándo |
|---|---|
| `400` | Datos inválidos |
| `401` | Sin sesión |
| `403` | Sin permiso (por ejemplo, un `usuario` intentando configurar) |
| `404` | No existe |

## Sesión

### `POST /api/login`
```json
{"email": "ana@ejemplo.com", "password": "..."}
```
`200` + cookie de sesión, o `401`.

### `POST /api/logout`
`204`.

### `GET /api/yo`
```json
{"id": 3, "nombre": "Ana", "email": "ana@ejemplo.com", "rol": "admin"}
```

## Heladeras

### `GET /api/heladeras`
Estado actual de todas las heladeras. Es lo que usa la vista principal (#19); el front la consulta cada ~30 s.
```json
[
  {
    "id": "heladera-01",
    "numero": 60,
    "nombre": null,
    "grupo": "Pérez",
    "piso": "3",
    "sala": "B",
    "en_servicio": true,
    "conexion": "online",
    "ultima_lectura": {"temp_c": -79.42, "ts": "2026-12-01T22:15:00.000Z", "valida": true},
    "alertas": []
  },
  {
    "id": "heladera-02",
    "numero": 61,
    "nombre": null,
    "grupo": "López",
    "piso": "3",
    "sala": "C",
    "en_servicio": true,
    "conexion": "online",
    "ultima_lectura": {"temp_c": -66.10, "ts": "2026-12-01T22:15:00.000Z", "valida": true},
    "alertas": [{"tipo": "temperatura", "desde": "2026-12-01T22:04:00.000Z"}]
  }
]
```
- `conexion`: último evento de `eventos_conexion` (`online`, `offline`, o `null` si nunca se conectó).
- `alertas`: lista de todas las alertas activas, ordenadas por gravedad: `temperatura` > `sin_datos` > `sonda` (*propuesto*). Lista vacía si no hay ninguna (ver `alertas.md`).

### `GET /api/heladeras/{id}`
Una heladera: los mismos campos de arriba más su configuración (`umbral_c`, `minutos_fuera_rango`, `minutos_sin_datos`).

### `POST /api/heladeras` · *admin*
Da de alta una heladera (#21).
```json
{"id": "heladera-09", "numero": 68, "grupo": "Gómez", "piso": "2", "sala": "A",
 "umbral_c": -70, "minutos_fuera_rango": 5, "minutos_sin_datos": 10}
```
`201` con la heladera creada. El `id` tiene que respetar el formato de `contrato-mqtt.md`.

### `PATCH /api/heladeras/{id}` · *admin*
Edita cualquier campo de configuración, incluido `en_servicio` (#21, #32).
```json
{"en_servicio": false}
```
- El **front** pide confirmación antes de mandar `en_servicio: false`.
- Cada cambio se registra en `auditoria`.

## Historial

### `GET /api/heladeras/{id}/lecturas?desde=...&hasta=...`
- `desde` y `hasta` en ISO 8601. Si faltan: las últimas 24 h.
- Rango máximo propuesto: 31 días por pedido.
```json
[
  {"ts": "2026-12-01T22:14:00.000Z", "temp_c": -79.40, "valida": true},
  {"ts": "2026-12-01T22:15:00.000Z", "temp_c": null, "valida": false}
]
```

### `GET /api/heladeras/{id}/lecturas.csv?desde=...&hasta=...`
Lo mismo, como archivo CSV (`ts,temp_c,valida`) para descargar (#18, #20).

## Alertas

### `GET /api/alertas?activas=true`
```json
[
  {"id": 15, "heladera_id": "heladera-02", "tipo": "temperatura",
   "inicio": "2026-12-01T22:04:00.000Z", "fin": null, "detalle": "-66.10 °C"}
]
```
Sin `activas=true` devuelve también las terminadas (últimos 30 días).

## Canales de aviso del usuario

### `GET /api/yo/canales`
```json
[
  {"id": 1, "canal": "telegram", "destino": "123456789", "activo": true},
  {"id": 2, "canal": "mail", "destino": "ana@ejemplo.com", "activo": true}
]
```

### `PUT /api/yo/canales`
Reemplaza la lista de canales del usuario (#32). La API rechaza (`400`) una lista donde no quede activo ningún canal de Telegram o mail (ver `decisiones.md`, a confirmar).

## Usuarios · *admin*

### `GET /api/usuarios` · `POST /api/usuarios` · `PATCH /api/usuarios/{id}`
Alta, listado y edición de usuarios, incluido de qué heladeras es responsable cada uno (`usuario_heladera`).
```json
{"nombre": "Ana", "email": "ana@ejemplo.com", "password": "...", "rol": "usuario",
 "heladeras": [{"id": "heladera-01", "recibe_alertas": true}]}
```
