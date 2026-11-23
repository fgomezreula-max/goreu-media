# goreu-media: videos en tránsito hacia Buffer

Este repo es **privado** y está **siempre vacío** (solo tiene este archivo). Sirve para una sola cosa: darle a Buffer un link de descarga para cada video, porque la conexión con Buffer no recibe archivos, solo links.

No subas acá nada del sistema ni de clientes. Supabase no se usa para videos: su espacio es para los datos de los clientes.

## Ciclo para publicar un video (siempre igual)

**0. Instagram exige *faststart*** (el índice del video al principio del archivo). Los videos del kit ya salen así desde el 19/11. Con un video de otro lado, pasalo antes por:
```
ffmpeg -i entrada.mp4 -c copy -movflags +faststart salida.mp4
```
Sin eso, TikTok lo publica pero Instagram lo rechaza con "issue with the media".

**1. Subir el video al repo**
```
cp ruta/al/video.mp4 videos/AAAA-MM-DD-nombre.mp4
git add videos && git commit -m "Video en tránsito: nombre" && git push
```

**2. Pedir el link temporal.** Vence a los pocos minutos y no hace falta que el repo sea público.
```
gh api repos/fgomezreula-max/goreu-media/contents/videos/AAAA-MM-DD-nombre.mp4 --jq .download_url
```
Da algo como `https://raw.githubusercontent.com/fgomezreula-max/goreu-media/main/videos/...mp4?token=...`. Pedí un link nuevo para cada publicación.

**3. Publicar con Buffer** (`create_post`), pasando ese link en `assets: [{video: {url: LINK}}]`:
- **TikTok:** canales `goreu_sistemas` (6afc81e9ece6dfde5ffa0669) y `goreu_systems` (6afeed37ece6dfde5f1dec58). De 3 a 5 hashtags.
- **Instagram:** canal `goreu_sistemas` (6afe61a5ece6dfde5f17171b), con `metadata.instagram: {type: "reel", shouldShareToFeed: true}`. Hashtags con movimiento del rubro.
- `isAiGenerated: true` (la voz es IA).

**4. Confirmar que salió.** Esperá a que `get_post` diga `status: "sent"` en **todas** las publicaciones, sobre todo en Instagram. TikTok copia el video a Buffer apenas se crea el post, pero Instagram lo descarga recién cuando publica. Si se borra antes, falla.

**5. Borrar el video del todo.** Así no queda en el historial y el repo vuelve a cero:
```
git checkout --orphan limpio
git rm -rf --cached videos && rm -rf videos
git add LEEME.md && git commit -m "Repo vacío"
git branch -D main && git branch -m main
git push --force origin main
```
Borrá también la copia local del video en la compu.

## Después de publicar, a mano
Buffer no deja ocultar el recuento de Me gusta: en Instagram hay que apagarlo desde la app, en la publicación → "…" → "Ocultar recuento de Me gusta".
