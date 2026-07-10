# APEX/GP · Demo de web animada con scroll

Pieza de **portafolio de Protopito**: una sola página donde deslizar controla el
tiempo de un video: el carro de F1 acelera cuadro a cuadro mientras haces scroll.
Sirve como demo para vender sitios animados a prospectos.

Página estática (HTML/CSS/JS, sin dependencias ni build). Todo vive en
[`index.html`](index.html) + la carpeta [`frames/`](frames/).

## Cómo funciona la animación

- El video se exporta como **100 fotogramas WebP** (1920px, q90) en `frames/`.
- Pesan ~6.7 MB en total y se descargan **comprimidos** (livianos).
- Solo se **decodifican bajo demanda** el fotograma actual + sus vecinos, con una
  caché LRU de máx. 12 imágenes → RAM ~70 MB en vez de ~900 MB.
- El scroll mapea a un índice de fotograma; el `<canvas>` lo pinta con `object-fit: cover`.
- Resultado: corre fluido y nítido en cualquier dispositivo, sin depender del
  decodificador de video del navegador (que falla en equipos viejos / iOS).

Esta técnica es la misma de las páginas de producto de Apple (AirPods, iPhone).

## Secciones

- Hero de scroll (520vh) con 4 "beats" de texto y velocímetro/marcha en vivo (HUD)
- Ficha técnica de specs
- Footer + botón flotante de WhatsApp (CTA "Quiero una web así" → Protopito)

## Cómo verlo en local

```bash
python -m http.server 8080 --directory clients/apex-gp
# abrir http://localhost:8080
```

> Debe servirse por HTTP (no abrir el archivo con doble clic): los fotogramas se
> cargan con `fetch()` y el `file://` los bloquea. Necesita internet para las
> tipografías (Google Fonts).

## Configuración

- **WhatsApp** (final del `<body>`): `WA_NUMERO` = número de Protopito.
- **og:image** (`<head>`): apunta a `frames/f_075.webp` en el repo público
  `juannico125/apex-gp`. Ajustar si el repo se publica con otro nombre.

## Regenerar los fotogramas (si cambia el video)

```bash
ffmpeg -i origen.mp4 -vf "scale=1920:-2,fps=20" -c:v libwebp -quality 90 frames/f_%03d.webp
N=$(ls frames/*.webp | wc -l); echo "{\"total\": $N}" > frames/manifest.json
```

El sitio lee `frames/manifest.json` para saber cuántos cuadros hay.
