# Documentación del sistema — Desafío -80 °C

Esta carpeta es el **contrato** entre las partes del sistema: qué recibe y qué entrega cada una.
Cada uno implementa su parte como quiera, siempre que cumpla lo que dice acá.

| Archivo | Qué define | Lo usan |
|---|---|---|
| [`decisiones.md`](decisiones.md) | Registro de decisiones, con fecha y motivo | Todos |
| [`contrato-mqtt.md`](contrato-mqtt.md) | Mensajes entre las placas y el broker | Firmware, simulador, ingesta |
| [`esquema-db.md`](esquema-db.md) | Tablas de la base de datos | Ingesta, API, alertas |
| [`api.md`](api.md) | Endpoints de la API | API, front |
| [`alertas.md`](alertas.md) | Cuándo se dispara una alerta y cómo se avisa | Alertas, API, front |
| [`mejoras.md`](mejoras.md) | Ideas que no entran en el MVP | Todos |

## Cómo se cambia el contrato

1. El contrato **puede cambiar**, pero solo por PR.
2. El PR lo aprueba al menos una persona de **cada parte afectada**.
   Por ejemplo, si cambia el formato del mensaje MQTT, tienen que aprobar quien hace la placa y quien hace la ingesta.
3. El cambio al contrato va en el **mismo PR** que adapta el código, para que nunca quede desactualizado.
4. Si el cambio es una decisión nueva, se agrega una línea en `decisiones.md`.

## Convenciones generales

- **Horas:** siempre en UTC, en la base y en la API. El front las convierte a hora local (Argentina, UTC−3).
- **Temperaturas:** en °C, con dos decimales.
- **Identificador de heladera:** el mismo en todo el sistema (tema MQTT, base, API). Minúsculas, números y guiones, sin espacios: `heladera-01`.
- **Estado de este contrato:** borrador v0 (2026-12-01), a revisar en PR.
