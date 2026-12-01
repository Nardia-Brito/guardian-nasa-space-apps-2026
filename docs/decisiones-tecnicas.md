# Decisiones técnicas de GUARDIÁN

En 48 horas el equipo cambió tres veces la forma de usar inteligencia artificial. Este documento explica cada cambio y por qué el diseño final quedó así.

## 1. Qué pedía el reto

*Create Health Monitoring Software for Astronauts on Space Missions*: una herramienta visual para que los astronautas evalúen su salud durante la misión. El reto sugería gráficos de cómo cambian los indicadores en el tiempo, colores para entender el estado de un vistazo y explicaciones simples sobre cómo medir, sin suponer que el astronauta sabe todo.

La rúbrica evalúa cinco criterios: **impacto, creatividad, validez, relevancia y presentación**. El demo debía durar como máximo 30 segundos o tener hasta 7 diapositivas, en inglés.

## 2. Evolución del modelo

| Etapa | Modelo | Qué responde | Problema |
|---|---|---|---|
| Idea inicial | IsolationForest (no supervisado) | «Este valor es raro» | No dice qué hacer |
| Después de la mentoría | RandomForest (supervisado) con 2 000 casos simulados y 9 situaciones | «Es hipoxia: activa el oxígeno» | Con datos simulados acertaba casi el 100 %, una cifra poco creíble para un jurado |
| Con datos reales | Prueba supervisada sobre los datasets NASA | — | AUC de 0.49 a 0.51 con 10 a 16 sujetos: igual que adivinar |
| **Diseño final** | **Estadística + reglas** | Semáforo y acción concreta | Auditable y reproducible |

El prototipo con RandomForest sí sirvió para algo: su curva de aprendizaje mostraba cómo un modelo mejora con más casos (de 52 % con 20 casos a 99 % con 1 000). Eso quedó como visión a futuro: cuando exista telemetría real de cada tripulante, se puede agregar una capa que aprenda.

## 3. Detección: cada tripulante es su propio control

Así trabaja la medicina espacial. El backend combina tres señales independientes:

1. **Línea base personal**: cuánto se aleja la medición de los valores previos al vuelo del mismo tripulante.
2. **Rango clínico de referencia**: los rangos publicados en el panel metabólico de NASA OSDR.
3. **Tendencia**: si el indicador empeora de forma sostenida, más allá de su ruido normal.

Si no hay datos suficientes, el sistema responde «no evaluable» en vez de adivinar.

## 4. Decisión: reglas que un médico puede revisar

El semáforo (verde, amarillo, naranja y rojo) se traduce en una acción concreta: **resolver solo**, **avisar a la tripulación** o **contactar a la Tierra**. Son reglas explícitas por cada peligro del vuelo espacial. Una acción como dar oxígeno de emergencia tiene que poder rastrearse hasta una regla.

La guía se adapta al destino de la misión. En órbita baja, «contactar a la Tierra» significa ayuda casi inmediata. En tránsito a Marte, el sistema aclara que no hay que esperar la respuesta, que puede tardar hasta 20 minutos.

## 5. Límites de autonomía

GUARDIÁN solo actúa por su cuenta cuando el astronauta no responde, y solo con acciones seguras, como alertar a la tripulación. Nunca medica ni hace algo irreversible sin una persona.

## 6. Por qué un modelo de lenguaje no decide alarmas

Se propuso usar un modelo de lenguaje local (Qwen en Ollama) para evitar falsas alarmas: por ejemplo, que no se dispare la alerta si el pulso sube durante el ejercicio. Se descartó para esa tarea porque:

- Una regla siempre da la misma respuesta; un modelo de lenguaje puede contestar distinto a la misma pregunta.
- Una regla la puede revisar un médico.
- Si el modelo se equivoca y frena una alarma real, la emergencia pasa desapercibida, que es el peor error posible para el sistema.

La solución fue una regla: si el valor sube un poco **durante el horario de ejercicio**, no hay alarma; si está muy fuera de lo normal, la alarma se dispara igual.

## 7. Voz

La transcripción usa Whisper. En las pruebas, los errores venían más de la calidad del audio que del texto: cuando alguien divaga o usa jerga, la transcripción falla. Por eso se propuso mejorar el audio antes de transcribirlo, y no usar un modelo para traducir. En el frontend, la voz siempre se puede reemplazar por texto escrito.

## 8. El frontend

- **Uso dual**: el afectado y sus compañeros usan el sistema al mismo tiempo o se pasan el control, según quién pueda actuar.
- **La salud primero**: antes del diagnóstico, una pantalla de estabilización con cinco acciones en orden. El ambiente de la cabina se revisa después.
- **Sin pedir lo que ya se sabe**: pulso, oxigenación y respiración llegan por telemetría y nunca se piden al usuario.
- **Cuerpo 3D propio en WebGL**, con una malla anatómica real preprocesada dentro del mismo archivo. No usa Three.js ni carga archivos externos, así que funciona sin internet. Rojo donde duele, verde donde medir.
- **Triaje guiado**: la declaración del paciente se complementa con preguntas de opción para el compañero. Siempre muestra tres hipótesis, una principal y dos alternativas, y no se presenta como «IA que diagnostica».
- **Dictado con revisión**: lo que se dicta pasa por *Interpretar → Confirmar* antes de llenar un campo. Si falta un número, avisa y no completa nada.
- **Una rama experimental (v8)** probó la narración libre en inglés con una base de 33 dolencias básicas. La versión oficial (v10) se quedó con el caso clínico completo y el modelo anatómico mejorado.
