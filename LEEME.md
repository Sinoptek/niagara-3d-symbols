# SINOPTEK · Símbolos 3D de muestra gratuitos para Niagara

Tres símbolos de equipos en SVG, listos para gráficos Px: una bomba, una válvula de 2 vías y una caldera (en corte).
Un SVG por estado. Los estados de marcha van animados dentro del propio SVG: para cambiar de estado se cambia la imagen.

| Símbolo | Ficheros | Estados |
|---|---|---|
| Bomba | `pump-<estado>.svg` | `stopped`, `running`, `alarm` |
| Válvula de 2 vías | `valve-2way-<estado>.svg` | `closed`, `25`, `50`, `75`, `open`, `alarm` |
| Caldera (corte) | `boiler-<estado>.svg` | `stopped`, `running`, `alarm` |

## Instalación

1. Copiar la carpeta `px/SinoptekSample` al espacio de ficheros de la estación, de modo que quede en `^px/SinoptekSample/`.
2. Abrir `SinoptekSample.palette` en la barra de paletas de Workbench y arrastrar las piezas a la página Px.
3. Enlazar la propiedad `image` del `Picture` al punto para alternar entre los ficheros de estado.

Usar un widget `Picture` con escala `fitRatio`: es el que escala el SVG.

La animación es SVG/SMIL: se ve en vistas HTML5 y navegadores. Según la versión de Niagara, una Px abierta en Workbench puede mostrar el SVG quieto; las imágenes de estado funcionan igual.

## Quiénes somos

Hecho por SINOPTEK. Las bibliotecas completas (calderas, enfriadoras, UTA modular, bombas, intercambiadores, sondas,
tuberías animadas, iluminación, procesos industriales, ISA-101, red/CPD y señalización). Lanzamiento: enero 2027.
https://sinoptek.com · comercial@sinoptek.com

## Licencia

MIT (ver `LICENSE.txt`): uso, modificación y difusión libres, también en proyectos comerciales.

SINOPTEK es independiente de Tridium. Niagara es una marca de su propietario.
