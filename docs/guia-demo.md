# Cómo usar la demo de GUARDIÁN

**Demo en vivo:** https://nardia-brito.github.io/guardian-nasa-space-apps-2026/frontend/

También funciona descargando la carpeta [`frontend/`](../frontend/) y abriendo `index.html` en Chrome o Edge. El archivo `countdown_5_to_1.mp3` tiene que estar en la misma carpeta.

**El caso:** misión lunar en Orion, día 4. Durante el almuerzo, la tripulante CREW-02 empieza a tener dificultad para respirar.

## Controles

| Control | Qué hace |
|---|---|
| **Siguiente ▶** o flecha → | Avanza un paso del caso (sirve si el micrófono falla) |
| **◀ Atrás** o flecha ← | Retrocede un paso y conserva lo ya llenado |
| **↺** | Reinicia todo |
| Tecla **A** | Abre o cierra la consola con la telemetría de los 4 tripulantes |
| Arrastrar sobre el cuerpo 3D | Gira 360°. Rueda o pellizco para el zoom. **Reset View** vuelve al frente |

La barra inferior es solo para presentar el demo; no es parte de la tableta real. Toca la pantalla una vez al inicio para que se escuche el audio.

## Paso a paso

**0. Reposo.** La tableta muestra la hora de la misión y el calendario de la tripulación. No hay datos de salud a la vista.

**1. Disparar la emergencia.** Pulsa **A**, luego *Disparar emergencia CREW-02*, y vuelve a pulsar **A** para ocultar la consola. Los signos vitales cambian solos hasta que la oxigenación llega a 88 %.

**2. ¿Estás bien?** Suena una cuenta regresiva de 5 segundos.
- **Necesito ayuda** abre la consulta.
- **Estoy bien** cancela y reinicia todo.
- Si nadie responde, se avisa a toda la tripulación.

**3. Alerta a la tripulación.** El aviso no muestra el nombre del afectado, solo la ubicación y la distancia de cada compañero. Pulsa **Estoy yendo**.

**4. Triaje (habla la paciente).** Pulsa el micrófono y di:

> Me cuesta respirar. Siento presión en el pecho y me pican el cuello y los brazos.

Pulsa **Guardar declaración**. El pecho, el cuello y los brazos se marcan en rojo, y aparecen tres hipótesis.

**5. Preguntas (responde el compañero).**
- *¿Qué cambio adicional observas?* → **A**: ronchas en la piel e hinchazón de labios. Se habilita el aviso urgente de epinefrina y oxígeno.
- *¿Qué detalle puedes confirmar?* → **A**: empezó pocos minutos después de comer y ahora tiene voz ronca. Aparece la sospecha de **anafilaxia** y el sistema pasa solo a las verificaciones.

**6. Verificaciones (habla el compañero).** En cada una: dictar, **Interpretar**, **Confirmar** y **Guardar verificación**.
- Presión arterial, con el halo verde en el brazo: *«Presión arterial: 82 sobre 48 milímetros de mercurio.»*
- Auscultación, con los puntos verdes en el tórax: *«Se escuchan silbidos al exhalar en ambos pulmones. Hay entrada de aire en ambos lados.»*
- Piel y vía aérea: confirmar los hallazgos ya observados.

**7. Qué hacer ahora.** Marca las acciones en orden: epinefrina, oxígeno, asegurar y vigilar a la paciente, y reevaluar. Luego pulsa **Avanzar 5 minutos** para la reevaluación, **Generar reporte final** y **Enviar**. El reporte avanza hasta *Enviado*; el estado *Recibido* no se marca a propósito.

## Límites

- Es un caso clínico preparado. Las hipótesis y sus porcentajes siguen el guion del caso.
- Las acciones mencionan tipos de medicamento sin dosis, a propósito: la dosis la indica la etiqueta del kit o el médico de vuelo.
- El dictado usa el reconocimiento de voz de Chrome, que necesita internet. Todo lo demás funciona sin conexión.
- Los datos de la tripulación son fijos en esta demo. En el sistema completo vendrían del [backend del equipo](https://github.com/valboder/NASA-Space-challenge-2026).
