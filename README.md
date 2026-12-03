# Proyecto CSS - Tienda Gamer

## Información del aprendiz

- **Aprendiz:** Jesús Arturo Rincón Villamizar
- **Programa:** Análisis y Desarrollo de Software (ADSO)
- **Institución:** SENA
- **Proyecto:** Tienda Gamer

## Descripción del proyecto

Este proyecto consiste en desarrollar una página web para una tienda de tecnología y productos gamer, utilizando HTML5 y CSS3.

Durante las actividades se trabajaron los selectores CSS, la aplicación de colores, la herencia, la cascada, la especificidad, el modelo de caja y los fondos de los diferentes elementos.

---

# Actividad 1: Selectores, herencia y cascada en CSS

## Objetivo

Aprender a aplicar estilos a los elementos HTML utilizando selectores CSS y comprender cómo funcionan la herencia, la cascada y la especificidad.

## Trabajo realizado

Se aplicaron diferentes colores a los elementos de la página:

- Menú principal: azul.
- Menú secundario: verde.
- Pie de página: morado.
- Botones: rojo y naranja.
- Botón destacado: rosa.

## Selectores utilizados

Se trabajaron los siguientes selectores:

- **Selector de elemento:** permite aplicar estilos a elementos como `body`, `header` y `footer`.
- **Selector descendiente:** permite seleccionar elementos que se encuentran dentro de otros elementos.
- **Selector de clase:** permite aplicar estilos mediante clases como `.btn` y `.comprar`.
- **Selector combinado:** permite seleccionar elementos que tienen varias clases.

## Herencia

Se utilizó la herencia para comprender cómo algunas propiedades, como el color y la fuente, pueden transmitirse desde un elemento padre hacia sus elementos hijos.

## Cascada y especificidad

Se realizaron pruebas con diferentes reglas CSS para observar cómo se determina qué estilo tiene prioridad.

Se utilizaron las clases:

```css
.btn {
    color: #dc3545;
}

.comprar {
    color: #fd7e14;
}

.btn.comprar.destacado {
    color: #d63384;
}
```

Se comprobó que la especificidad de un selector puede hacer que una regla tenga prioridad sobre otra.

---

# Actividad 2: Modelo de caja y fondos

## Objetivo

Comprender cómo se organizan los elementos HTML mediante el modelo de caja y cómo aplicar colores e imágenes de fondo utilizando CSS.

## Trabajo realizado

Se realizaron los siguientes cambios:

1. Se agregó el modelo de caja universal.
2. Se asignaron diferentes colores de fondo a las secciones.
3. Se agregó una imagen de fondo al encabezado.
4. Se aplicaron propiedades de margen y relleno a los productos.
5. Se organizaron los cuatro productos horizontalmente, cada uno dentro de su propio cuadro.

## Modelo de caja

Se utilizó la siguiente regla:

```css
* {
    box-sizing: border-box;
}
```

Esta propiedad permite controlar mejor las dimensiones de los elementos, incluyendo el contenido, el relleno y los bordes.

## Fondos

Se utilizaron las siguientes propiedades:

- `background-color`: establece el color de fondo.
- `background-image`: permite colocar una imagen de fondo.
- `background-size`: controla el tamaño de la imagen.
- `background-position`: establece la posición de la imagen.
- `background-repeat`: controla si la imagen se repite.

## Margin y Padding

- **Margin:** es el espacio externo que separa un elemento de otros elementos.
- **Padding:** es el espacio interno entre el contenido y el borde del elemento.

## Organización de los productos

Se agregaron cuatro productos a la tienda:

| Producto | Precio |
|---|---:|
| Portátil Pro 14 | $3.200.000 |
| Teclado Mecánico | $280.000 |
| Audífonos Studio | $450.000 |
| Disco SSD 1 TB | $320.000 |

Cada producto tiene su propio cuadro con nombre, descripción, precio y botón de compra.

Para organizarlos horizontalmente se utilizó:

```css
.producto {
    display: inline-block;
    vertical-align: top;
    width: 23%;
    padding: 20px;
    margin: 0 1% 15px 0;
    border: 1px solid #cccccc;
}
```

No se utilizaron Flexbox ni CSS Grid para esta distribución.

## Hallazgos: El modelo de caja

### ¿Qué sucede cuando se utiliza un margin muy grande?

Los elementos quedan más separados y pueden ocupar más espacio dentro de la página, modificando su distribución.

### ¿Por qué es importante utilizar box-sizing: border-box?

Porque facilita el control del tamaño de los elementos y evita que el padding y los bordes aumenten las dimensiones establecidas.

---

# Actividad 3: Identidad visual (Custom Properties y Tipografías)

## Objetivo

Centralizar colores, tipografía y espaciados en variables CSS dentro de `:root`, para que toda la interfaz responda a un único estándar visual.

## Trabajo realizado

1. Se creó la rama `feature/identidad-visual`.
2. Se declaró `:root` al inicio de `style.css` con variables de color, tipografía y espaciado.
3. Se vinculó la fuente **Poppins** desde Google Fonts en el `<head>` y se asignó a `--fuente-principal`.
4. Se reemplazaron todos los colores y medidas de `margin` y `padding` por `var()`.

## Hallazgos: Centralización de Identidad Visual y Espaciado

### 1. Variables declaradas

| Tipo | Variable | Valor |
|---|---|---|
| Color | `--color-primario` | #0b5ed7 |
| Color | `--color-secundario` | #198754 |
| Color | `--color-acento` | #6f42c1 |
| Color | `--color-boton` | #dc3545 |
| Color | `--color-boton-comprar` | #fd7e14 |
| Color | `--color-fondo` | #f2f2f2 |
| Color | `--color-oscuro` | #343a40 |
| Color | `--color-superficie` | #ffffff |
| Color | `--color-tarjeta` | #e9ecef |
| Color | `--color-aside` | #d1e7dd |
| Color | `--color-borde` | #cccccc |
| Color | `--color-texto` | #333333 |
| Color | `--color-texto-fuerte` | #212529 |
| Color | `--color-texto-claro` | #ffffff |
| Tipografía | `--fuente-principal` | "Poppins", sans-serif |
| Espaciado | `--espaciado-pequeno` | 10px |
| Espaciado | `--espaciado-medio` | 15px |
| Espaciado | `--espaciado-grande` | 20px |
| Espaciado | `--espaciado-xl` | 30px |

### 2. Ventaja de reutilizar medidas de margen y relleno

Antes, valores como 15px y 20px estaban escritos en muchos selectores. Ahora cada espacio sale de una escala de cuatro medidas, así que las tarjetas, el contenido y el menú tienen la misma proporción de aire. Si el cliente pide más separación, se cambia una sola línea en `:root` y no se corre el riesgo de dejar espacios desiguales.

### 3. Cómo `:root` previene colisiones visuales

Con un único punto de verdad, dos reglas no pueden terminar con tonos casi iguales ni con medidas distintas por error (por ejemplo 14px frente a 15px). A medida que la hoja crece, cada regla nueva consulta los mismos tokens, y la paleta y los espacios se mantienen coherentes.

---

# Actividad 4: Pseudoclases y pseudoelementos

## Objetivo

Dar vida a la interfaz respondiendo a las acciones del usuario (pseudoclases) e inyectando detalles decorativos desde CSS (pseudoelementos), sin ensuciar el HTML.

## Trabajo realizado

1. Se creó la rama `feature/interactividad-css`.
2. En el menú lateral (`aside`): `:hover` cambia fondo y texto, `::before` inyecta un indicador `• ` y `:focus` muestra un contorno con `--color-secundario`.
3. En los botones de compra: `:hover` cambia el fondo, `:active` simula el hundimiento y `:focus-visible` muestra un contorno para el teclado.
4. En los productos: `h2::after` dibuja una línea decorativa y `.producto::after` inyecta las insignias "¡Oferta!" (primer producto) y "Nuevo" (último).
5. Los colores nuevos se agregaron al `:root` (`--color-boton-comprar-hover`, `--color-oferta`, `--color-nuevo`, `--transicion`).

## Hallazgos: Pseudoclases y Pseudoelementos

### 1. Diferencia entre pseudoclase y pseudoelemento

Una pseudoclase (`:hover`, `:active`, `:focus`) selecciona un elemento que ya existe cuando está en cierto estado, es decir, reacciona a un evento del usuario. Un pseudoelemento (`::before`, `::after`) crea una parte virtual nueva, que no está en el HTML, y le inyecta contenido o decoración.

### 2. Importancia de `:focus` para la accesibilidad

Quien navega con la tecla Tab (por teclado o lector de pantalla) no usa el cursor, por lo que `:hover` no le sirve. `:focus` le muestra un contorno visible que indica en qué enlace está. Sin eso, no sabría dónde se encuentra y la página sería casi inutilizable.

### 3. Por qué decorar con `::before` / `::after`

Los adornos como insignias o iconos no son contenido, son presentación. Hacerlos con CSS mantiene el HTML limpio y semántico, evita etiquetas vacías, y permite cambiarlos en un solo lugar sin tocar el documento.

---

# Actividad 5: Arquitectura modular y metodología BEM

## Objetivo

Reorganizar el proyecto sin cambiar su aspecto: dividir el CSS en módulos independientes y nombrar las clases con la metodología BEM (Bloque, Elemento, Modificador).

## Trabajo realizado

1. Se creó la rama `feature/arquitectura-bem`.
2. **Modularización:** se creó la carpeta `components/` con un archivo por componente y se conectaron con `@import` en `style.css`.
3. **Marcado BEM:** se reescribieron las clases de `index.html`, eliminando las genéricas (`.producto`, `.precio`, `.contenedor`, `.comprar`).
4. **Modificadores:** `card--oferta`, `card--nuevo`, `btn--comprar`, y dos listos para usar: `card--destacada` y `btn--secundario`.
5. **Selectores planos:** se eliminaron los selectores anidados (`.producto h2`, `aside ul li a`, `header nav ul li a`) y cada regla depende de una sola clase.
6. Los módulos siguen usando las variables del `:root` con `var(--...)`.

## Estructura del proyecto

```
index.html
style.css                  (@import + :root + base)
README.md
components/
    encabezado.css         (bloques header y menu-principal)
    catalogo.css           (bloque catalog)
    tarjeta.css            (bloque card)
    botones.css            (bloque btn)
    menu-lateral.css       (bloque menu-lateral)
    pie.css                (bloque footer)
```

## Cambio de nombres de las clases

| Antes | Ahora (BEM) |
|---|---|
| `.producto` | `.card` |
| `.producto h2` | `.card__title` |
| `p` de descripción | `.card__description` |
| `.precio` | `.card__price` |
| `.btn.comprar` | `.btn.btn--comprar` |
| `.contenedor` | `.catalog__list` |
| `aside ul li a` | `.menu-lateral__link` |
| `header nav ul li a` | `.menu-principal__link` |
| `:first-child` (¡Oferta!) | `.card--oferta` |
| `:last-child` (Nuevo) | `.card--nuevo` |

## Hallazgos: Arquitectura BEM y Modularidad

### 1. Qué significa BEM y cómo se escribe

BEM significa **Bloque, Elemento, Modificador**. Un bloque es un componente independiente (`card`). Un elemento es una parte de ese bloque, unido con doble guion bajo (`card__title`). Un modificador es una variación, unido con doble guion medio (`card--oferta`). Visualmente: `bloque__elemento--modificador`.

### 2. Por qué dividir el CSS facilita el trabajo colaborativo

Cada persona puede trabajar en un archivo distinto (por ejemplo, una en `tarjeta.css` y otra en `botones.css`) sin pisar el trabajo de las demás, y los conflictos de Git son menos probables. Además, es más fácil encontrar dónde cambiar algo.

### 3. Cómo BEM evita la guerra de especificidad

Con selectores como `.producto h2` o `aside ul li a`, un selector más fuerte puede pisar a otro y obliga a usar reglas aún más pesadas. Con BEM, cada regla usa una sola clase (peso 10), así que todas tienen el mismo peso y gana la que se escribe después. Las reglas dejan de pisarse por accidente.

---

# Actividad 6: Arquitectura total con Flexbox

## Objetivo

Aplicar Flexbox en toda la vista (ejes principal y cruzado) combinándolo con las variables del `:root` y la nomenclatura BEM, para lograr un catálogo elástico, simétrico y bien distribuido.

## Trabajo realizado

1. Se creó la rama `feature/arquitectura-flexbox`.
2. **Layout global:** `.app-layout` envuelve toda la página (`display: flex; flex-direction: column; min-height: 100vh`) y `.main-wrapper` (`display: flex; flex: 1`) coloca el menú lateral y el contenido lado a lado.
3. **Cabecera:** `.header` con `justify-content: space-between` y `align-items: center`; la lista del menú (`.menu-principal__list`) usa `display: flex` y `gap: var(--espaciado-medio)`.
4. **Menú lateral:** `.menu-lateral` en columna con `gap: var(--espaciado-grande)`.
5. **Pie de página:** `.footer` con `justify-content: space-around` y `align-items: center`, repartiendo derechos, enlaces legales y redes.
6. **Tarjeta:** `.card` en columna; `.card__description` con `flex-grow: 1` empuja el botón al fondo; `.card__price-wrapper` es un micro-flexbox (`space-between` y `align-items: baseline`) con el precio de oferta y el precio original tachado.

## Archivos modificados

| Archivo | Cambio |
|---|---|
| `index.html` | contenedores `.app-layout` y `.main-wrapper`, menú lateral antes del contenido, nuevos grupos del `aside`, enlaces del pie y precios con wrapper |
| `style.css` | `.app-layout` y `.main-wrapper` |
| `css/layout/encabezado.css` | flex en `.header` y `.menu-principal__list` |
| `css/layout/catalogo.css` | `.catalog` flexible y `.catalog__list` con flex y `gap` |
| `css/layout/tarjeta.css` | tarjeta en columna, resorte y micro-flexbox de precios |
| `css/layout/menu-lateral.css` | columna con `gap` |
| `css/layout/pie.css` | distribución con `space-around` |

## Hallazgos: Arquitectura Total con Flexbox

### 1. Por qué `min-height: 100vh` y `flex-direction: column` en el contenedor global

`min-height: 100vh` hace que la página mida al menos el alto de la pantalla, aunque tenga poco contenido. Con `flex-direction: column`, el contenedor apila encabezado, zona central y pie, y como la zona central tiene `flex: 1` absorbe el espacio sobrante. Así el pie siempre queda abajo y no queda flotando a mitad de la pantalla.

### 2. Cómo `gap` reemplazó los márgenes laterales en los menús

Antes había que poner un margen a cada elemento y quitarlo al último para que el espacio no sobrara. Con `gap` el espacio se define una sola vez en el contenedor, se aplica solo entre elementos y sale de una variable (`var(--espaciado-medio)`), así que cambiar el valor actualiza todos los menús.

### 3. Cómo BEM, Custom Properties y Flexbox crean una tarjeta resistente

BEM da nombres claros y planos a cada parte de la tarjeta, las variables mantienen los colores y espacios iguales en todas, y Flexbox reparte el espacio: la descripción crece y empuja el botón al fondo. Por eso, aunque un texto sea más largo o corto, todas las tarjetas de una fila miden lo mismo y los botones quedan alineados.

---

# Actividad 7: Macro-arquitectura bidimensional con Grid CSS

## Objetivo

Reescribir el esqueleto de toda la página (encabezado, menú lateral, contenido y pie) con Grid CSS y automatizar la vitrina de productos con columnas que se adaptan solas, dejando Flexbox únicamente dentro de los componentes pequeños.

## Trabajo realizado

- Se creó la rama `feature/arquitectura-grid` a partir de `feature/arquitectura-flexbox`.
- `.app-layout` pasó de `display: flex` a `display: grid`.
- Se dibujó el esqueleto con `grid-template-areas`: `"header header"`, `"sidebar contenido"` y `"footer footer"`.
- Se definieron `grid-template-rows: auto 1fr auto` y `grid-template-columns: 250px 1fr`.
- Cada módulo se vinculó a su zona con `grid-area` (`header`, `sidebar`, `contenido`, `footer`).
- `.main-wrapper` quedó con `display: contents` para que el menú lateral y el contenido fueran hijos directos de la cuadrícula.
- `.catalog__list` usa `repeat(auto-fit, minmax(min(280px, 100%), 1fr))`.
- `gap: var(--espaciado-grande)` en `.app-layout` y en `.catalog__list`, tomado del `:root`.
- Se eliminó el código de Flexbox que ya no servía (`flex` en `.main-wrapper`, `.catalog`, `.menu-lateral` y `.card`).
- Flexbox se conserva en `.header`, `.footer`, `.menu-lateral`, `.card` y `.card__price-wrapper`.
- La tarjeta `card--destacada` (producto estrella) ocupa dos columnas con `grid-column: span 2` en pantallas anchas.
- En pantallas de hasta 700px el layout pasa a una sola columna.

## Archivos modificados

| Archivo | Cambio |
|---|---|
| `index.html` | tarjeta del portátil con el modificador `card--destacada` |
| `style.css` | `.app-layout` en Grid con áreas, `.main-wrapper` con `display: contents` y layout de una columna en pantallas angostas |
| `css/layout/encabezado.css` | `grid-area: header` |
| `css/layout/menu-lateral.css` | `grid-area: sidebar` y se quitó `flex` del contenedor |
| `css/layout/catalogo.css` | `grid-area: contenido` y vitrina con `auto-fit` y `minmax()` |
| `css/layout/tarjeta.css` | se quitó `flex: 1 1 200px` y `align-self`, y se agregó `grid-column: span 2` a la tarjeta destacada |
| `css/layout/pie.css` | `grid-area: footer` |

## Hallazgos: Grid CSS Avanzado

<!-- IMPORTANTE: reescribe estos tres puntos con tus propias palabras antes de entregar. -->

### 1. Por qué `grid-template-areas` hace el código más legible

Porque el CSS se lee casi como un dibujo de la pantalla: con solo mirar las filas de nombres se ve dónde queda el encabezado, el menú, el contenido y el pie, sin calcular números de líneas ni columnas. Si se quiere mover una zona, se cambia el nombre en el dibujo.

### 2. Qué pasa con `auto-fit` y `minmax()` en una galería

`minmax(280px, 1fr)` dice que cada columna mide mínimo 280px y como máximo una parte igual del espacio. `auto-fit` calcula cuántas columnas de 280px caben en el ancho disponible y crea esa cantidad. Luego reparte el espacio que sobra entre ellas con `1fr`. Al achicar la ventana, caben menos columnas y las tarjetas bajan solas, sin Media Queries.

### 3. Regla de oro para elegir entre Grid y Flexbox

Grid sirve para la estructura general, cuando hay que pensar en filas y columnas a la vez (el esqueleto de la página y la vitrina). Flexbox sirve para alinear elementos en una sola dirección dentro de un componente (el menú del header, el botón al fondo de la tarjeta). Se combinan: Grid para la estructura y Flexbox para el contenido.

# Actividad 8: Diseño responsivo y Mobile First

## Objetivo

Hacer que el catálogo se adapte a cualquier pantalla escribiendo primero el CSS para el celular (una sola columna) y agregando el diseño de varias columnas con Media Queries `min-width`.

## Trabajo realizado

- Se creó la rama `feature/diseno-responsivo` a partir de `feature/arquitectura-grid`.
- Se verificó la etiqueta `<meta name="viewport" content="width=device-width, initial-scale=1.0">` dentro del `<head>`.
- El CSS base quedó para celular: `grid-template-areas` con `"header"`, `"sidebar"`, `"contenido"` y `"footer"` en una sola columna.
- El menú principal y el menú lateral usan `flex-direction: column` en la base. Los enlaces del menú principal tienen más relleno vertical para tocarlos con el pulgar.
- El pie de página también se apila en columna en la base.
- Se eliminó la media query anterior `max-width: 700px` (Desktop First) y se reemplazó por `@media (min-width: 768px)` al final de `style.css`.
- Dentro de ese bloque se redibujan las áreas `"header header"`, `"sidebar contenido"` y `"footer footer"`, con columnas `250px minmax(0, 1fr)`, y el header, el menú principal y el pie vuelven a quedar en fila.
- Se auditó de 320px a 1920px sin barra de desplazamiento horizontal.

## Archivos modificados

| Archivo | Cambio |
|---|---|
| `style.css` | base móvil de una columna y `@media (min-width: 768px)` con el diseño de escritorio |
| `css/layout/encabezado.css` | header y menú principal en columna en la base |
| `css/layout/menu-lateral.css` | margen lateral para la base móvil |
| `css/layout/catalogo.css` | margen lateral para la base móvil |
| `css/layout/pie.css` | pie en columna en la base |

## Hallazgos: Mobile First y Media Queries

<!-- IMPORTANTE: reescribe estos tres puntos con tus propias palabras antes de entregar. -->

### 1. Por qué la etiqueta viewport es la llave maestra del diseño responsivo

Sin esta etiqueta, el celular supone que la página es de escritorio y la dibuja como si la pantalla midiera unos 980px, así que la encoge toda. Por eso los Media Queries nunca detectan el ancho real del aparato. Con `width=device-width` el navegador usa el ancho verdadero del dispositivo y las reglas responsivas se activan cuando deben.

### 2. Diferencia entre `min-width` y `max-width` y su impacto en el rendimiento

Con `min-width` (Mobile First), primero se escriben los estilos básicos para celulares y después se agregan los cambios necesarios para tabletas y computadores. Esto ayuda a mantener una base sencilla y evita muchas sobrescrituras cuando se diseña para pantallas pequeñas.

Con `max-width` (Desktop First), normalmente se comienza con el diseño de computador y luego se modifican o se anulan propiedades para adaptarlo a celulares. Si se acumulan muchas reglas, la hoja de estilos puede volverse más difícil de mantener y de revisar.

Es importante aclarar que usar `min-width` no significa automáticamente que el celular descargue menos CSS ni que gaste menos CPU o batería: normalmente el navegador descarga la hoja de estilos completa y evalúa las condiciones de las Media Queries. El rendimiento de red depende principalmente del tamaño de los archivos y recursos descargados, mientras que el trabajo del navegador depende de la complejidad de los estilos que debe aplicar. La ventaja de Mobile First es organizar una base móvil sencilla y reducir sobrescrituras innecesarias.

### 3. Cómo las Grid Areas reorganizan zonas sin mover el HTML

El HTML siempre queda en el mismo orden: header, aside, main y footer. Lo que cambia es el dibujo de `grid-template-areas`: en el celular cada nombre va en su propia fila y en pantallas grandes `sidebar` y `contenido` se ponen lado a lado. Como cada etiqueta está ligada a un nombre con `grid-area`, el CSS la ubica donde diga el dibujo sin mover ninguna etiqueta del documento.

# Tecnologías utilizadas

- HTML5
- CSS3
- Git
- GitHub

# Conclusión

Durante estas ocho actividades se aprendieron conceptos fundamentales de CSS para mejorar la presentación de una página web.

En la primera actividad se trabajaron los selectores, la herencia, la cascada y la especificidad. En la segunda se aplicaron los conocimientos del modelo de caja, los fondos, los márgenes y los rellenos.

En la tercera se centralizaron los colores, la tipografía y los espaciados en variables CSS. En la cuarta se agregó interactividad con pseudoclases y decoración con pseudoelementos. En la quinta se modularizó el CSS y se aplicó la metodología BEM. En la sexta se aplicó Flexbox a todo el diseño. En la séptima se reconstruyó la estructura general con Grid CSS (áreas y auto-fit), dejando Flexbox para los componentes pequeños. En la octava se aplicó Mobile First: base para celular en una sola columna y expansión a escritorio con Media Queries `min-width`. Finalmente, se organizaron cuatro productos en una misma fila horizontal, cada uno con su propio cuadro y su información correspondiente.