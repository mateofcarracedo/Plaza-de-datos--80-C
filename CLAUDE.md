# Desafío -80 °C — contexto para Claude Code

Sistema de monitoreo de las heladeras de -80 °C del IFIBYNE (UBA). Proyecto de 5 estudiantes en Plaza de Datos (CID-UBA). Prueba de concepto; objetivo del MVP: fin de diciembre de 2026.

Placas (ESP32) → Mosquitto (MQTT) → ingesta → MySQL → API + panel web y servicio de alertas (Telegram, WhatsApp, mail). Todo corre con Docker Compose en un servidor de la red de UTI.

## El contrato manda

`docs/` es el contrato entre las partes del sistema. Antes de implementar, leer lo que corresponda:
- `docs/README.md`: índice del contrato, cómo se cambia y convenciones generales
- `docs/decisiones.md`: decisiones tomadas y su motivo
- `docs/contrato-mqtt.md`: temas y mensajes MQTT
- `docs/esquema-db.md`: tablas de la base
- `docs/api.md`: endpoints de la API
- `docs/alertas.md`: reglas de alerta y formato de los avisos
- `docs/mejoras.md`: ideas que quedan fuera del MVP

Si para resolver una issue hace falta cambiar el contrato, **no lo cambies por tu cuenta**: avisá, explicá por qué y proponé el cambio. Si se acepta, el cambio al contrato va en el mismo PR que el código.

## Cómo se trabaja

- Una issue = una branch = un PR. La branch sale de `main` actualizado y se llama `<número>-<descripción-corta>`.
- Nunca commitear ni pushear directo a `main`.
- Commits chicos con mensajes claros en español.
- El PR lleva `Closes #<número>` en la descripción, un resumen de qué cambió y cómo probarlo.
- Las issues se leen con `gh issue view <número>`; los PR se crean con `gh pr create`.
- Antes de pushear, correr lo que haya para probar (tests, `docker compose config`, levantar el servicio).
- No subir contraseñas ni `.env`: van en `.env.example` con valores de ejemplo.

## Prioridades

Simple y robusto antes que sofisticado: es un sistema de alertas para material crítico. Una falla tiene que avisar, nunca pasar en silencio (por ejemplo, una lectura inválida se guarda marcada y alerta; no se descarta).

## Convenciones

- Horas siempre en UTC en la base y en la API; el front convierte a hora de Argentina.
- Id de heladera: minúsculas, números y guiones (`heladera-01`), el mismo en MQTT, la base y la API.
- Código, comentarios, commits y documentación en español.
