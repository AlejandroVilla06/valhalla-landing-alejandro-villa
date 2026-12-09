# Prompts — uso de IA en el desarrollo

Trabajé el proyecto por fases: antes de implementar cada una, definí los requisitos técnicos
exigidos por el enunciado para esa fase (estructura HTML semántica, tokens de diseño en CSS,
breakpoint responsive en 913px, Plus A/B) y solo autoricé avanzar una vez revisado el resultado
de la anterior. Usé la IA como asistente de implementación bajo esas condiciones; las decisiones
de alcance, qué conservar y qué corregir fueron mías.

---

## 1. Estrategia del repositorio y reglas de trabajo

**Objetivo:** definir cómo iba a organizar el repositorio y bajo qué reglas de trabajo avanzaría
la IA como asistente, antes de tocar código.

**Lo que hice:** le pedí a la IA una lectura del enunciado y una recomendación de nombre de
repositorio. Con esa recomendación (`valhalla-landing-<nombre>-<apellido>`), **yo creé el
repositorio directamente en GitHub** desde mi cuenta y le mandé la captura de pantalla ya creado.
A partir de ahí fijé yo mismo la metodología de trabajo con la que íbamos a avanzar:

> "Creado el repo. no se te olvide commits por fase y pusheas cuando yo te diga que avancemos en
> la siguiente fase. Crea la carpeta del proyecto"

**Técnica:** instrucción + restricción explícita de proceso (un commit por fase autorizada, y
ningún push sin mi confirmación). Esa regla la impuse yo y se mantuvo durante toda la prueba.

**Resultado:** sobre esa base, la IA implementó cada fase y se detuvo a esperar mi autorización
en cada corte. Durante el análisis inicial también detectó varios párrafos del PDF que se
contradecían con las reglas explícitas del mismo enunciado (una marca distinta a usar sin
avisar, una excepción para un framework CSS prohibido, una nota que pedía agregar JavaScript
pese a la regla de "cero JavaScript"); revisé cada una y decidí no aplicar ninguna, siguiendo
siempre la regla general del enunciado por encima de la "excepción".

---

## 2. Avance por fases y corrección de la identidad de Git

**Objetivo:** cerrar correctamente la Fase 0 antes de autorizar la Fase 1, siguiendo los
requisitos técnicos propios de cada una (estructura de carpetas primero, luego el HTML
semántico, luego el CSS, y así sucesivamente).

**Contexto:** al revisar el resultado de la Fase 0 en GitHub, antes de dar luz verde a la
Fase 1, **detecté que el commit había quedado registrado con una cuenta de Git que no era la
mía** — un residuo de otro usuario que había dejado su sesión abierta en el mismo equipo
compartido de RIWI.

**Prompt exacto:**
> "Otra cosa estas haciendo las cosas desde otro perfil que esta registrado en esta terminal, no
> conozco esa cuenta, supongo que estaba iniciado en la terminal del pc de riwi, para que lo
> soluciones"

**Técnica:** diagnóstico propio de una inconsistencia real, con la corrección técnica resuelta
junto con la IA.

**Resultado:** identificamos que la configuración global de Git del equipo tenía la cuenta de
otro estudiante. Configuramos mi identidad real únicamente para este repositorio (sin alterar la
configuración global de la máquina compartida, por ser un equipo de uso común) y corregimos el
historial ya existente antes de continuar. Con el entorno ya corregido, autoricé el inicio de la
Fase 1 bajo los requisitos técnicos de HTML semántico del enunciado (jerarquía de encabezados,
accesibilidad, navegación por teclado), y seguimos el mismo esquema en las fases siguientes: CSS
con los tokens del sistema de diseño, breakpoint responsive en 913px, imágenes reales y el Plus A.

---

## 3. Revisión de código: origen real de los íconos

**Objetivo:** no aceptar un entregable solo porque "se ve bien" — revisar el código fuente de la
sección de servicios contra lo que exige el enunciado.

**Lo que hice:** al revisar el `index.html`, vi que los íconos estaban escritos directamente como
`<svg>` con `path` hechos a mano dentro del HTML, en vez de venir de una librería de íconos real
buscada en una web (Lucide o Heroicons, como pide el enunciado) y guardada como archivo en
`assets/icons/`, que es justo la carpeta que la estructura del repositorio ya contempla para eso.
Antes de aceptar esa sección, cuestioné el origen:

> "Pero antes de esto necesito que me expliques los iconos los creaste vos con el lenguaje SVG
> eso si esta permitido?, porque si no para corregirlos"

**Técnica:** revisión de código fuente + pregunta de verificación con justificación esperada, no
una simple confirmación de sí/no — la usé para forzar una comparación explícita contra la regla
exacta del enunciado y contra la estructura de carpetas ya definida.

**Resultado:** confirmé que no correspondía a la letra del enunciado y pedí reemplazarlos por
íconos reales, buscados en el repositorio oficial de Lucide y guardados como archivos físicos en
`assets/icons/`, usando esa carpeta para lo que estaba pensada en lugar de dejarla vacía.

---

## 4. Patrón de prompt técnico por fase

**Objetivo:** que cada fase se implementara exactamente contra los requisitos técnicos del
enunciado, no contra una interpretación libre, y que yo pudiera revisar y corregir antes de
seguir a la siguiente.

**Lo que hice:** para cada fase usé un patrón de prompt parecido: nombraba la fase, listaba los
requisitos técnicos puntuales exigidos por el enunciado para esa parte, y pedía una verificación
concreta al cerrarla. Un ejemplo real, para la fase de maquetación:

> "Implementa el CSS de la fase 2 mobile-first, con CSS vanilla (nada de frameworks), usando
> variables para los tokens del sistema de diseño (colores, radios, tipografía), Flexbox y Grid
> donde corresponda. Al terminar, verifica en el navegador que no haya overflow horizontal en
> 320px y dime qué decisiones tomaste y por qué."

**Técnica:** rol implícito (desarrollador que delega una tarea acotada) + tarea + restricciones
explícitas (sin frameworks, mobile-first) + criterio de verificación exigido como parte del
entregable, no como algo opcional.

**Resultado:** este patrón se repitió, ajustando los requisitos puntuales, en el resto de fases
(HTML semántico, responsive en 913px, imágenes reales, Plus A). En cada cierre revisé el
resultado contra el enunciado antes de autorizar que se avanzara.

---

## Reflexión: ¿en qué momento la IA me dio algo incorrecto y cómo lo detecté?

El caso más claro fue el de los íconos (punto 3): el resultado funcionaba y no violaba ninguna
regla explícita, pero no correspondía exactamente a lo que pedía el enunciado. Lo detecté
comparando la regla del PDF palabra por palabra contra lo entregado, en vez de asumir que
cualquier SVG ya era válido.

El segundo caso fue la identidad de los commits (punto 2): no fue un error de código sino una
condición del entorno que debió verificarse antes del primer commit. Lo noté revisando GitHub
directamente entre el cierre de una fase y la autorización de la siguiente — parte de mi propio
proceso de revisión fase por fase.

En ambos casos la lección fue la misma: que algo "funcione" no significa que cumpla exactamente
lo pedido ni que esté listo para defenderse ante un evaluador — eso lo decido yo, revisando cada
entrega contra el enunciado y contra mi propio criterio antes de autorizar el siguiente paso.
