# Alertas

- **Estado:** borrador v0 (2026-12-01). Los valores por defecto son la propuesta que se lleva a los investigadores (#9); ellos los ajustan.
- **Lo usan:** servicio de alertas (implementa), API y front (muestran el estado).
- **Decisiones:** servicio aparte que corre siempre y lee la base, no la página (#22, *propuesto, a confirmar*). Canales: Telegram, WhatsApp (no oficial) y mail (#6).

## Cómo funciona

El servicio corre en un ciclo cada **30 segundos** (*propuesto*): lee la base, evalúa las reglas para cada heladera y, si una condición empieza o termina, avisa.

Las heladeras con `en_servicio = false` **no se evalúan**. Si se desactiva una heladera con una alerta activa, la alerta se cierra sin aviso de "resuelta".

## Reglas

Los tiempos y el umbral salen de cada fila de `heladeras` (configurables desde el panel, #32).

| Tipo | Se dispara cuando | Se resuelve cuando | Valor por defecto |
|---|---|---|---|
| `temperatura` | Todas las lecturas **válidas** de los últimos `minutos_fuera_rango` están por encima de `umbral_c` | Llega una lectura válida por debajo del umbral | Más de -70 °C durante 5 min |
| `sin_datos` | No llega ninguna lectura en los últimos `minutos_sin_datos` | Llega una lectura | 10 min |
| `sonda` | Las últimas **3** lecturas son inválidas (*propuesto*) | Llega una lectura válida | 3 lecturas (≈ 3 min) |

Notas:
- Si en la ventana de `minutos_fuera_rango` no hay ninguna lectura válida, la alerta de `temperatura` no se dispara: ese caso lo cubren `sonda` y `sin_datos`.
- `sin_datos` cubre cortes de luz, de Wi-Fi y placas colgadas. El evento `offline` de MQTT se muestra en el panel enseguida, pero la alerta espera `minutos_sin_datos` para no avisar por un corte de segundos.
- Una heladera puede tener más de una alerta activa a la vez (por ejemplo, `sonda` y después `sin_datos`).
- Orden de gravedad, de mayor a menor: `temperatura` > `sin_datos` > `sonda` (*propuesto*). La API devuelve las alertas activas en ese orden.

## Sin spam

- Cada alerta se registra en la tabla `alertas` con `inicio` y, al resolverse, `fin`.
- Se avisa **dos veces por alerta**: al dispararse y al resolverse. No se repite mientras sigue activa.
- Los recordatorios y el escalamiento (avisar al siguiente responsable si nadie responde) quedan para después del MVP (#25).

## A quién y por dónde

- Destinatarios: los usuarios con `recibe_alertas = true` para esa heladera (`usuario_heladera`).
- Cada destinatario recibe el aviso por **todos sus canales activos** (`canales_usuario`).
- Si un canal falla (por ejemplo, WhatsApp bloqueado), se registra el error y se sigue con los demás canales. Por eso cada responsable tiene que tener activo Telegram o mail (a confirmar, ver `decisiones.md`).

## Formato del aviso

Texto corto, legible en la notificación del celular:

```
🔴 ALERTA · Heladera 61 (piso 3, sala C)
Temperatura -66,1 °C desde las 19:04 (umbral -70 °C).
```

```
✅ RESUELTA · Heladera 61 (piso 3, sala C)
Temperatura -78,9 °C. Estuvo fuera de rango 23 min.
```

Para `sin_datos`: "Sin datos desde las 19:04 (posible corte de luz o de Wi-Fi)". Para `sonda`: "Sonda con lecturas inválidas desde las 19:04".

Horas en hora local (Argentina). Usar el número y la ubicación de la heladera, no su `id` interno.

## Watchdog

Además de evaluar las reglas, el servicio manda una señal periódica (cada minuto) a un servicio de monitoreo **externo** al servidor. Si la señal deja de llegar (se cayó el servidor, la luz o la red), ese servicio avisa por su cuenta (#24). Así un corte total no pasa en silencio.
