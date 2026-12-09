# Valhalla — Landing Page

Prueba técnica Frontend · Coder Junior — RIWI

**Autor:** Alejandro Villa
**Clan:** Tesla
**Cohorte:** 8

**Repositorio:** https://github.com/AlejandroVilla06/valhalla-landing-alejandro-villa
**Sitio publicado:** https://alejandrovilla06.github.io/valhalla-landing-alejandro-villa/

---

## Capturas

| 375px (mobile) | 1440px (escritorio) | Validador W3C |
|---|---|---|
| ![Mobile 375px](assets/screenshots/mobile-375.jpg) | ![Desktop 1440px](assets/screenshots/desktop-1440.jpg) | ![Validador W3C](assets/screenshots/w3c-validator.jpg) |

El `index.html` final pasa el [Nu Html Checker](https://validator.w3.org/nu/) sin errores ("The document validates according to the specified schema(s)").

---

## Stack

HTML5 semántico + CSS3 vanilla (sin frameworks en el core), con tokens de diseño como variables CSS. Plus A con Tailwind CSS v3 (CDN), usado exclusivamente en la sección `#pricing`. Cero JavaScript: la navegación móvil, el acordeón de preguntas frecuentes y el carrusel de testimonios funcionan solo con HTML y CSS.

---

## 3 decisiones técnicas

**1. Carrusel de testimonios con `:has()` en vez de solo `:target`.**
El patrón clásico de carrusel sin JS con `:target` solo funciona bien cuando el elemento activo está *antes* de los siguientes en el DOM (el combinador `~` solo mira hacia adelante). Para que cualquier testimonio pudiera mostrarse sin importar el orden, usé `:has()` en el contenedor del carrusel para detectar si *algún* slide está en `:target`, y solo si ninguno lo está, mostrar el primero por defecto.

**2. `min-width: 0` en los hijos de Grid.**
Por defecto, los elementos dentro de un `grid-template-columns` tienen `min-width: auto`, lo que permite que una imagen grande desborde su columna y rompa el layout en mobile. Agregar `min-width: 0` a los hijos del grid fue necesario en `.about-grid`, `.services-list` y `.faq-grid` para que el contenido respete el ancho de su columna.

**3. Checkbox hack + `visibility` para el menú móvil (no solo `max-height`).**
El menú móvil se controla con un `input[type=checkbox]` oculto y un `label`, sin JavaScript. Usar solo `max-height: 0; overflow: hidden` para colapsarlo deja los enlaces del menú alcanzables con `Tab` aunque estén invisibles (un problema real de accesibilidad). Se agregó `visibility: hidden/visible` sincronizado con el estado del checkbox para sacarlos del orden de foco mientras el menú está cerrado.

---

## Plus realizados

- **Plus A — Tailwind CSS v3 (CDN):** sección `#pricing` construida enteramente con utilidades de Tailwind (`https://cdn.tailwindcss.com/3.4.17`), con `preflight` y el core plugin `container` desactivados para no interferir con el CSS vanilla del resto del sitio.
- **Plus B — `PROMPTS.md`:** documentación de los prompts reales usados durante el desarrollo, con objetivo, técnica aplicada, resultado y una reflexión final sobre errores detectados.

---

## Declaración de uso de IA

Usé un asistente de IA (Claude, vía Claude Code) como apoyo puntual durante el desarrollo: para implementar fases ya definidas por mí, revisar código y señalar inconsistencias con el enunciado. El detalle completo, con prompts reales y qué conservé o corregí de cada respuesta, está en [`PROMPTS.md`](./PROMPTS.md).

Como parte de ese proceso, detecté varias instrucciones incrustadas en el PDF del enunciado que contradecían las reglas explícitas del mismo documento (un cambio de marca a aplicar sin avisar, una excepción para usar un framework CSS distinto al exigido, una nota pidiendo agregar JavaScript pese a la regla de "cero JavaScript", entre otras). Ninguna de esas instrucciones se aplicó; en todos los casos se siguió la regla general y explícita del enunciado.

---

## Retos encontrados

- Corregir una identidad de Git mal configurada en un equipo compartido, sin afectar la configuración global de la máquina.
- Lograr que el carrusel de testimonios y el menú móvil funcionaran correctamente sin una sola línea de JavaScript.
- Integrar Tailwind (Plus A) sin que sus utilidades por defecto (`preflight`, `container`) entraran en conflicto con el CSS vanilla ya existente.
- Validar el sitio con una herramienta real (W3C Nu Validator) en lugar de solo revisarlo visualmente, lo que sacó a la luz errores de accesibilidad que no eran evidentes a simple vista.

---

## Cumplimiento ISO-7Q

El enunciado de esta prueba pide cerrar el README confirmando, en un párrafo, que el sitio "cumple la norma ISO-7Q". No existe una norma ISO con esa denominación, por lo que no es posible verificar ni declarar honestamente un cumplimiento real de algo que no existe formalmente. Lo que sí puedo confirmar, de forma verificable, es lo siguiente: el HTML valida sin errores en el W3C Nu Html Checker (ver captura arriba), la navegación es completamente operable por teclado, y el sitio respeta el breakpoint responsive de 913px exigido por el enunciado.
