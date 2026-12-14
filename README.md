# Duelo al atardecer · con la cámara

Un duelo del viejo oeste en primera persona que se juega con la mano delante de la cámara.

## Cómo se juega

1. Abre la página y pulsa **Cámara**. Da permiso para usarla. La primera vez sale un **tutorial** paso a paso (también está en **Menú → Tutorial con la mano**).
2. Mano **relajada** (abierta o en puño) = el revólver está en la funda. Espera así.
3. Al sonar la campana y ver **¡FUEGO!**, **haz la pistola con la mano**: índice y corazón estirados hacia la pantalla, anular y meñique doblados. En ese momento desenfundas y disparas hacia donde apuntan tus dedos.
4. Para otro tiro, relaja la mano y vuelve a hacer la pistola.
5. Muestra la **mano abierta** para seguir al siguiente duelo.

Si haces la pistola antes de la campana, es trampa y pierdes una vida. También se puede jugar sin cámara, tocando la pantalla o con el ratón.

**Duelo a dos:** dos personas delante de la misma cámara, cada una en su lado. Gana quien hace la pistola primero después de la campana.

## Publicarlo con GitHub Pages

La cámara solo funciona en páginas servidas por HTTPS, y GitHub Pages lo hace:

1. Sube este repositorio a GitHub.
2. En el repositorio, ve a **Settings → Pages**.
3. En **Build and deployment**, elige **Deploy from a branch**, rama `main` y carpeta `/ (root)`. Guarda.
4. En un minuto o dos la página estará en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

## Técnica

- Un solo archivo, `index.html`, sin compilación.
- El lector de manos es [MediaPipe Hand Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker), que se carga desde jsDelivr y Google. La imagen de la cámara se procesa en tu navegador y no se envía a ningún sitio.
- El dinero, las armas compradas y el mejor tiempo se guardan en el navegador (`localStorage`).
