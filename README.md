# StelStack

**StelStack** és una aplicació web per apilar traces d'estrelles (*startrails*) i crear circumpolars sintètiques directament al navegador. Funciona íntegrament en local, sense servidors ni dependències externes, i tot el programa viu en un únic fitxer (`app/index.html`) portable entre Linux i Windows.

## De què va

El programa ofereix dues eines principals dins d'una interfície fosca dividida en tres panells (llista d'imatges, visor central i controls):

- **Apilat seqüencial (multi-fotograma):** Processa les fotos una a una per estalviar memòria, amb resolucions proxy (`15%`, `25%`, `50%` i `100%`). Inclou resta de *Dark Frame*, modes `Lighten`, `Average` i `Gap Filling`, efecte cometa amb 4 corbes (Lineal, Quadràtica, Sigmoide i Exponencial), imatge base de paisatge desacoplada, detecció automàtica d'avions i satèl·lits (`4.5σ` a `12.0σ`) i pinzell corrector per lots. També permet exportar pas a pas per muntar timelapses.
- **Una sola foto (circumpolar sintètica):** A partir d'una única fotografia (i una màscara opcional per separar cel i paisatge), permet situar el pol celeste sobre la imatge, aïllar estrelles amb filtre *High-Pass*, controlar el soroll ISO, aplicar rotació bidireccional (`0°` a `180°`) i corregir la distorsió radial gran angular. Opcionalment grava un vídeo timelapse de 10 segons a 24 fps en `MP4` (`Full HD` o `4K`), amb alternativa automàtica a `WebM`.
- **Flux híbrid de 16 bits (PNG i TIFF):** Permet carregar la imatge base en `PNG` o `TIFF` RGB de 16 bits mentre la resta de la seqüència va en `JPG`, mantenint la vista prèvia en 8 bits i conservant el perfil ICC entre el tag `34675` de TIFF i el chunk `iCCP` de PNG. Exporta en `PNG` (8 o 16 bits), `TIFF` (16 bits) i `JPG`.

## Instal·lació i posada en marxa

Com que no té dependències ni procés de compilació, no cal instal·lar res al sistema. Tens tres maneres d'obrir-lo:

### Opció 1: Ús directe en local (recomanada)
1. Descarrega el repositori (botó verd **Code → Download ZIP** a GitHub) i descomprimeix la carpeta, o clona'l des del terminal:
   ```bash
   git clone https://github.com
   ```
2. Obre el fitxer `app/StelStack.html` (per llançar StelStack) o `app/README.html` (per veure la documentació) fent doble clic o arrossegant-lo a un navegador modern (Chrome, Edge, Brave o Firefox). Funciona igual a Linux i a Windows, fins i tot sense connexió a internet.

### Opció 2: Des del navegador amb GitHub Pages
Si actives GitHub Pages al repositori, el pots obrir directament des de:
```text
https://github.io
```
Tot el processament continua fent-se al teu ordinador; cap imatge no es puja a cap servidor.

### Primera prova ràpida
- Prem **Exemple** a la barra superior per generar 20 fotogrames sintètics i provar les eines sense haver de carregar fotos pròpies.
- Prem la icona **`?`** per obrir el manual integrat i la taula completa de dreceres de teclat (`Ctrl + A` / `Cmd + A`, zoom amb la roda del ratolí i desplaçament arrossegant o amb `Ctrl + Clic esquerre`).

## Nota per a desenvolupament

Tot el codi HTML, CSS i JavaScript/Canvas resideix directament a `app/index.html`. No cal cap servidor local ni cap compilador per modificar-lo: desa els canvis i recarrega la pestanya del navegador.
