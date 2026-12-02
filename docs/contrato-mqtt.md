# Contrato MQTT

Formato de los mensajes entre las placas y el resto del sistema.

- **Estado:** v2, borrador (2026-12-01). Reemplaza la propuesta v1 del 2026-10-22.
- **Lo usan:** firmware, simulador, ingesta. Si la parte física la hace una empresa, este documento es la especificación que se le entrega.
- **Decisiones:** #1, #2, #3, #4.

## Broker

| | Producción | Desarrollo local |
|---|---|---|
| Broker | Mosquitto 2.x | Mosquitto 2.x |
| Puerto | `8883` (MQTT con TLS) | `1883` (sin TLS) |
| Autenticación | Usuario y contraseña por cliente | Opcional |
| ACL | Sí (ver abajo) | Opcional |

En producción, el broker solo es accesible desde la red interna (#8). No se expone a internet.

## Identificador de la heladera (`<id>`)

- Minúsculas, números y guiones: `heladera-01`. Nunca `/`, `+`, `#` ni espacios (son especiales en MQTT).
- Es **el mismo** id que la columna `heladeras.id` de la base (ver `esquema-db.md`).
- Se configura en cada placa. Una heladera que no existe en la base se registra en el log y sus lecturas se ignoran.

## Temas

| Tema | Publica | Contenido | QoS | Retained |
|---|---|---|---|---|
| `ifibyne/heladeras/<id>/lectura` | Placa | JSON con una medición | 1 | No |
| `ifibyne/heladeras/<id>/estado` | Placa (y el broker como Last Will) | `online` / `offline` (texto plano) | 1 | Sí |

Para escuchar todo: `ifibyne/heladeras/+/lectura` y `ifibyne/heladeras/+/estado`.

## Lectura

```json
{"temp_c": -79.42, "ts": 1796180530}
```

| Campo | Tipo | Significado |
|---|---|---|
| `temp_c` | número o `null` | Temperatura en °C. `null` si la sonda falló. |
| `ts` | entero o `null` | Momento de la medición, en segundos desde 1970 (UTC), obtenido por NTP. `null` si la placa no tiene hora. |

Reglas:
- **Frecuencia:** una lectura cada **60 segundos**.
- **Campos extra:** se pueden agregar (por ejemplo `rssi`, `uptime_s`). Quien lee ignora los campos que no conoce.
- **Sin hora:** si `ts` es `null`, la ingesta usa la hora de recepción.
- **Duplicados:** QoS 1 garantiza entrega **al menos una vez**, así que un mensaje puede llegar repetido. La ingesta descarta duplicados por (heladera, `ts`).
- **Lectura inválida:** `temp_c` en `null`, o fuera del rango **[-120, 50] °C** (*propuesto, a validar*), se guarda marcada como inválida y cuenta para la alerta de sonda caída (ver `alertas.md`). Nunca se descarta sin registro.
- **Cómo se guarda una lectura inválida:** si `temp_c` no es numérico o está fuera de [-120, 50] °C, la ingesta guarda `temp_c = NULL`, `valida = false` y el valor recibido en `valor_crudo` (ver `esquema-db.md`). El insert nunca falla por el valor (*propuesto*).

## Estado (`online` / `offline`)

Al conectarse, la placa:
1. Usa el client ID `placa-<id>` (único: si dos clientes usan el mismo, el broker desconecta al anterior).
2. Registra como **Last Will**: tema `ifibyne/heladeras/<id>/estado`, mensaje `offline`, QoS 1, retained.
3. Publica `online` en ese mismo tema, QoS 1, retained.
4. Usa **keepalive de 60 s**.

Si se apaga de forma prolija, publica `offline` (retained) antes de desconectarse, porque en una desconexión limpia el broker descarta el Last Will.

Si se corta de golpe, el broker publica `offline`:
- de inmediato, si la conexión se cerró (por ejemplo, se reinició la placa);
- o tras 1,5 × keepalive sin noticias (hasta 90 s) si se cortó la luz o el Wi-Fi.

`online`/`offline` dice si la **placa** está conectada. Si la **heladera** está en uso o apagada a propósito lo dice el campo `en_servicio` de la base, que se cambia desde el panel (#3).

## Autenticación y ACL (producción)

| Usuario | Puede |
|---|---|
| `placa-<id>` | Publicar en `ifibyne/heladeras/<id>/#` |
| `ingesta` | Suscribirse a `ifibyne/heladeras/#` |

Ejemplo de `aclfile` de Mosquitto:

```
user placa-heladera-01
topic write ifibyne/heladeras/heladera-01/#

user ingesta
topic read ifibyne/heladeras/#
```

Las contraseñas no van al repo.

## Cliente de la ingesta

- Client ID fijo `ingesta` y `clean_session=False`: si la ingesta se cae, el broker guarda en cola los mensajes QoS 1 y los entrega al volver.
- Se suscribe al conectar (no una sola vez al arrancar), para resuscribirse sola después de una reconexión.

## Pendiente

- Reconfigurar la frecuencia (u otros parámetros) a distancia, por ejemplo con un tema retenido `ifibyne/heladeras/<id>/config` (#34). Hasta que se decida, la frecuencia es fija.
