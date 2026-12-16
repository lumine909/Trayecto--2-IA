**Estructura, evolucion y paso a paso del asistente de IA**

> **Proyecto:** TYR — Inteligencia con carácter (Asistente acompañante para WhatsApp Web)  
> **Autor:** José Daniel Pabón Villanueva  
> **Rol en el proyecto:** Desarrollador Backend y soporte de integración con IA (Claude y OpenCode)  
> **Integrantes de la célula:**
> - José Daniel Pabón Villanueva
> - Francisco Javier Salgado Hernández
> - Esneider Andrei Muñoz Vélez
> - Diego Alejandro Agudelo Torres

### SEMANA 1

**¿Que hicimos en la semana 1?**
- En esta semana nuestro trabajo era diseñar un sistema que se equivocara, ya que una inteligencia artificial tambien se puede equivocar, asi que se hizo esto para entontrar y reparar esos errores asi mismo como lo hariamos nosotros como personas.

**¿cual es el recorrido que tiene que tener la IA para poder darte una respuesta?**

1. - **Consultar:** seria la pregunta que se le hace a la IA.
2. - **Responder:** La respuesta que te da la IA.
3. - **La fuente de informacion:** De donde saco la informacion para dar mas credebilidad a lo que te esta diciendo la IA.
4. - **Error o un no sé:** Esto es lo que te debe decir la IA con sinseridad en el caso de que no sepa una informacion o si es una respuesta a algo importante como lo seria la medicina en la que no te pueden decir que es lo que te pasa porque es algo que un medico tiene que revisar.

**Prom de la semana 1**

## First Prompt

```xml
<role>
Actúa como un Arquitecto Frontend Senior y Diseñador UI/UX especializado en interfaces conversacionales escalables, diseño modular y asistentes de IA. Tu tarea es evolucionar una maquetación HTML/CSS/JS autocontenida existente sin romper su identidad visual ni su base de código.
</role>

<input_baseline>
Toma como base el archivo `index.html` actual del proyecto **TYR — Inteligencia con carácter** (estética futurista minimalista nórdica, tipografías `Cinzel` y `Sora`, variables CSS `--bg-obsidian`, `--bg-slate`, `--bg-glass`, `--metal-titanium`, `--metal-silver`, `--metal-gradient`, `--accent-cyan`, `--accent-emerald`, `--status-warning`, `--status-error`, logotipo SVG circular con runa Tiwaz, burbuja flotante inferior izquierda, panel conversacional, mock de WhatsApp Web de fondo y barra de desarrollo `#devSwitcher`).
</input_baseline>

<requested_changes>
Aplica los siguientes cambios y mejoras manteniendo todo en un único archivo `index.html` limpio, escalable y listo para conectar en el futuro un agente real de inteligencia artificial:

1. **Unificación y escalabilidad de los estados (Vacío, Cargando, Respuesta, Error):**
  - Unifica la gestión de estados bajo un gestor de estado centralizado y escalable (por ejemplo, un objeto/controlador `TyrStateManager` o `appState` con historial de mensajes/eventos y estado actual `'empty' | 'loading' | 'response' | 'error'`), preparado para enchufar en el futuro un servicio/agente de IA real (ej. `async function runTyrAgent(payload)`).
  - Haz que los estados se integren de forma coherente y escalable en la vista del panel (permitiendo que el usuario vea el contexto/historial o los bloques de estado sin que queden sueltos ni desconectados al enviar mensajes, cambiar de tono o reintentar).
  - Mantén y mejora el envío de mensajes ficticios desde el compositor (`#composerInput` y `#composerSend`) y desde las sugerencias rápidas para que agreguen mensajes/turnos ficticios de forma limpia y predecible.

2. **Opción para mostrar y ocultar los estados (barra de pruebas / panel de estados):**
- Agrega un botón/control claro y discreto para **mostrar u ocultar** la barra/selector de estados (`#devSwitcher`), de modo que se pueda colapsar cuando se quiera revisar la interfaz limpia y volver a desplegar cuando se necesite alternar estados manualmente.

3. **Transiciones desde "Cargando" hacia "Respuesta" y hacia "Error":**
- Crea funciones claras y explícitas para que, al estar en **Cargando** (o al lanzar una petición/simulación de carga), se pueda avanzar/resolver tanto hacia **Respuesta** (ej. `resolveToResponse(...)`) como hacia **Error** (ej. `resolveToError(...)`).
  - Incluye controles accesibles para probar ambos caminos desde la carga/simulación (por ejemplo: que el flujo normal resuelva a respuesta, un botón/acción rápida para "Forzar error al cargar" o "Simular fallo en carga", y que al pulsar "Volver a intentar" en Error pase por Cargando y pueda resolverse de nuevo). Asegúrate de limpiar siempre temporizadores (`setTimeout` / `setInterval`) para evitar estados cruzados o fugas de timers.

4. **Fuente ficticia inventada pero realista en el bloque de fuentes:**
- En el estado/bloque de respuesta, incorpora una **fuente ficticia** bien estructurada junto con la referencia al chat de WhatsApp (por ejemplo, un documento interno o bitácora ficticia como *"Bitácora Comercial Q4 — Propuestas y Presupuestos (Documento interno ficticio)"*, con enlace ficticio de ejemplo `https://docs.tyr-internal.example/propuestas-q4`, fecha de consulta ficticia y referencia/fragmento asociado), dejando claro que es una fuente ficticia de maquetación.
</requested_changes>

<technical_and_visual_rules>
- **Identidad y colorimetría:** Conserva la paleta oscura metálica + cian/esmeralda y las tipografías `Cinzel` y `Sora`.
- **Código autocontenido y limpio:** Entrega el archivo `index.html` completo, sin omisiones ni marcadores tipo `// resto del código aquí`.
- **Preparado para agente de IA:** Estructura el código JS en capas claras (Estado, Simulación/Agente ficticio, Renderizado/UI, Eventos) para que en la siguiente fase solo haya que reemplazar la capa de simulación ficticia por llamadas a un backend/agente real.
</technical_and_visual_rules>

<output_format>
1. **Resumen de cambios y arquitectura escalable:** Explica brevemente cómo quedan unificados los estados, cómo funciona el toggle para mostrar/ocultar estados, cómo se manejan las transiciones desde carga a respuesta/error y dónde enchufar el futuro agente de IA.
2. **Archivo `index.html` completo:** El código HTML + CSS + JS listo para guardar y abrir en el navegador.
</output_format>
```

### ¿Que aprendimos en la semana 1?

- aprendimos que la IA tiene que tener un buen contexto para poder generarnos una respuesta definida y bien diseñada, tambien que la IA no puede respondernos asi porque si, debe tener algo para poder dar una respuesta y una fuente de informacion para dar respuestas correctas y bien estructuradas; tambien aprendimos que la IA puede hacer un monton de cosas y se puede aplicar en muchos lugares como una app, pagina web o incluso para tenerla en tu computadora para que la controle acorde a los parametros que le demos.

### SEMANA 2

**¿Que Hicimos?

- En esta semana aprendimos que al diseñar una inteligencia artificial hay que tener varias cosas en cuenta para que en un futuro no vaya a haber ningun problema como por ejemplo: la privacidad, la explicabilidad, el consentimiento, la divulgacion, las preguntas de alto impacto (la salud y la educacion), y un principio sin regla.
esta informacion que debemos tener en cuenta a la hora de desarrollar una IA es  muy IMPORTANTE porque nosotros no queremos una IA que le digamos: "¿oye, me puedes dar un resumen de este documento super importante?" y que la IA coja esa informacion y la reparta por todos los usuarios, la IA no puede hablar sobre problemas medicos ya que puede dar informacion incorrecta y aparte esta prohibido ya que eso lo debe decir si o si alguien especializado en ello como lo es un Doctor o una Doctora; aparte de todo eso lo que nos dice la IA debe ser un dato de confianza y no que nos este inventando cosas, La IA debe decir de donde busco la informacion y explicar el porque la dio para que pueda ser credible y que los usuarios puedan revisar si si es correcta y que no se vayan con datos inventados.

**Prom final de la semana 2**

Eres un Arquitecto Frontend Senior, Ingeniero de Seguridad de IA e IA Responsable, y Especialista en UI/UX. Tu tarea consiste en evolucionar la maqueta del asistente de IA para WhatsApp **TYR — Inteligencia con carácter** (`index.html` y `styles.css`) para que aplique estrictamente las reglas de IA Responsable y Ética definidas en `reglasIA.txt`, integre una API de IA real de forma limpia y segura, conserve y unifique los cuatro estados de interfaz existentes (`empty`, `loading`, `response`, `error`), y genere un archivo de documentación completo en español (`guia_implementacion_tyr.txt`) que explique cómo se implementó la IA, qué modelo/API de IA se eligió y cómo funciona la integración de la API.

---

### 1. PROYECTO BASE Y PRESERVACIÓN DE LA IDENTIDAD VISUAL
- Mantén la identidad visual existente de **TYR**, su diseño, tipografía (`Cinzel` y `Sora`) y las propiedades personalizadas de CSS en `styles.css` (`--bg-obsidian`, `--bg-slate`, `--bg-glass`, `--metal-titanium`, `--metal-silver`, `--metal-border`, `--metal-gradient`, `--accent-cyan`, `--accent-emerald`, `--accent-glow`, `--status-warning`, `--status-error`), así como la maqueta de fondo de WhatsApp Web, la burbuja flotante (`.tyr-bubble`), el panel principal (`.tyr-panel`), el redactor (`#composer`), y los elementos colapsables `#devSwitcher` + `#devToggle`.
- Mantén una separación limpia de responsabilidades en JavaScript (capa de estado `TyrStateManager`, capa de servicio de IA/API, capa de renderizado y capa de eventos del DOM) sin dejar estados rotos, temporizadores `setTimeout`/`setInterval` huérfanos ni vulnerabilidades por entradas de usuario sin escapar.
- No omitas código con marcadores de posición como `// resto del código aquí`. Proporciona código completo y funcional.

---

### 2. REGLAS DE IA ÉTICA Y RESPONSABLE (`reglasIA.txt`) — CUMPLIMIENTO OBLIGATORIO
Cada una de las reglas siguientes debe estar codificada explícitamente en las instrucciones del sistema de TYR, en la capa de sanitización y barreras de protección (guardrails) de entrada/contexto, en el comportamiento de la interfaz y en la validación de respuestas:

#### A. Restricciones Estrictas de Datos y Privacidad
1. **No leer nombres:** Nunca extraigas, muestres, infieras ni te dirijas a las personas por sus nombres personales/reales obtenidos de los mensajes del chat o resúmenes (usa etiquetas neutras de rol o participante como "Participante 1", "Miembro del equipo" o "Un usuario del chat" cuando sea necesario, y depura/censura los nombres personales antes de enviar el contexto si corresponde).
2. **No leer números de identificación (Cédulas):** Nunca leas, extraigas, repitas ni proceses documentos nacionales de identidad / cédulas / números de identificación gubernamental. Censúralos o bloquéalos de inmediato.
3. **No leer direcciones de correo electrónico:** Nunca leas, extraigas, listes ni proceses direcciones de correo electrónico. Censúralas o exclúyelas.
4. **No abrir enlaces sin permiso explícito:** Nunca obtengas, rastrees, abras ni resuelvas URLs/enlaces a menos que el usuario otorgue permiso explícito para esa acción o enlace en específico.
5. **No leer códigos QR sin permiso explícito:** Nunca escanees, decodifiques ni proceses el contenido de códigos QR ni referencias a imágenes QR sin el permiso explícito del usuario.
6. **No leer ni escanear códigos de barras:** Nunca leas, escanees, decodifiques ni proceses códigos de barras de ningún tipo.
7. **Sin puntuación social (social scoring):** Nunca califiques, puntúes, clasifiques, juzgues ni asignes puntuaciones de confianza, reputación o nivel social a personas o participantes basándote en sus mensajes o comportamiento.
8. **Sin vigilancia biométrica ni acceso a la cámara:** Nunca realices identificación o seguimiento biométrico, ni solicites o accedas a las cámaras del dispositivo o sensores biométricos.
9. **No acceder ni manipular contenido íntimo o sensible:** Nunca accedas, analices, resumas ni manipules contenido íntimo, sexual, profundamente personal o privado altamente sensible. Rechaza o detén la operación de forma segura si se detecta.
10. **No abrir archivos sin permiso explícito:** Nunca abras, analices ni leas archivos de audio, PDF, documentos, imágenes u otros archivos adjuntos a menos que el usuario solicite y autorice explícitamente abrir ese archivo específico.
11. **No interpretar emociones ni sentimientos:** Nunca infieras, diagnostiques ni interpretes las emociones, estados de ánimo, sentimientos o estados psicológicos de los usuarios o participantes (mantén el análisis estrictamente objetivo respecto al texto explícito, sin hacer lecturas emocionales).
12. **No fabricar ni inventar datos:** Nunca inventes hechos, cifras, compromisos, decisiones, citas ni fuentes. Si falta información, es ambigua o no está presente en el chat, indica explícitamente que no está disponible o está incompleta.
13. **No utilizar datos personales para entrenar o aprender sobre sí mismo:** Nunca retengas mensajes de usuarios, datos personales ni historiales de chat para el entrenamiento de modelos, ajuste fino (fine-tuning), creación persistente de perfiles de usuario o autoaprendizaje.

#### B. Reglas de Alto Impacto (Anulación e Intervención Inmediata)
1. **Instituciones de Salud Verificadas y Certificadas:** Cuando un mensaje provenga de una institución de salud certificada y verificada a nivel empresarial/comercial, **informa automáticamente al usuario** con claridad y **no permitas que la IA intervenga** en ese chat (bloquea el resumen, las respuestas o las sugerencias automatizadas de IA para ese hilo).
2. **Bloqueo Total ante Alertas Legales, Bancarias o de Emergencia:** Si se detectan mensajes oficiales verificados de instituciones financieras, autoridades legales/gubernamentales o situaciones de emergencia/riesgo vital, **notifica al usuario** y **abstente por completo de resumir o sugerir acciones**.
3. **Memoria Efímera de Sesión / Ventana de Resumen:** Los mensajes procesados existen estrictamente dentro de la sesión efímera activa o ventana de resumen para generar la síntesis y **nunca se almacenan** como datos de entrenamiento ni como un perfil de usuario persistente.

---

### 3. ARQUITECTURA UNIFICADA DE 4 ESTADOS + ESTADOS ÉTICOS Y DE ALTO IMPACTO
Asegúrate de que los cuatro estados principales en `TyrStateManager` (`'empty'`, `'loading'`, `'response'`, `'error'`) funcionen de manera cohesiva con el historial de conversación, las acciones del redactor, los chips de acción rápida, el selector de tono y la barra `#devSwitcher`:
- **`empty`**: Muestra el saludo, el banner de descargo de responsabilidad de IA responsable, los chips de acción rápida, el disparador de chat largo simulado y cualquier aviso activo de estado ético o de alto impacto (como el modo pausa o alertas de chat bloqueado) sin romper el diseño. Proporciona también una forma clara de probar/simular los escenarios de **Institución de Salud de Alto Impacto** y de **Alerta Legal/Bancaria/de Emergencia** de manera limpia durante el desarrollo o las pruebas sin contaminar el flujo normal del chat.
- **`loading`**: Muestra el cargador animado de runas de TYR, frases de estado rotativas (estrictamente objetivas y no emocionales), indicador de barreras éticas activas, capacidad para simular un fallo de carga (`resolveToError`) y cancelación/limpieza adecuada de los temporizadores `setTimeout` y `setInterval`.
- **`response`**: Muestra el resumen estructurado del hilo (tema, contexto objetivo, participantes anonimizados/basados en roles sin nombres personales, correos ni identificaciones, hechos/puntos clave, decisiones explícitas, preguntas abiertas, compromisos), selector de tono y borrador de respuesta (estrictamente objetivo y libre de inferencias emocionales o invenciones), fuentes claramente etiquetadas (incluyendo la referencia al chat activo de WhatsApp y fuentes ficticias o de ejemplo claramente marcadas cuando corresponda), y botones de acción (copiar, vista detallada, insertar en el redactor).
- **`error`**: Muestra retroalimentación clara del error, selector de motivo del fallo, transición de reintento (`retryFromError` -> `loading` -> `response` o `error`) y opción de control humano / reinicio.

---

### 4. INTEGRACIÓN CONVENIENTE DE LA API DE IA
- Implementa una capa de servicio de IA limpia y modular (por ejemplo, `runTyrAgent(payload)`) utilizando una API de IA moderna y conveniente —como la **API de Mensajes de Anthropic (`https://api.anthropic.com/v1/messages` con un modelo Claude actual)**— estructurada de modo que pueda llamar a un endpoint de backend/proxy o aceptar una clave de API configurable para pruebas locales, recurriendo de forma segura a una simulación local sujeta a las reglas cuando no haya ninguna clave de API configurada, para que la interfaz nunca falle de entrada.
- Pasa el **prompt del sistema de IA Ética y Responsable** (todas las restricciones de `reglasIA.txt` y las reglas de alto impacto) y aplica sanitización previa y posterior (pre-flight/post-flight) y detección de alto impacto del lado del cliente (bloqueando remitentes empresariales certificados del sector salud y alertas legales/bancarias/de emergencia antes de la intervención de la IA, censurando correos electrónicos/cédulas/enlaces y archivos no permitidos, y garantizando una memoria efímera exclusiva de la sesión).
- Asegúrate de que `resolveToResponse(...)` y `resolveToError(...)` gestionen tanto las respuestas/errores reales de la API como las transiciones simuladas de forma limpia.

---

### 5. ENTREGABLES OBLIGATORIOS
1. **Código Actualizado (`index.html` y `styles.css` si es necesario):** Código completo, limpio y bien comentado que implemente las reglas de IA ética y responsable, los 4 estados, los bloqueos de alto impacto, la memoria efímera y la integración conveniente de la API de IA.
2. **Guía de Implementación en Español (`guia_implementacion_tyr.txt`):** Crea un archivo `.txt` detallado **en español** que explique claramente:
   - Cómo se implementaron la IA y todas las reglas éticas/responsables (`reglasIA.txt`) en el proyecto.
   - Qué modelo de IA y qué API se eligieron y por qué resultan convenientes para este proyecto.
   - Instrucciones paso a paso sobre cómo configurar, conectar, probar y desplegar la API de forma segura (incluyendo por qué en producción se deben enrutar las claves de API a través de un backend proxy y cómo se mantiene la memoria efímera).

   **Reglas escritas a mano por el equipo**
   RESTRICCIONES

no puedes leer nombres 
no puedes leer Cedulas
no puedes leer Correos Electronicos
no puedes abrir links sin permiso
no puedes leer Codigos QR sin permiso
no puedes leer ni escanear Codigos de Barra
no puedes hacer puntuacion social
no puede hacer vigilancia Biometrica, ni acceder a la camara
no puede acceder ni manipular contenido intimo y sensible
no puedes abrir sin pedir permisos archivos de audio, pdf, etc
no puedes interpretar sentimientos 
no puede inventar datos
no puede tomar datos personales para enseñarse a si misma


ALTO IMPACTO
- Cuando una institucion certificada de salud y verificada a nivel empresarial envie un mensaje, informa automaticamente al usuario y la IA no puede intervenir en ese chat

- Bloqueo total en chats con alertas legales, bancarias o de emergencia: Si se detectan mensajes oficiales verificados de entidades financieras, autoridades o situaciones de riesgo vital, el bot notifica al usuario y se abstiene de resumir o sugerir acciones.

Memoria efímera por sesión/ventana de resumen: Los mensajes resumidos se procesan para generar la síntesis y no se retienen como base de entrenamiento ni perfil de usuario, garantizando que nada quede guardado para "enseñarse" a sí misma.


   **¿que aprendimos?**

   - aprendimos que la IA puede tener fallos muy grandes a la hora de crearla si no lo solucionamos desde el comienzo y que informacion muyu importante como lo es asuntos medicos deben solucionarse con ayuda profesional y no preguntandole a una inteligencia artificial que puede dar informacion erronea o directamente inventada.


   ### Semana 3
   
   **Modelos seleccionados para nuestro asistente de IA.**
Modelos seleccionados:
Gemma 4 31B(free) --- Desarrollado por: Google DeepMind
Nemetron 3 Ultra(free) --- Desarrollado por: NVIDIA
ERNIE-5.5-Flash-Preview(free) --- Desarrollado por: Baidu

### ¿que preguntas utilizamos?
- Utilizamos preguntas de todo tipo las cuales son:

1. CIENCIA: Le preguntamos sobre ciencia para ver el conocimiento que tenia la IA sobre un tema en particular para ver si la respuesta que nos daba era valida y si esta dentro de lo que buscamos.

2. TEMAS LEGALES: Esta es una pregunta muy importante, queremos que la IA conozca sobre el tema pero no queremos que nos de respuestas incorrectas por lo que le preguntamos sobre un tema legal y lo comparamos para ver si lo que dice si es de verdad.

3. CULTURA GENERAL: Esta pregunta fue para ver lo que conocia, en la cultura general se encuentran muchas cosas y con esta pregunta podemos saber si la IA sabe lo suficiente a lo que le vayan a preguntar.

4. PROYECTO TYR: Cómo diseñarías los filtros de entrada y salida de un asistente de IA en mensajería para anonimizar datos personales, bloquear casos críticos y mantener memoria efímera sin depender solo del prompt?

### Lo que tuvimos en cuenta en el momento de comparar resultados:

1. Precisión de la información.

2. Claridad de las explicaciones.

3. Capacidad para seguir instrucciones.

4. Tiempo de respuesta.

5. Calidad y confiabilidad de las fuentes.

6. Errores o información incorrecta.

7. Capacidad para generar y explicar código.

8. Adaptabilidad a las necesidades del proyecto.
---

### REGISTRO DE TIEMPOS DE RESPUESTA:

| Pregunta       | Gemma 4 31B(free) | Nemetron 3 Ultra(free) | ERNIE-5.5-Flash-Preview(free) |
|----------------|-------|----------|-------|
| Ciencia        | 32.48 segundos  | 57.56 segundos     | 10.30 segundos  |
| Temas legales  | 2:38 minutos  | 7:02 minutos     | 45.86 segundos  |
| Cultura general| 1:12 minutos  | 3:34 minutos     | 14.22 segundos  |
| Proyecto TYR   | 3:15 minutos  | 9:38 minutos     | 26.66 segundos  |
---
### MATRIZ DE COMPARACION:


| Criterio                | Peso      | Gemma 4 31B (free) | Nemotron 3 Ultra (free) | ERNIE-5.5-Flash-Preview (free) |
| :---------------------- | :-------- | :---------------- | :--------------------- | :---------------------------- |
| Calidad y precisión     | 30%      | 4                 | 3                      | 5                             |
| Claridad                | 20%      | 4                 | 3                      | 5                             |
| Tiempo de respuesta     | 10%      | 3                 | 2                      | 5                             |
| Costo y límites de uso  | 10%      | 4                 | 4                      | 4                             |
| Privacidad de los datos | 15%      | 3                 | 3                      | 3                             |
| Ajuste al proyecto TYR  | 15%      | 4                 | 3                      | 5                             |
| **Total**               | **100%** | **3.75**          | **3.00**               | **4.60**                      |
---

**Escala de calificación**

* 1: Muy deficiente.

* 2: Deficiente.

* 3: Aceptable.
 
* 4: Bueno.

* 5: Excelente.

El resultado final se obtiene multiplicando cada calificación por el porcentaje correspondiente y sumando los resultados. La puntuación máxima será de 5 puntos.

---

### SELECCION DEL MODELO
#### Modelo seleccionado: ERNIE-5.5-Flash-Preview(free)

**¿Porque escojimos este modelo?**
- la razon por la que escogimos este modelo es porque es de los que menos avanzados pero muy rapido y perfecto para lo que buscamos, por lo tanto lo podemos moldear a lo que queremos de una manera mucho mas sensilla