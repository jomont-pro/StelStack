<h1>
  <img src="./StelStack_1.0/StelStack_logo.png" alt="Logo de StelStack" width="47" align="absmiddle" />
  StelStack
</h1>

**StelStack** és una aplicació web per apilar traces d'estrelles (*startrails*) i crear circumpolars sintètiques directament al navegador. Funciona íntegrament en local, sense servidors ni dependències externes, i tot el programa viu en un únic fitxer (`StelStack.html`) compatible amb Linux, Windows i Mac.

## De què va


### Apilat seqüencial d'estrelles (multi-fotograma)
Autèntic apilador, processa les fotos una a una i les fusiona en una sola. Per això, utilitza resolucions proxy per tal d'estalviar memòria (`15%`, `25%`, `50%` i `100%`). Inclou resta de *Dark Frame*, modes de fusió `Lighten`, `Average` i `Gap Filling`, efecte cometa amb 4 corbes (Lineal, Quadràtica, Sigmoide i Exponencial), imatge base de paisatge desacoplada de 16 bits (opcional), detecció automàtica d'avions i satèl·lits (`4.5σ` a `12.0σ`) i pinzell corrector per lots. També permet exportar pas a pas per muntar timelapses.



https://github.com/user-attachments/assets/58983b27-b771-4b53-9fd8-b56fa007127c



### Una sola foto (circumpolar sintètica)
A partir de dues imatges, una foto base i una màscara en blanc i negre, aquesta última generada amb un revelador o editor d'imatges per tal de separar cel i paisatge, permet simular una circumpolar situant el pol celeste sobre la imatge, aïllar estrelles amb filtre *High-Pass*, controlar el soroll ISO, aplicar rotació bidireccional (`0°` a `180°`) i corregir la distorsió radial gran angular. Opcionalment grava un vídeo timelapse de 10 segons a 24 fps en `MP4` (`Full HD` o `4K`), amb alternativa automàtica a `WebM`.
**Flux híbrid de 16 bits (PNG i TIFF):** Permet carregar la imatge base en `PNG` o `TIFF` RGB de 16 bits mentre la resta de la seqüència va en `JPG`, mantenint la vista prèvia en 8 bits i conservant el perfil ICC entre el tag `34675` de TIFF i el chunk `iCCP` de PNG. Exporta en `PNG` (8 o 16 bits), `TIFF` (16 bits) i `JPG`.



https://github.com/user-attachments/assets/7ce134ce-25fe-4123-bffc-fa4f65a663da



## Instal·lació i posada en marxa

Com que no té dependències ni procés de compilació, no cal instal·lar res al sistema. Tens més d'una manera d'obrir-lo:

### Opció 1: Ús directe en local (recomanada)
Descarrega el repositori (botó verd **Code → Download ZIP** a GitHub) i descomprimeix la carpeta, guarda-la a on vulguis. Per obrir el programa ves a StelStack-main/StelStack_1.0 i clicar a StelStack.html o botó dret per obrir-lo amb el teu navegador preferit Firefox, Brave, Chrome...
### Opció 2: clona'l des del terminal
#### Per Linux, MacOs i Git Bash
```bash
H=github.com
git clone --depth 1 --filter=blob:none --no-checkout https://$H/jomont-pro/StelStack.git
cd StelStack
git sparse-checkout set --no-cone '/StelStack_1.0/'
git checkout

```
#### Per Windows (PowerShell)
```bash
$H = "github.com"
git clone --depth 1 --filter=blob:none --no-checkout "https://$H/jomont-pro/StelStack.git"
cd StelStack
git sparse-checkout set --no-cone '/StelStack_1.0/'
git checkout

```
Quan el tinguis descarregat, entra a la carpeta StelStack/StelStack_1.0 i clica el fitxer `StelStack.html` (per llançar StelStack) o `README.html` (per veure la documentació) fent doble clic o arrossegant-lo a un navegador modern (Chrome, Edge, Brave o Firefox). Funciona igual a Linux, Mac i Windows, fins i tot sense connexió a internet.

### Opció 3: Amb l'enllaç directe a la pàgina
Posant l'enllaç de la pàgina de GitHub obriràs directament el programa, aquest es carregarà al teu navegador i ja podràs treballar tranquil·lament en local:
```text
https://jomont-pro.github.io/StelStack/
```

Tot el processament continua fent-se al teu ordinador; cap imatge no es puja a cap servidor.

### Primera prova ràpida
- Prem **Exemple** a la barra superior per generar 20 fotogrames sintètics i provar les eines sense haver de carregar fotos pròpies.
- Prem la icona **`?`** per obrir el manual integrat i la taula completa de dreceres de teclat (`Ctrl + A` / `Cmd + A`, zoom amb la roda del ratolí i desplaçament arrossegant o amb `Ctrl + Clic esquerre`).

