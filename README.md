[LEEME.md](https://github.com/user-attachments/files/35496377/LEEME.md)
# Sal y Brasa · Menú digital

Menú digital para restaurante hecho con **HTML, CSS y JavaScript puro** (sin librerías ni servidor). Todo se guarda con **localStorage**.

## 1. Cómo usarlo

1. Descomprime el ZIP.
2. Abre `index.html` con doble clic (Chrome, Edge, Firefox o Safari).
3. Para publicarlo, sube `index.html` a cualquier hosting estático (Netlify, GitHub Pages, Vercel, etc.).
4. Para generar un código QR para las mesas, usa la dirección web donde lo publiques.

Archivos incluidos:

- `index.html`: la página completa (estructura, estilos y lógica en un solo archivo).
- `LEEME.md`: este documento.

## 2. Qué hace la página

### Vista del cliente
- **Encabezado** con el nombre del restaurante y un buscador de platos.
- **Pestañas de categorías** (Todo, Entradas, Fuertes, Postres, Bebidas). Se crean solas según las categorías del menú.
- **Lista de platos** con emoji, nombre, descripción y precio en pesos colombianos.
- **Botón "Agregar"** en cada plato. Si el plato ya está en el pedido, aparece un contador.
- **Barra inferior** con la cantidad de platos y el total. Aparece solo cuando hay algo en el pedido.
- **Ventana "Tu pedido"**: sumar o quitar unidades, vaciar, indicar número de mesa (obligatorio), nombre y notas para la cocina, y confirmar.
- **Platos agotados**: se ven atenuados con la etiqueta "Agotado" y sin botón de agregar. En modo cliente los platos agotados quedan ocultos.

### Vista del dueño (botón "Administrar")
Pide un PIN (por defecto `1234`). Tiene dos secciones:

**Platos**
- Formulario para agregar un plato: nombre, precio, categoría, emoji y descripción.
- Lista de platos actuales con tres acciones: marcar agotado/disponible, editar y borrar.
- Botón para restaurar el menú original.

**Pedidos**
- Lista de pedidos recibidos con mesa, nombre, hora, platos, nota y total.
- Los nuevos llevan la etiqueta "Nuevo". Se pueden marcar como "Listo" (o reabrir) y borrar.

## 3. Qué se guarda en localStorage

| Clave | Contenido |
|---|---|
| `sb_menu_v1` | Lista de platos (nombre, categoría, precio, descripción, emoji, disponible) |
| `sb_cart_v1` | Pedido en curso del cliente (id del plato → cantidad) |
| `sb_orders_v1` | Pedidos confirmados |

Al abrir la página se leen estas claves. Si no existen, se carga el menú de ejemplo. Cada cambio se guarda al instante. Si el navegador bloquea el almacenamiento, aparece un aviso y la página sigue funcionando sin guardar.

**Limitación importante:** localStorage vive solo en el navegador de cada dispositivo. Un pedido hecho en el celular de un cliente **no llega** al panel del dueño en otro dispositivo. Para eso se necesita un servidor o base de datos (Firebase, Supabase, etc.). Si borras los datos del navegador, se pierde el menú editado y los pedidos.

## 4. Estructura del código (`index.html`)

### HTML
- `header`: título, botón "Administrar" y buscador.
- `nav#tabs`: pestañas de categorías.
- `main#list`: lista de platos.
- `#bar`: barra inferior con total.
- `dialog#cartDlg`: ventana del pedido.
- `dialog#adminDlg`: ventana de administración.
- `#toast`: mensajes breves ("Pedido enviado", "PIN incorrecto", etc.).

### CSS
- Colores y fuentes definidos como **variables** en `:root` (`--sea`, `--mango`, `--ink`, etc.).
- **Modo oscuro automático** según la configuración del dispositivo.
- Diseño adaptable a celular y escritorio, con respeto a las zonas seguras de iPhone.
- Foco visible para navegar con teclado y animaciones reducidas si el usuario lo pide.

### JavaScript (funciones principales)
- `load(clave, valorPorDefecto)` y `save(clave, valor)`: leer y guardar en localStorage con manejo de errores.
- `renderTabs()`, `renderList()`, `renderBar()`, `renderCart()`: dibujan cada parte de la pantalla.
- `refresh()`: guarda el carrito y vuelve a dibujar.
- `renderAdmin()`: dibuja el panel de administración (PIN, platos o pedidos).
- `esc()`: escapa texto para que nada escrito en el formulario rompa la página.
- `cop`: formateador de moneda (pesos colombianos, sin decimales).

## 5. Cómo personalizarlo

| Quiero cambiar… | Dónde |
|---|---|
| Nombre del restaurante | `<h1>`, `<title>` y el texto de `.sub` en `index.html` |
| Menú inicial | Constante `DEFAULT` en el script |
| PIN del administrador | Constante `PIN` en el script |
| Moneda | `cop`: cambia `"es-CO"` y `"COP"` (ej. `"es-MX"` y `"MXN"`) |
| Colores | Variables al inicio del `<style>` (`--sea`, `--mango`, ...) |
| Tipografías | Enlace de Google Fonts y variables `--display` y `--body` |

**Aviso:** si cambias `DEFAULT` pero ya abriste la página antes, tu navegador conserva el menú viejo. Usa "Restaurar menú original" en el panel o borra los datos del sitio.

## 6. Seguridad

El PIN está escrito en el código y cualquiera con conocimientos puede verlo. Sirve para evitar toques accidentales de los clientes, **no** como protección real. Si el menú se usa en producción, el panel de administración debería ir en una página separada con login real en un servidor.

## 7. Ideas para mejorar

- Fotos reales de los platos.
- Enviar el pedido por WhatsApp al número del restaurante.
- Pantalla de cocina separada con actualización automática (requiere servidor).
- Botón para exportar el menú y los pedidos a un archivo.
- Opciones por plato (término de la carne, tamaño, adicionales).
- Menú en varios idiomas para turistas.
