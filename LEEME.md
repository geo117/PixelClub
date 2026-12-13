# PixelClub — landing page

Landing de una sola página para validar el interés en PixelClub (videojuegos en la nube por
$25.000 COP al mes), bajo el método Mago de Oz: **no se cobra ni se piden datos de pago**.

| Archivo | Qué es |
|---|---|
| `index.html` | La landing completa: HTML + CSS + JS en un solo archivo. |
| `img/` | Carpeta de imágenes. Si un archivo falta, la página muestra un marcador con su nombre. |
| `DESIGN.md` | Sistema visual (tokens, tipografía, componentes, movimiento). |
| `PRODUCT.md` | Contexto del negocio y objetivo de la página. |

Para publicar basta con subir **`index.html` + `img/`**. Los demás archivos son
documentación: `LEEME.md`, `PRODUCT.md`, `DESIGN.md` y la carpeta oculta `.impeccable/`
(herramientas de revisión y capturas) no hacen falta en el sitio publicado.

---

## 1. Wireframe

### Celular (primero)

```
┌─────────────────────────────────────┐
│ ▪ PixelClub        [≡]   [ Unirme ] │  menú fijo
├─────────────────────────────────────┤
│ JUEGA MÁS SIN CONSOLA:              │  h1 · Orbitron
│ TODO POR $25.000 AL MES             │  (cifra en cian)
│                                     │
│ Suscríbete, entra desde tu celular, │  subtítulo
│ computador o televisor…             │
│                                     │
│ ┌─────────────────────────────────┐ │
│ │ Nombre                          │ │
│ │ [ Escribe tu nombre           ] │ │
│ │ Correo                          │ │
│ │ [ tucorreo@ejemplo.com        ] │ │
│ │ [ ] Autorizo el tratamiento…    │ │  casilla obligatoria
│ │ ─────────────────────────────── │ │
│ │ Géneros elegidos: …             │ │  resumen en vivo
│ │ [ Quiero mi 50 % de descuento ] │ │  CTA amarillo
│ │ • Prueba piloto. No se cobra.   │ │
│ └─────────────────────────────────┘ │
│                                     │
│ ┌─────────────────────────────────┐ │
│ │        img/hero.jpg             │ │  marcador → imagen real
│ └─────────────────────────────────┘ │
├─────────────────────────────────────┤
│ TRES RAZONES PARA                  ─┤  cabecera de sección
│ NO COMPRAR CONSOLA                  │  (regla + píxeles sólo en desktop)
│ ┌─────────────────────────────────┐ │
│ │ ▣ Juega donde quieras           │ │  ícono + título en línea
│ │   Entra desde tu celular…       │ │
│ ├─────────────────────────────────┤ │
│ │ ▣ Ahorra cada mes               │ │
│ ├─────────────────────────────────┤ │
│ │ ▣ Descubre juegos para ti       │ │
│ └─────────────────────────────────┘ │
│ ┌─────────────────────────────────┐ │
│ │ Regístrate hoy y obtén 50 %…    │ │  incentivo
│ │ [ Registrarme ]                 │ │
│ └─────────────────────────────────┘ │
├─────────────────────────────────────┤
│ CÓMO FUNCIONA                       │
│  ① Regístrate                       │  secuencia real → números válidos
│  │                                  │
│  ② Elige tus géneros favoritos      │
│  │  ┌────────────────────────────┐  │
│  │  │ 0 de 5 géneros elegidos    │  │
│  │  │ Ir al registro             │  │
│  │  │ (Acción) (Aventura) …      │  │  chips con aria-pressed
│  │  └────────────────────────────┘  │
│  ③ Recibe tus recomendaciones       │
├─────────────────────────────────────┤
│ ASÍ SE VIVE PIXELCLUB               │
│ ┌─────────────────────────────────┐ │
│ │ img/galeria-1.jpg               │ │
│ │ Jugando en el celular           │ │
│ ├─────────────────────────────────┤ │
│ │ img/galeria-2.jpg               │ │
│ ├─────────────────────────────────┤ │
│ │ img/galeria-3.jpg               │ │
│ └─────────────────────────────────┘ │
├─────────────────────────────────────┤
│ EL PLAN                             │  banda violeta
│ Un solo plan, sin niveles…          │
│ ┌─────────────────────────────────┐ │
│ │ Plan PixelClub                  │ │
│ │ $25.000  COP / mes              │ │
│ │ ✓ Cancela cuando quieras        │ │
│ │ ✓ Acceso al catálogo completo   │ │
│ │ ✓ Juega en celular, PC y TV     │ │
│ │ ✓ Recomendaciones según géneros │ │
│ │ ✓ Sin consola ni descargas      │ │
│ │ [ Quiero mi 50 % de descuento ] │ │
│ └─────────────────────────────────┘ │
├─────────────────────────────────────┤
│ LO QUE OPINAN QUIENES LA PROBARON   │
│ Seis personas que la probaron…      │  6 opiniones
│ ┌─────────────────────────────────┐ │
│ │ "  (comilla)                    │ │
│ │ Texto de la opinión…            │ │
│ │ ─────────────────────────────── │ │
│ │ (VR) Valentina R.               │ │
│ │      Bogotá                     │ │
│ ├─────────────────────────────────┤ │
│ │ … ×6 (una por opinión)          │ │
│ └─────────────────────────────────┘ │
│ ¿Conoces a alguien…?                │
│ [ WhatsApp ] [ Copiar enlace ]      │
├─────────────────────────────────────┤
│ ┌─────────────────────────────────┐ │
│ │ AYÚDANOS A MEJORAR              │ │
│ │ Cuéntanos qué te faltó…         │ │
│ │ [ Responder encuesta ]          │ │
│ └─────────────────────────────────┘ │
├─────────────────────────────────────┤
│ ▪ PixelClub                         │
│ PixelClub. Proyecto académico,      │
│ ACA Plan de Negocio 2026.           │
└─────────────────────────────────────┘
```

### Escritorio (≥ 960 px)

```
┌───────────────────────────────────────────────────────────────────────┐
│ ▪ PixelClub              Beneficios  Cómo funciona  Opiniones [Unirme]│
├───────────────────────────────────────────────────────────────────────┤
│                                                       ┌─────────────┐ │
│ JUEGA MÁS SIN CONSOLA:                                │ img/hero.jpg│ │  5:6
│ TODO POR $25.000 AL MES                               │   1200×900  │ │  con
│                                                       │             │ │  marcas
│ Suscríbete, entra desde tu celular, computador o       │             │ │  de HUD
│ televisor y juega en línea sin descargas.             │             │ │
│ ┌───────────────────────────────┐                     │             │ │
│ │ Nombre                        │                     │             │ │
│ │ Correo                        │                     └─────────────┘ │
│ │ [ ] Autorizo el tratamiento…  │                                     │
│ │ [ Quiero mi 50 % de descuento]│                                     │
│ └───────────────────────────────┘                                     │
├───────────────────────────────────────────────────────────────────────┤
│ TRES RAZONES PARA NO COMPRAR CONSOLA ───────────────────────── ❖     │
│ ┌───────────────┬───────────────┬───────────────┐                     │
│ │ ▣ Título      │ ▣ Título      │ ▣ Título      │                     │
│ └───────────────┴───────────────┴───────────────┘                     │
│ ┌────────────────────────────── Regístrate hoy… ──── [Registrarme] ┐   │
├───────────────────────────────────────────────────────────────────────┤
│ CÓMO FUNCIONA ──────────────────────────────────────────────── ❖      │
│  ① ─┐                                                                 │
│  ②  ├─ selector de géneros (máx. 640 px)                              │
│  ③ ─┘                                                                 │
├───────────────────────────────────────────────────────────────────────┤
│ ASÍ SE VIVE PIXELCLUB ──────────────────────────────────────── ❖      │
│ ┌────────────────────────┐ ┌──────────────────────┐                   │
│ │                        │ │  img/galeria-2.jpg   │                   │
│ │    img/galeria-1.jpg   │ ├──────────────────────┤                   │
│ │                        │ │  img/galeria-3.jpg   │                   │
│ └────────────────────────┘ └──────────────────────┘                   │
├───────────────────────────────────────────────────────────────────────┤
│  EL PLAN                        ┌───────────────────────────────────┐ │
│  Un solo plan, sin niveles ni   │ Plan PixelClub                    │ │
│  permanencia. Todo el catálogo  │ $25.000  COP / mes                │ │
│  por el mismo pago mensual.     │ ✓ … ✓ … ✓ …                       │ │
│                                 │ [ Quiero mi 50 % de descuento ]   │ │
│                                 └───────────────────────────────────┘ │
├───────────────────────────────────────────────────────────────────────┤
│ LO QUE OPINAN QUIENES LA PROBARON ──────────────────────────── ❖      │
│ ┌────────┐ ┌────────┐ ┌────────┐   ¿Conoces a alguien…?             │
│ │ " texto│ │ " texto│ │ " texto│   [WhatsApp] [Copiar enlace]        │
│ │ (VR) … │ │ (AG) … │ │ (LM) … │                                     │
│ ├────────┼────────┼────────┤                                       │
│ │ (JP) … │ │ (SO) … │ │ (CT) … │   6 tarjetas: 3 × 2 en escritorio   │
│ └────────┘ └────────┘ └────────┘                                     │
├───────────────────────────────────────────────────────────────────────┤
│ ┌──────────────────────────────────────────────────────────────┐      │
│ │ AYÚDANOS A MEJORAR           [ Responder encuesta ]          │      │
│ └──────────────────────────────────────────────────────────────┘      │
├───────────────────────────────────────────────────────────────────────┤
│ ▪ PixelClub                    PixelClub. Proyecto académico, ACA…    │
└───────────────────────────────────────────────────────────────────────┘
```

---

## 2. Registro: solo un mensaje de confirmación

Es una prueba académica: **el formulario no envía datos a ningún servidor ni los guarda en
ninguna parte**. Al enviar un registro válido, la página:

1. Valida el nombre, el correo y la casilla de la Ley 1581.
2. Abre un **diálogo de confirmación propio** (estilo SweetAlert, sin librerías): fondo oscurecido,
   círculo con un check animado, el título "¡Registro exitoso!", el nombre, el correo y los
   géneros elegidos, y un botón "Listo".
3. Deja debajo del botón el texto "¡Listo! Te contactaremos pronto", como constancia después de
   cerrar el diálogo.
4. Limpia el formulario y los géneros marcados.

El diálogo se cierra con el botón, con la tecla `Esc` o tocando el fondo. Mientras está abierto
atrapa el foco (no se puede tabular hacia la página de atrás) y al cerrarse devuelve el foco al
botón del formulario.

Para cambiar el texto: el marcado está en `#modalExito` (antes del `<script>`) y los datos se
arman en la función `abrirExito(nombre, correo, generos)`.

---

## 3. Google Apps Script (opcional)

Solo si algún día quieres guardar las respuestas de verdad. Pégalo en **Extensiones → Apps
Script** de una hoja de cálculo. Mientras `URL_REGISTRO` siga en
`"PEGAR_URL_DE_APPS_SCRIPT"`, la página **omite el envío sin mostrar ningún error** y funciona
igual.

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

`limpio()` neutraliza fórmulas inyectadas en las celdas (empieza con `=`, `+`, `-` o `@`).

---

## 4. Pasos para publicarlo

1. **Publica la carpeta.** Para la entrega no hace falta nada más:
   - **Netlify:** arrastra la carpeta completa a <https://app.netlify.com/drop>. Listo.
   - **GitHub Pages:** sube `index.html` e `img/` a un repositorio → *Settings* → *Pages* →
     rama `main`, carpeta `/ (root)` → *Save*.
2. **Prueba el registro** en el sitio publicado: llena nombre, correo y la casilla, y confirma
   que sale el aviso de registro exitoso y que el formulario queda limpio.
3. **(Opcional) conectar la hoja de cálculo:**
   1. Crea la hoja en Google Sheets con encabezados: `Fecha`, `Tipo`, `Nombre`, `Correo`, `Géneros`.
   2. **Extensiones → Apps Script**, pega el código de la sección 3 y guarda.
   3. **Implementar → Nueva implementación → Aplicación web**. *Ejecutar como:* **Yo**.
      *Quién tiene acceso:* **Cualquier persona**. Autoriza y copia la URL que termina en `/exec`.
   4. En `index.html`, reemplaza `const URL_REGISTRO = "PEGAR_URL_DE_APPS_SCRIPT";` por esa URL.
   5. Envía un registro de prueba y revisa que la fila aparezca con `tipo = registro`.

### La encuesta

El botón "Responder encuesta" abre `URL_FORMULARIO` en una pestaña nueva y cuenta el clic como
`clic_encuesta` (ese conteo solo llega a la hoja si está conectada). Para activarlo:

1. Crea un Google Forms con las preguntas que quieras.
2. Copia el enlace para responder (*Enviar → Enlace*).
3. Reemplaza en `index.html`: `const URL_FORMULARIO = "PEGAR_URL_DE_GOOGLE_FORMS";`
4. Si no está configurada, el botón avisa en pantalla en lugar de abrir una pestaña rota.

---

## 5. Qué se guarda en la hoja (solo si la conectas)

| `tipo` | Cuándo | `nombre` / `correo` / `generos` |
|---|---|---|
| `visita` | Una vez por sesión (sessionStorage) | vacíos |
| `registro` | Al enviar el formulario válido | completos |
| `clic_encuesta` | Al pulsar "Responder encuesta" | vacíos |

La visita se mide por sesión y no por página vista: recargar no infla el dato.

---

## 6. Notas de implementación

- **Un solo archivo.** Sin frameworks, sin build, sin dependencias locales. Las tipografías
  vienen de Google Fonts con `display=swap`.
- **Imágenes.** `img/hero.jpg` (1200×900), `img/galeria-1.jpg`, `img/galeria-2.jpg` e
  `img/galeria-3.jpg` (800×600). Si no existen, se ve un marcador con degradado, el nombre del
  archivo y el tamaño; al aparecer el archivo, lo reemplaza solo. No hace falta tocar el HTML.
- **Opiniones.** La sección tiene seis opiniones con nombre y ciudad, marcadas en el HTML con
  un comentario: son texto de maqueta. Reemplázalas por las respuestas reales del piloto antes
  de publicar. No hay calificaciones con estrellas ni cifras de usuarios.
- **Validación y confirmación.** Nombre (mínimo 2 letras), correo con formato válido y casilla
  de Ley 1581 obligatoria. Los errores se muestran junto a cada campo, con `aria-invalid` y foco
  en el primer campo con problema. Si todo está bien: diálogo de registro exitoso, mensaje
  "¡Listo! Te contactaremos pronto" debajo del botón y formulario limpio. **No hay envío a
  ningún servidor.**
- **Accesibilidad.** Un `h1`, jerarquía de títulos correcta, etiquetas visibles en los campos
  (no placeholders como etiqueta), `alt` en todas las imágenes, foco visible, contraste AA en
  todo el texto, navegación completa con teclado, enlace "saltar al formulario" y
  `prefers-reduced-motion` respetado.
- **El formulario vive en el hero y los géneros en "Cómo funciona"**: se conectan por el
  resumen "Géneros elegidos" del formulario (se actualiza al marcar) y por el enlace
  "Ir al registro" del selector.
