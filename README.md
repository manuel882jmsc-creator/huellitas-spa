# Huellitas Spa – Vitrina online

Sitio web de una veterinaria, spa y tienda de mascotas en Cartavio (La Libertad).
**Negocio y datos ficticios: proyecto académico.**

Sitio publicado: https://huellitas-spa.vercel.app

Está hecho con [Astro](https://astro.build) como sitio estático y se publica en Vercel.

## Cómo editar los contenidos (sin programar)

Todos los textos, precios, horarios y promociones están en un solo archivo:

**`src/data/sitio.json`**

1. En GitHub, abre `src/data/sitio.json` y presiona el lápiz (**Edit this file**).
2. Cambia los textos que necesites. Respeta las comillas `" "` y las comas.
3. Presiona **Commit changes**.
4. Vercel vuelve a publicar el sitio solo, en uno o dos minutos.

| Bloque | Qué controla |
|---|---|
| `negocio` | Nombre, WhatsApp (con 51 adelante), dirección, horario, redes y aviso del pie |
| `portada` | Título y subtítulo principales |
| `cinta` | Palabras de la cinta animada |
| `servicios` | Tarjetas de servicios con sus precios (`tema`: turquesa, naranja, amarillo, rosa) |
| `ventajas` | Bloque "¿Por qué Huellitas?" |
| `galeria` | Fotos: sube la imagen a `public/img/` y pon `"imagen": "/img/nombre.jpg"` |
| `promocion` | Promoción del mes; `"activa": false` la oculta |
| `cierre` | Texto final antes del pie |

Íconos disponibles: `cruz`, `tijera`, `bolsa`, `corazon`, `escudo`, `ubicacion`, `reloj`, `telefono`.

## Trabajar en tu computadora

Requiere Node.js 22 o superior.

```bash
npm install
npm run dev      # vista previa en http://localhost:4321
npm run build    # genera la carpeta dist/
```

## Animaciones

Están en `src/styles/global.css` (sección "Motion graphics"). Si el visitante tiene activado "reducir movimiento" en su equipo, se desactivan solas.
