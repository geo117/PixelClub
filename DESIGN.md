# DESIGN.md — PixelClub

Sistema visual implementado en `index.html`. Es la referencia para cualquier cambio futuro:
si algo no está aquí, se decide aquí antes de escribir CSS.

## Mundo

Interfaz nocturna de streaming: campo violeta profundo, un solo foco de luz, marcas de
registro de sprite sheet y una línea de señal. No es glassmorphism ni neón cyberpunk: el
color está en superficies planas y el detalle está en las líneas de 1px, no en los brillos.

## Tokens de color

| Token | Valor | Uso |
|---|---|---|
| `--bg` | `#0F0B1F` | Fondo de página (pin del brief) |
| `--bg-deep` | `#0A0717` | Pie de página y menú móvil abierto |
| `--card` | `#1C1535` | Tarjetas y panel del formulario (pin) |
| `--card-2` | `#241A45` | Superficie elevada (reservada) |
| `--field` | `#150F2B` | Fondo de inputs y chips |
| `--primary` | `#7C3AED` | Violeta de área: foco del hero y banda del plan (pin) |
| `--accent` | `#22D3EE` | Señal: reglas, focus, chips activos, cifras (pin) |
| `--cta` | `#FACC15` | **Solo** acción principal (pin) |
| `--ink-on-cta` | `#1A1405` | Texto sobre el CTA (pin: texto oscuro) |
| `--text` | `#F8FAFC` | Texto principal (pin) |
| `--text-2` | `#BFB2DE` | Texto secundario — lavanda, nunca gris |
| `--text-3` | `#8E82B4` | Notas, placeholders, medidas |
| `--line` | `rgba(167,139,250,.20)` | Hairline base |
| `--line-2` | `rgba(167,139,250,.36)` | Bordes de controles |
| `--danger` / `--danger-text` | `#FB7185` / `#FDA4AF` | Error de campo |

Reglas: el amarillo no se usa para nada más que la acción de registro. El cian nunca
rellena un bloque grande; vive en líneas, iconos y estados. Los grises no existen: todo
texto secundario se tiñe de la familia violeta.

## Tipografía

- **Display: Orbitron** 700/800. Títulos `h1`–`h3` y el wordmark. Tracking `-.02em` a `-.035em`.
- **Texto: Inter** 400–700. Cuerpo 16px (17px en desktop), `line-height` 1.6–1.65.
- **Cifras:** los precios (`$25.000`) van en **Inter**, no en Orbitron. Orbitron dibuja el
  cero con una barra diagonal y a tamaño de titular se lee como "25.OOO". La cifra manda
  sobre el estilo. `font-variant-numeric: tabular-nums` en precios, contadores y medidas.
- Escala: `h1` `clamp(2.05rem, 1.15rem + 3.6vw, 3.9rem)`; `h2` `clamp(1.5rem, 1rem + 2.1vw, 2.3rem)`;
  cuerpo `1rem` → `1.0625rem`; notas `.8125rem`.
- Medida de línea: 44–56ch en párrafos, 18–22ch en titulares.

## Layout

- Contenedor `1160px`, gutter `1.25rem` (móvil) / `2rem` (≥960px).
- Escala de sección: `padding-block: clamp(3.5rem, 7vw, 7rem)`; más espacio arriba del
  título que debajo.
- Breakpoints: `560` (detalles del selector), `600` (proporción de medios), `760` (rejillas de
  3), `820` (galería), `880` (nav de escritorio), `960` (hero a dos columnas y reglas de sección).
- Hero: una columna hasta 960 (texto → formulario → imagen, en ese orden, como pide el brief);
  dos columnas después, copy+form a la izquierda, marco 5:6 a la derecha.
- Cabecera de sección: rejilla `1fr / .85fr` en desktop; el título ocupa la izquierda y la
  regla de 1px corre desde el 54% hasta el borde con la marca de píxeles al final.

## Componentes

- **Botón** `min-height 52px` (44 en `--sm`), radio 12px, `line-height 1.3`. CTA amarillo con
  sombra neutra (`rgba(6,3,16,.85)`), nunca un halo de color.
- **Input** 52px, radio 11px, borde `--line-2`; en foco borde cian + anillo `0 0 0 4px rgba(34,211,238,.16)`.
  El foco de teclado siempre reemplaza el `outline`, nunca lo elimina.
- **Chip de género**: `button` con `aria-pressed`; píldora de 44px, cuadrado de 8px a la
  izquierda que se enciende en cian al seleccionar.
- **Tarjeta**: radio 14–20px. La elevación se declara **una vez**: borde de 1px, sin sombra.
- **Opinión (`.voice`)**: comilla rellena en cian al 62% + `blockquote` en 15px/1.6 + pie con
  iniciales en círculo, nombre y ciudad, separado por un hairline. La rejilla es 1 / 2 / 3
  columnas según el ancho y los pies se alinean abajo con `margin-top:auto`, así que todas las
  tarjetas de una fila cierran a la misma altura.
- **Diálogo de confirmación (`.modal`)**: capa fija con fondo `rgba(6,3,16,.78)`, tarjeta centrada
  de 26rem (máx. `26rem`, 100% del ancho con 1.25rem de margen), icono de check en círculo cian,
  título en Orbitron, datos en `dl` con etiquetas de 12px alineadas a la izquierda y valores a la
  derecha, CTA amarillo de ancho completo. Entra con `translateY(12px) scale(.97)` → reposo en
  260ms y el check se dibuja con `stroke-dashoffset` a los 100ms. Cierra con botón, `Esc` o clic
  en el fondo; atrapa el foco y lo devuelve al botón que lo abrió.
- **Medio (`.media`)**: degradado violeta + marca de píxeles + nombre de archivo visible;
  la `<img>` real lo cubre sola si existe en `img/`, y se quita del DOM si falla.
- **Marca de píxeles (`.pix`)**: escalera diagonal de bloques de 8px. Aparece al final de cada
  regla de sección y en los marcadores de imagen. Es el único adorno recurrente.

## Movimiento

- Un solo momento orquestado: el hero entra en cascada (`--s:0..3`, 110ms de separación) con
  `cubic-bezier(.16,1,.3,1)`.
- El resto son revelados por `IntersectionObserver` con 70ms de escalonamiento (`--d`).
- Nada se anima al pasar el mouse salvo controles reales (botones, chips, enlaces).
- `prefers-reduced-motion`: todo a `.001ms` y los revelados forzados a visible.
- Sin JS, el contenido se ve completo: las clases de movimiento cuelgan de `html.js`.

## Superficies del navegador

Selección cian translúcida, scrollbar violeta, `caret` nativo, `scroll-padding-top` igual a
la altura del menú fijo, `color-scheme: dark` para que los controles nativos acompañen.
