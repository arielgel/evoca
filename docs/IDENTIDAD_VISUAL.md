# Identidad visual de Evoca

## Idea de marca

El símbolo elegido parte de tres puntos unidos por un camino. Representa una secuencia que se recorre con calma y acompañamiento. No sugiere evaluación, diagnóstico ni resultados clínicos.

## Archivos listos para integrar

| Archivo | Uso |
|---|---|
| `assets/logo-evoca.svg` | Logo principal horizontal sobre fondos claros |
| `assets/logo-evoca-blanco.svg` | Logo horizontal blanco sobre fondos oscuros |
| `assets/icon-evoca.svg` | Ícono cuadrado con fondo verde para instalación y accesos directos |
| `assets/icon-evoca-mascara.svg` | Símbolo sin fondo para usos que recortan la imagen |

Los archivos SVG son vectoriales, livianos y se adaptan a pantallas de distinta densidad sin perder nitidez. No dependen de fuentes descargadas ni servicios externos.

## Paleta

- Verde principal: `#3E745D`
- Verde claro: `#A6CFB0`
- Verde profundo del nombre: `#284A3B`
- Blanco verdoso: `#F4F7F5`

## Tamaños y uso

- Para el encabezado, usar el logo horizontal alrededor de 140–176 px de ancho; el área de dibujo conserva una proporción de 3,93:1.
- Para íconos de inicio, usar `icon-evoca.svg` en tamaños de 192 y 512 px. El archivo vectorial puede servir directamente como fuente.
- La variante con fondo deja margen interior y esquinas redondeadas. La versión transparente separa el dibujo del fondo, aunque los recortes deben probarse en el dispositivo de destino.
- Mantener el contraste del símbolo y evitar agregar detalles finos, sombras o texto dentro del ícono.

## Accesibilidad

Los SVG incluyen un título y una descripción para lectores de pantalla cuando se insertan como imagen. Si el logo es decorativo y el nombre Evoca ya aparece como texto adyacente, usar `alt=""` en la etiqueta `<img>` para evitar una lectura duplicada.

## Integración

La identidad visual ya está integrada en la app: el encabezado usa `logo-evoca.svg`, y el favicon e ícono instalable usan `icon-evoca.svg`. El recurso `icon-evoca-mascara.svg` se reserva para instalaciones que recortan el ícono. Al cambiar estos archivos, hay que actualizar la versión del caché en `sw.js` para que los dispositivos reciban la nueva marca.
