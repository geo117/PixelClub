# Instrucciones para generar la landing page de PixelClub

## 1. Tu tarea
Actúa como diseñador UX/UI y desarrollador front-end. Crea la landing page de **PixelClub** en **un solo archivo `index.html`**, con el CSS dentro de `<style>` y el JavaScript dentro de `<script>`. Entrega el código completo, sin omitir partes.

## 2. Contexto del negocio
- **Negocio:** PixelClub, videojuegos en la nube por suscripción mensual.
- **Precio:** $25.000 COP al mes.
- **Problema:** consolas, computadores potentes y juegos cuestan demasiado.
- **Cliente ideal:** jóvenes colombianos de 16 a 30 años que buscan ofertas.
- **Tecnología:** computación en la nube y Big Data (recomendaciones).
- **Objetivo de la página:** MVP con método Mago de Oz para validar el interés. Es una prueba piloto: **no se cobra ni se piden datos de pago**.

## 3. Diseño
- Estilo gamer, moderno y limpio, en español de Colombia.
- Primero para celular (responsive), y adaptable a computador.

| Uso | Color |
|---|---|
| Fondo | `#0F0B1F` |
| Tarjetas | `#1C1535` |
| Principal | `#7C3AED` |
| Acento | `#22D3EE` |
| Botón (CTA), con texto oscuro | `#FACC15` |
| Texto | `#F8FAFC` |

- Tipografías: "Orbitron" para títulos y "Inter" para textos (Google Fonts).
- Animaciones suaves al hacer scroll, botones con efecto al pasar el mouse y menú fijo.
- Buen contraste, etiquetas en los campos y texto `alt` en las imágenes.

## 4. Secciones, en este orden

### 4.1 Menú
Logo de texto "PixelClub", enlaces a Beneficios, Cómo funciona y Opiniones, y botón "Unirme".

### 4.2 Hero (la más importante)
- **Título:** "Juega más sin consola: todo por $25.000 al mes"
- **Subtítulo:** "Suscríbete, entra desde tu celular, computador o televisor y juega en línea sin descargas."
- **Formulario:** solo **Nombre** y **Correo**, más una casilla obligatoria: "Autorizo el tratamiento de mis datos para esta prueba académica (Ley 1581 de 2012)".
- **Botón:** "Quiero mi 50 % de descuento"
- **Nota:** "Prueba piloto. No se realiza ningún cobro."
- **Imagen principal** a la derecha (en celular, debajo).

### 4.3 Beneficios
Tres tarjetas con ícono SVG, enfocadas en resultados:
1. ☁️ **Juega donde quieras:** entra desde cualquier pantalla, sin consola.
2. 💰 **Ahorra cada mes:** disfruta un catálogo con un solo pago fijo.
3. 🎯 **Descubre juegos para ti:** recibe recomendaciones según tus gustos.

Debajo, el incentivo: **"Regístrate hoy y obtén 50 % de descuento en tu primer mes al lanzamiento."**

### 4.4 Cómo funciona
Tres pasos: 1) Regístrate. 2) Elige tus géneros favoritos (acción, aventura, deportes, carreras, estrategia). 3) Recibe tus recomendaciones por correo.

Los géneros son botones seleccionables y se envían junto con el registro.

### 4.5 Galería
Tres o cuatro espacios para imágenes con el título "Así se vive PixelClub".

### 4.6 Plan
Una sola tarjeta: Plan PixelClub, $25.000 COP/mes, "cancela cuando quieras", lista de beneficios y botón que lleve al formulario.

### 4.7 Prueba social
- Título: "Lo que opinan quienes la probaron".
- Tres tarjetas vacías con el texto "Espacio para opinión real". **No inventes testimonios, nombres, calificaciones ni cifras de usuarios.**
- Botones "Compartir por WhatsApp" y "Copiar enlace" (usar `window.location.href`).

### 4.8 Feedback
Texto "Ayúdanos a mejorar" y botón "Responder encuesta", que abra `URL_FORMULARIO` en una pestaña nueva.

### 4.9 Pie de página
"PixelClub. Proyecto académico, ACA Plan de Negocio 2026."

## 5. Imágenes
No uses imágenes, logos ni nombres de juegos o marcas reales. Crea marcadores con degradado y el nombre del archivo visible, que se reemplacen solos si la imagen existe en la carpeta `img/`.

| Archivo | Sección | Tamaño |
|---|---|---|
| `img/hero.jpg` | Hero | 1200 × 900 |
| `img/galeria-1.jpg` | Jugando en el celular | 800 × 600 |
| `img/galeria-2.jpg` | Jugando en el computador | 800 × 600 |
| `img/galeria-3.jpg` | Jugando con amigos en el televisor | 800 × 600 |

## 6. JavaScript
Al inicio del script deja estas dos constantes:

```js
const URL_REGISTRO = "PEGAR_URL_DE_APPS_SCRIPT";
const URL_FORMULARIO = "PEGAR_URL_DE_GOOGLE_FORMS";
```

- Validar nombre, correo y casilla antes de enviar.
- Contar **una visita** por sesión.
- Contar el **clic en la encuesta**.
- Enviar los datos así:

```js
fetch(URL_REGISTRO, {
  method: "POST",
  mode: "no-cors",
  body: new URLSearchParams({ tipo, nombre, correo, generos })
});
```

`tipo` puede ser `visita`, `registro` o `clic_encuesta`. Para visitas y clics, envía los demás campos vacíos.

- Mostrar "¡Listo! Te contactaremos pronto" y limpiar el formulario.
- Si la URL no está configurada, avisar en pantalla que el registro aún no está activo.

## 7. Entrega adicional
Además del HTML, entrega:
1. Un **wireframe** en texto que muestre la estructura de la página.
2. Este código de Google Apps Script, para guardar los resultados en una hoja de cálculo:

```js
function doPost(e) {
  const hoja = SpreadsheetApp.getActiveSpreadsheet().getSheets()[0];
  const p = e.parameter;
  const limpio = v => String(v || "").replace(/^[=+\-@]/, "'$&");
  hoja.appendRow([new Date(), limpio(p.tipo), limpio(p.nombre),
                  limpio(p.correo), limpio(p.generos)]);
  return ContentService.createTextOutput("ok");
}
```

3. Los pasos para publicarlo: crear la hoja de cálculo, abrir Extensiones > Apps Script, pegar el código, implementar como aplicación web (ejecutar como "yo", acceso "cualquier persona"), copiar la URL en `URL_REGISTRO` y subir la carpeta a Netlify o GitHub Pages.

## 8. Lista de verificación
- [ ] Un solo archivo HTML con CSS y JavaScript.
- [ ] Título de máximo 10 palabras.
- [ ] Formulario con solo nombre y correo como datos.
- [ ] Tres beneficios con íconos e incentivo.
- [ ] Sin testimonios ni cifras inventadas.
- [ ] Se ve bien en celular y computador.
