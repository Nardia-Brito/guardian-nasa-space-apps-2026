<p align="center">
  <img src="media/banner.png" alt="GUARDIÁN: monitoreo y respuesta médica para astronautas. NASA Space Apps Challenge 2026, Guayaquil. 4.º lugar entre 38 equipos" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Space_Apps_2026-4.%C2%BA_lugar-FF7A2F?style=for-the-badge&labelColor=0A1A36" alt="Space Apps 2026: 4.º lugar">
  <img src="https://img.shields.io/badge/Frontend-HTML_%C2%B7_CSS_%C2%B7_JS-1F4F9E?style=for-the-badge&logo=html5&logoColor=white&labelColor=0A1A36" alt="Frontend HTML, CSS y JS">
  <img src="https://img.shields.io/badge/3D-WebGL-1F4F9E?style=for-the-badge&logo=webgl&logoColor=white&labelColor=0A1A36" alt="WebGL">
  <img src="https://img.shields.io/badge/Backend-Flask_%C2%B7_SQLite-1F4F9E?style=for-the-badge&logo=flask&logoColor=white&labelColor=0A1A36" alt="Flask y SQLite">
  <img src="https://img.shields.io/badge/Datos-NASA_OSDR_%C2%B7_LSDA-1F4F9E?style=for-the-badge&labelColor=0A1A36" alt="Datos NASA OSDR y LSDA">
</p>

<p align="center">
  <a href="https://nardia-brito.github.io/guardian-nasa-space-apps-2026/frontend/"><img src="https://img.shields.io/badge/Probar_la_demo_en_vivo-%E2%86%92-FF7A2F?style=for-the-badge&labelColor=0A1A36" alt="Probar la demo en vivo"></a>
</p>

<p align="center">
  <b>GUARDIÁN</b> vigila la salud de una tripulación en el espacio sin que nadie tenga que hacer nada.<br>
  Cuando detecta un riesgo pregunta <i>«¿Estás bien?»</i>, y si el astronauta no puede responder, <b>alerta a sus compañeros</b><br>
  y los guía paso a paso: qué hacer primero, qué medir y dónde, y qué acciones tomar.
</p>

<p align="center">
  <sub>Reto: <i>Create Health Monitoring Software for Astronauts on Space Missions</i> · Misión Nébula, ÉPICO, Guayaquil · 14 y 15 de noviembre de 2026<br>
  Equipo del capítulo estudiantil <b>AIAA ESPOL</b></sub>
</p>

<br>

<img src="media/cifras.png" width="100%" alt="48 horas, 6 integrantes, 38 equipos en Guayaquil, 4.º lugar a 0.5 del podio, 1828 observaciones, 6 datasets NASA">

<br><br>

<img src="media/galeria_48h.png" width="100%" alt="El equipo programando de madrugada, posando con el cartel de Space Apps y trabajando junto a los demás equipos">

<img src="media/divisor.png" width="100%" alt="">

## El reto

En una misión larga a la Luna o a Marte no hay hospital, y un mensaje a la Tierra puede tardar hasta 20 minutos en llegar. El Programa de Investigación Humana de la NASA agrupa los riesgos del vuelo espacial en cinco: **radiación, aislamiento, distancia a la Tierra, cambios de gravedad y ambiente cerrado**.

El reto pedía una herramienta visual que ayude a los astronautas a evaluar su propia salud, sin dar por hecho que saben de medicina: qué medir, cómo medirlo y qué hacer con el resultado.

## Nuestra respuesta

<img src="media/caracteristicas.png" width="100%" alt="Monitoreo pasivo, actúa si no hay respuesta, triaje por voz en 3D y decisiones auditables">

GUARDIÁN funciona en tres modos que se pasan el control entre sí:

| Modo | Cuándo | Qué hace |
|---|---|---|
| **Pasivo** | Siempre | Analiza cada lectura contra la línea base del tripulante, los rangos clínicos de la NASA y su tendencia. Si hay riesgo, la nave restringe actividades, pero nunca bloquea soporte vital, comunicación ni atención médica |
| **Automático** | Cuando el riesgo es serio | Pregunta *«¿Estás bien?»* con cuenta regresiva. Si no hay respuesta, todas las tabletas se encienden con la alerta y la ubicación, y el primer compañero que toca *«Estoy yendo»* queda a cargo |
| **Activo** | Cuando alguien atiende el caso | Guía en tres pasos: **qué siente**, **qué medir** y **qué hacer**. Primero estabiliza a la persona y recién después revisa el ambiente |

La idea de actuar cuando el astronauta no puede hacerlo surgió en la mentoría: que el sistema sea la mano derecha del astronauta cuando él no puede actuar.

<img src="media/divisor.png" width="100%" alt="">

## La interfaz

<p align="center">
  <img src="media/demo_flujo.gif" width="100%" alt="Recorrido de la interfaz: reposo, ¿estás bien?, alerta a la tripulación, triaje en 3D, verificaciones y acciones">
</p>

<table>
<tr>
<td width="38%" align="center" valign="middle">
  <img src="media/modelo_3d_giro.gif" width="100%" alt="Modelo anatómico 3D girando: en rojo las zonas con síntomas y en verde dónde medir">
</td>
<td width="62%" valign="middle">

### Un cuerpo humano en 3D, hecho a mano

El visor usa una **malla anatómica real** y está programado directamente en **WebGL**, sin Three.js ni otras librerías, para que funcione **sin internet**, como tendría que funcionar en una nave.

- Se gira 360° arrastrando y se acerca con la rueda o pellizcando.
- **Rojo** donde el paciente o su compañero declaran un síntoma.
- **Verde** donde hay que colocar un instrumento o revisar.
- Los halos son fijos y se dibujan sobre la superficie, así que no parpadean al girar.

</td>
</tr>
</table>

<img src="media/interfaz_flujo.png" width="100%" alt="Las seis pantallas de GUARDIÁN">

Toda la tableta es **un solo archivo HTML, CSS y JavaScript**. Solo el dictado por micrófono necesita conexión; también se puede escribir.

**[Abrir la demo en vivo](https://nardia-brito.github.io/guardian-nasa-space-apps-2026/frontend/)** · Recorre el caso con las flechas ← → o el botón *Siguiente*, y abre la consola de telemetría con la tecla **A**. La guía paso a paso, con las frases para dictar, está en **[docs/guia-demo.md](docs/guia-demo.md)**.

<img src="media/divisor.png" width="100%" alt="">

## Arquitectura

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#0A1A36','primaryTextColor':'#F4F8FF','primaryBorderColor':'#2F6FDB','lineColor':'#FF7A2F','secondaryColor':'#102A55','tertiaryColor':'#EAF1FB','clusterBkg':'#EAF1FB','clusterBorder':'#1F4F9E','fontFamily':'Inter, Segoe UI, Arial'}}}%%
flowchart LR
    subgraph S["Sensores pasivos"]
        A1["Audífono"]
        A2["Saco de dormir"]
        A3["Baño"]
        A4["Cabina"]
    end
    subgraph B["Backend · Flask MVC + SQLite"]
        D1["Detección<br/>línea base personal<br/>rangos NASA · tendencia"]
        D2["Decisión<br/>reglas auditables<br/>por peligro"]
        D3["Interlock de la nave"]
    end
    subgraph F["Frontend · tabletas de la tripulación"]
        F1["Reposo"] --> F2["¿Estás bien?"]
        F2 --> F3["Alerta a la tripulación"]
        F3 --> F4["Estabilizar"]
        F4 --> F5["Síntomas por voz"]
        F5 --> F6["Mediciones guiadas"]
        F6 --> F7["Acciones y reporte a la Tierra"]
    end
    S --> D1 --> D2
    D2 --> D3
    D2 --> F2
```

<img src="media/divisor.png" width="100%" alt="">

## Mi aporte

En un equipo de seis, tuve dos roles:

**Coordinación.** Estudié la rúbrica oficial y lo que pedía la entrega, preparé las preguntas para los mentores, repartí las tareas con un entregable claro para cada integrante y organicé las revisiones del equipo durante la noche.

**Frontend de GUARDIÁN.** Diseñé y llevé la interfaz de las tabletas por diez versiones, con Claude como asistente de programación:

| Versión | Qué se agregó |
|---|---|
| v1 | Las 4 pantallas: inicio de la tripulación, síntomas, mediciones y acciones |
| v2–v3 | Uso dual: la tableta del afectado y la del compañero, con escalamiento automático a los 20 s |
| v4 | Controles para presentar la demo (atrás, siguiente, reinicio) y un solo caso clínico de principio a fin |
| v5 | **La salud primero**: pantalla *Estabilizar* antes del diagnóstico; el ambiente se revisa después |
| v6 | Cuerpo humano **3D interactivo en WebGL** propio (sin librerías, funciona sin internet): rojo donde duele, verde donde medir |
| v7 | Halos fijos sin parpadeo, torso anatómico esculpido, una sola alerta en pantalla y lenguaje operativo real |
| v8 | Prototipo experimental de narración libre en inglés: 33 dolencias básicas y mediciones que se recalculan según lo que se cuenta |
| **v10** | **Versión oficial**: malla anatómica real en el visor 3D y el caso clínico completo, de la alerta hasta el reporte enviado a la Tierra |

También trabajé con Santiago en un prototipo con **RandomForest** sobre datos simulados, que mostraba cómo un modelo mejora con más casos. Al final el equipo no lo usó para decidir alarmas; abajo explico por qué.

<img src="media/divisor.png" width="100%" alt="">

## Decisiones técnicas

La parte más interesante del proyecto fue decidir **qué tipo de IA usar y para qué**:

1. **Empezamos con IsolationForest**, que detecta lo «raro», pero no dice qué hacer.
2. **El mentor pidió que el sistema actúe solo** si el astronauta está incapacitado. Probamos un **RandomForest** que aprende qué acción tomar.
3. **El equipo del backend midió** que con los datos reales de la NASA disponibles un modelo supervisado acertaba como el azar (AUC de 0.49 a 0.51 con 10 a 16 sujetos).
4. **Decisión final:** la detección usa estadística (línea base personal, rangos clínicos y tendencia), y la decisión usa **reglas explícitas que un médico puede revisar**. Una acción como dar oxígeno debe poder rastrearse hasta una regla.
5. **Un modelo de lenguaje nunca baja una alarma.** Para evitar falsas alarmas durante el ejercicio se usa una regla simple, porque si un modelo se equivoca y frena una alarma real, nadie ve la emergencia.

Más detalle en **[docs/decisiones-tecnicas.md](docs/decisiones-tecnicas.md)**.

<img src="media/divisor.png" width="100%" alt="">

## Datos de la NASA

| Fuente | Para qué se usó | Peligro |
|---|---|---|
| NASA OSDR · LSDS-8, panel metabólico | Calcio, glucosa, albúmina y creatinina, y los rangos clínicos de referencia | Gravedad |
| NASA LSDA · MR001G | Hormonas ANP (desplazamiento de fluidos) y ACTH (estrés) | Gravedad y aislamiento |
| NASA LSDA · BRSMAct | Sueño medido por actigrafía, hasta 60 días por sujeto | Aislamiento |
| NASA LSDA · BRSMCF | Ecocardiografía antes, durante y después del reposo prolongado | Gravedad |
| Escenarios de emergencia del reto | CO₂, temperatura, radiación y distancia a la Tierra por entorno | Distancia y ambiente |

En total, **1 828 observaciones**, cada una marcada como real, simulada o derivada. Los estudios de reposo prolongado son el análogo terrestre estándar de la microgravedad, y sus límites quedaron documentados.

<img src="media/divisor.png" width="100%" alt="">

## El equipo

| Integrante | Rol en GUARDIÁN | En AIAA ESPOL |
|---|---|---|
| **Nardia** | Coordinación, rúbrica y mentorías · frontend de las tabletas | Coordinadora de proyectos de investigación |
| Andre | Pitch, presentación y diseño | Presidente del capítulo |
| Arelys | Investigación médica y documentación | Miembro |
| Valeska | Base de datos y backend | Miembro |
| Santiago | Análisis de datos y prototipo de IA | Miembro |
| David | Revisión del backend y sus servicios | Miembro |

El backend completo, con la base de datos, la detección y la API, está en el repositorio del equipo: **[valboder/NASA-Space-challenge-2026](https://github.com/valboder/NASA-Space-challenge-2026)**.

## Resultado

**4.º lugar entre 38 equipos** en la sede de Guayaquil, a medio punto del podio, en la primera hackathon del capítulo AIAA ESPOL. [Ver la publicación del capítulo](https://www.instagram.com/p/DgAnF9kIEr-/).

<img src="media/divisor.png" width="100%" alt="">

## Lo que aprendí

- **Coordinar bajo presión**: convertir una rúbrica en tareas concretas y mantener a seis personas alineadas durante 48 horas.
- **Diseño de interfaces para emergencias**: pantallas que funcionan con una persona asustada, con voz y texto, y que no dependen de que el afectado pueda responder.
- **Gráficos 3D en WebGL** desde cero, sin librerías externas, para que todo funcione sin internet.
- **Elegir la IA correcta**: medir antes de entrenar, y preferir reglas auditables cuando una decisión afecta la vida de alguien.
- **Contar una historia técnica**: un demo de 30 segundos y una presentación ante jueces.

<img src="media/divisor.png" width="100%" alt="">

## AIAA ESPOL

GUARDIÁN fue la **primera hackathon del capítulo estudiantil AIAA ESPOL** (American Institute of Aeronautics and Astronautics), donde soy **coordinadora de proyectos de investigación**.

<p align="center">
  <img src="media/galeria_aiaa.jpg" width="100%" alt="Nardia observando por un telescopio en la feria AERO TECH, integrantes del equipo en la sede de Space Apps Guayaquil y el stand de Astrociencias Ecuador">
  <br><sub>Izquierda y abajo: feria AERO TECH, stand de Astrociencias Ecuador · Derecha: NASA Space Apps Challenge 2026, sede Guayaquil</sub>
</p>

<sub>**Uso de IA:** el frontend se programó con asistencia de Claude (Anthropic), como se declaró en la entrega del reto. No se usaron logos ni material de marca de la NASA en el contenido generado.</sub>

<img src="media/divisor.png" width="100%" alt="">

<p align="center">
  <b>Nardia Brito</b><br>
  <sub>Estudiante de Ingeniería Mecatrónica · ESPOL<br>Coordinadora de proyectos de investigación · AIAA ESPOL</sub>
</p>
