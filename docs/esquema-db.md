# Esquema de la base de datos

- **Estado:** borrador v0 (2026-12-01). Los nombres de columnas y los valores por defecto son una propuesta; se ajustan en el PR.
- **Motor:** MySQL 8.4 (#5). Todas las horas en UTC (`DATETIME(3)`).
- **Lo usan:** ingesta (escribe lecturas y eventos), API (lee y escribe configuración), alertas (lee y registra alertas).

## Tablas

### `heladeras`
Una fila por heladera. Es la fuente única de los datos de cada equipo (la placa solo conoce su `id`).

| Columna | Tipo | Notas |
|---|---|---|
| `id` | `VARCHAR(64)` PK | El mismo id del tema MQTT: `heladera-01` |
| `numero` | `INT` NULL | Número visible del equipo |
| `nombre` | `VARCHAR(100)` NULL | Opcional, para mostrar |
| `grupo` | `VARCHAR(100)` NULL | Grupo de investigación |
| `piso` | `VARCHAR(20)` NULL | |
| `sala` | `VARCHAR(50)` NULL | |
| `umbral_c` | `DECIMAL(5,2)` NOT NULL, default `-70.00` | Por encima de esto, la temperatura está fuera de rango |
| `minutos_fuera_rango` | `INT` NOT NULL, default `5` | Cuánto tiempo fuera de rango antes de alertar |
| `minutos_sin_datos` | `INT` NOT NULL, default `10` | Cuánto tiempo sin lecturas antes de alertar |
| `en_servicio` | `BOOLEAN` NOT NULL, default `TRUE` | Si es falso, no se alerta (#3) |
| `creada_en` | `DATETIME(3)` | |

Los valores por defecto salen de la propuesta para los investigadores (#9) y se cambian desde el panel (#21, #32).

### `lecturas`
Una fila por medición recibida.

| Columna | Tipo | Notas |
|---|---|---|
| `id` | `BIGINT` PK autoincremental | |
| `heladera_id` | `VARCHAR(64)` FK → `heladeras.id` | |
| `temp_c` | `DECIMAL(5,2)` NULL | `NULL` si la sonda falló |
| `ts` | `DATETIME(3)` NOT NULL | Hora de la medición (`ts` del mensaje) o, si vino `null`, la de recepción |
| `recibida_en` | `DATETIME(3)` NOT NULL | Hora en que la ingesta la guardó |
| `valida` | `BOOLEAN` NOT NULL | Falso si `temp_c` es `NULL` o está fuera de rango (ver `contrato-mqtt.md`) |
| `valor_crudo` | `VARCHAR(64)` NULL | Valor recibido tal cual, cuando no es numérico o está fuera de rango (*propuesto*) |

- Si `temp_c` no es numérico o está fuera de [-120, 50] °C, se guarda `temp_c = NULL`, `valida = false` y el valor recibido en `valor_crudo`; si tiene más de 64 caracteres, se guarda recortado a 64. El insert nunca falla por el valor (*propuesto*).
- `UNIQUE (heladera_id, ts)`: descarta duplicados de QoS 1. La ingesta usa `INSERT IGNORE` (o equivalente).
- Índice por `(heladera_id, ts)` para el historial.

### `eventos_conexion`
Cada cambio de `online`/`offline` que llega por MQTT.

| Columna | Tipo | Notas |
|---|---|---|
| `id` | `BIGINT` PK autoincremental | |
| `heladera_id` | `VARCHAR(64)` FK | |
| `estado` | `ENUM('online','offline')` | |
| `ts` | `DATETIME(3)` | Hora de recepción |

### `usuarios`
Login local (#26).

| Columna | Tipo | Notas |
|---|---|---|
| `id` | `INT` PK autoincremental | |
| `nombre` | `VARCHAR(100)` | |
| `email` | `VARCHAR(255)` UNIQUE | Se usa para entrar |
| `password_hash` | `VARCHAR(255)` | Nunca la contraseña en texto (bcrypt o argon2) |
| `rol` | `ENUM('admin','usuario')` | `admin` configura heladeras y usuarios |
| `activo` | `BOOLEAN` default `TRUE` | |
| `creado_en` | `DATETIME(3)` | |

### `usuario_heladera`
Qué usuario es responsable de qué heladera. En el MVP define **a quién se avisa**; después del MVP, también **qué heladeras ve cada uno** (#33).

| Columna | Tipo | Notas |
|---|---|---|
| `usuario_id` | `INT` FK | |
| `heladera_id` | `VARCHAR(64)` FK | |
| `recibe_alertas` | `BOOLEAN` default `TRUE` | |
| `orden` | `INT` default `1` | Para el escalamiento futuro (#25) |

PK `(usuario_id, heladera_id)`.

### `canales_usuario`
Por dónde recibe avisos cada usuario (#6, #32).

| Columna | Tipo | Notas |
|---|---|---|
| `id` | `INT` PK autoincremental | |
| `usuario_id` | `INT` FK | |
| `canal` | `ENUM('telegram','whatsapp','mail')` | |
| `destino` | `VARCHAR(255)` | Chat ID de Telegram, número de WhatsApp o dirección de mail |
| `activo` | `BOOLEAN` default `TRUE` | |

Mails y teléfonos son datos personales: no se muestran a otros usuarios ni salen en los logs.

### `alertas`
Registro de cada alerta: cuándo empezó, cuándo terminó. Sirve para no repetir avisos y para el historial.

| Columna | Tipo | Notas |
|---|---|---|
| `id` | `BIGINT` PK autoincremental | |
| `heladera_id` | `VARCHAR(64)` FK | |
| `tipo` | `ENUM('temperatura','sin_datos','sonda')` | Ver `alertas.md` |
| `inicio` | `DATETIME(3)` | |
| `fin` | `DATETIME(3)` NULL | `NULL` = sigue activa |
| `detalle` | `VARCHAR(255)` NULL | Por ejemplo, la temperatura al disparar |

### `auditoria`
Quién cambió qué desde el panel (sobre todo `en_servicio` y umbrales).

| Columna | Tipo | Notas |
|---|---|---|
| `id` | `BIGINT` PK autoincremental | |
| `usuario_id` | `INT` FK | |
| `heladera_id` | `VARCHAR(64)` NULL | |
| `accion` | `VARCHAR(100)` | Por ejemplo `en_servicio=false` |
| `ts` | `DATETIME(3)` | |

## Usuarios de la base (propuesto)

Cada servicio se conecta con su propio usuario de MySQL y solo los permisos que necesita:

| Usuario | Permisos |
|---|---|
| `ingesta` | `INSERT` en `lecturas` y `eventos_conexion`; `SELECT` en `heladeras` |
| `api` | Lectura y escritura en todo, salvo `alertas` (solo lectura) |
| `alertas` | `SELECT` en todo; `INSERT`/`UPDATE` en `alertas` |

## Migraciones

El esquema vive en `db/init/` como scripts SQL numerados (`01-esquema.sql`, `02-...`). Un cambio de esquema es un script nuevo, nunca la edición de uno que ya corrió.
