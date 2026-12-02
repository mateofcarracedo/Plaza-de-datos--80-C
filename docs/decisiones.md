# Registro de decisiones

Cada decisión con su fecha, el motivo y la issue donde se discutió. Para cambiar una decisión, se agrega una línea nueva que la reemplace (no se borra la vieja).

## Decididas en la llamada del equipo (2026-12-01)

| Fecha | Decisión | Motivo | Issue |
|---|---|---|---|
| 2026-12-01 | Temas MQTT: `ifibyne/heladeras/<id>/lectura` y `ifibyne/heladeras/<id>/estado`. | Prefijo del instituto: permite ACL por prefijo y sumar otros equipos después. | #1 |
| 2026-12-01 | Cada lectura es un JSON `{"temp_c": ..., "ts": ...}`. | Guarda la hora real de la medición, permite descartar duplicados, se pueden agregar campos y marca la sonda rota con `null`. | #2 |
| 2026-12-01 | Estado = `online`/`offline` con Last Will, más un campo `en_servicio` por heladera que se activa o desactiva desde el panel, con confirmación. | Detecta cortes de luz y Wi-Fi automáticamente; `en_servicio` evita alertas de heladeras apagadas a propósito. | #3 |
| 2026-12-01 | 1 lectura por minuto. Investigar reconfiguración remota sin reflashear. | Una heladera de -80 °C no cambia en segundos. | #4, #34 |
| 2026-12-01 | Base de datos: MySQL. | Varios servicios leen y escriben a la vez; ya estaba armada. | #5 |
| 2026-12-01 | Canales de aviso: Telegram, WhatsApp (no oficial) y mail. Cada responsable elige desde el panel. | | #6 |
| 2026-12-01 | MVP: login local con usuarios en la base, heladeras y alertas configurables desde el panel, activar/desactivar `en_servicio` con confirmación. | Pedido del equipo. | #21, #26, #32 |
| 2026-12-01 | El acceso al panel desde fuera de la red se define con UTI (VPN o exposición con HTTPS). | Depende de lo que ofrezca UTI. | #8, #29 |
| 2026-12-01 | Permisos por heladera: después del MVP, pero el esquema lo deja previsto. | Alcance. | #33 |
| 2026-12-01 | Objetivo del MVP: fin de diciembre, con posibilidad de extenderse. | La parte física viene atrasada. | #7 |

## Propuestas el 2026-12-01, a confirmar en este PR

Las propuso Augusto al armar el tablero y se presentaron en la llamada. Si nadie objeta en el PR, quedan decididas.

| Fecha | Decisión | Motivo | Issue |
|---|---|---|---|
| 2026-12-01 | Las lecturas inválidas (`temp_c: null` o fuera de rango) se guardan marcadas como inválidas y disparan alerta de sonda caída. | Una sonda rota es una heladera sin vigilar: tiene que avisar, no desaparecer. | #13 |
| 2026-12-01 | Los datos de cada heladera (piso, sala, umbral, etc.) viven en la base, no en MQTT. La placa solo conoce su id. | Fuente única de verdad; se editan desde el panel. | #12 |
| 2026-12-01 | Front propio que habla solo con la API. El broker no se expone a la web. | Un solo punto de acceso y de login; el broker queda interno. | #19 |
| 2026-12-01 | Las alertas son un servicio aparte que corre siempre y lee la base. | La alarma no puede depender de que alguien tenga la página abierta. | #22 |
| 2026-12-01 | El criterio de alerta lo definen los investigadores del IFIBYNE, a partir de una propuesta nuestra. | Ellos conocen el riesgo de cada reactivo. | #9 |
| 2026-12-01 | Git: una branch por task y PR con una revisión antes de mergear a `main`. | `main` siempre funciona. | #10 |
| 2026-12-01 | Repo: una carpeta por servicio y un único `docker-compose.yml` en la raíz. Se aplica en #10. | Se corresponde con la arquitectura. | #10 |
| 2026-12-01 | Cada responsable tiene siempre Telegram o mail activo; WhatsApp no oficial es un canal extra, nunca el único. | El número de WhatsApp no oficial puede ser bloqueado sin aviso. | #6 |
