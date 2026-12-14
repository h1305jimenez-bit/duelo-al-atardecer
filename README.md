# Duelo al atardecer · con la cámara

Un duelo del viejo oeste en primera persona que se juega con la mano delante de la cámara.

## Cómo se juega

1. Abre la página y pulsa **Cámara**. Da permiso para usarla.
2. Haz una pistola con la mano: **índice y corazón estirados**, anular y meñique doblados, pulgar arriba.
3. Baja la mano **por debajo de la línea amarilla** (la funda) y quédate quieto. El duelo empieza solo.
4. Al sonar la campana y ver **¡FUEGO!**, sube la mano por encima de la línea roja: desenfundas.
5. Apunta con los dedos y **baja el pulgar** como si soltaras el martillo (o da un golpe de muñeca hacia arriba) para disparar.
6. Muestra la **mano abierta** para seguir al siguiente duelo.

Si subes la pistola antes de la campana, es trampa y pierdes una vida. También se puede jugar sin cámara, tocando la pantalla o con el ratón.

**Duelo a dos:** dos personas delante de la misma cámara, cada una en su lado. Gana quien desenfunda primero después de la campana.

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
