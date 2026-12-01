# Emmerske kirke og bedehus, lydguide

Lyttesider til udstillingen **Historiske nedslag i Emmerske kirke og bedehus** på Emmerske Efterskole i Tønder.

Hver plakat i udstillingen har en QR kode. Koden åbner en lille side, hvor man med ét tryk kan høre plakatens tekst læst op og læse med på mobilen.

Siderne udgives med GitHub Pages fra grenen `main`:

| Plakat | Lytteside | Lydfil |
| --- | --- | --- |
| 01 Bedehuset i Emmerske | https://qvisty.github.io/emmerske-kirke/bedehus/ | `bedehus/bedehus.mp3` |
| 02 Emmerske skole | https://qvisty.github.io/emmerske-kirke/skole/ | `skole/skole.mp3` |

Forsiden https://qvisty.github.io/emmerske-kirke/ linker til alle lyttesider.

## Opbygning

```
index.html            forside med links til alle plakater
bedehus/index.html    lytteside til plakat 01
bedehus/bedehus.mp3   oplæsning af plakat 01
skole/index.html      lytteside til plakat 02
skole/skole.mp3       oplæsning af plakat 02
.nojekyll             får GitHub Pages til at udgive filerne som de er
```

Siderne er rene HTML filer uden byggetrin. De er lavet med mobilen som udgangspunkt: stor afspilknap, spol 15 sekunder tilbage, valg af tempo, teksten til at læse med og en lille afspillerbjælke i bunden, når man ruller ned. Lyden kan også styres fra telefonens låseskærm.

## Skift en optagelse

1. Gem den nye optagelse som MP3, gerne i mono og 96 kbit/s.
2. Giv den præcis samme navn som den gamle, fx `skole.mp3`.
3. Upload den i samme mappe på GitHub (Add file, Upload files) og bekræft med Commit changes.

Adressen og QR koden på plakaten forbliver den samme. Der kan gå et par minutter, før den nye lyd er ude.

Teksten under "Læs med" står direkte i sidens `index.html` og kan rettes samme sted. Linjen "Demooptagelse af første del af teksten" kan slettes, når den endelige optagelse er lagt op.

## Ny plakat

Kopiér mappen `skole`, giv den et nyt navn, ret titel, nummer, undertitel og tekst i `index.html`, læg lydfilen ind og tilføj et link på forsiden.
