# Slå Kjell

Et lite nettleserspill: Kjell er et oppdiktet 3D-hode som følger musepekeren, har følelser, husker deg mellom besøk og sier «au» med babystemme når du slår ham.

## Spill

Åpne `index.html` i en nettleser, eller publiser repoet med GitHub Pages (se under).

## Publiser med GitHub Pages

1. Last opp `index.html` og `README.md` til roten av repoet.
2. Gå til **Settings → Pages**.
3. Under **Build and deployment** velger du **Deploy from a branch**, branch `main` og mappe `/ (root)`, og trykker **Save**.
4. Etter et minutt eller to ligger spillet på `https://<brukernavn>.github.io/<repo-navn>/`.

## Teknisk

- Alt ligger i én fil: `index.html`.
- 3D-grafikken bruker [three.js](https://threejs.org/) r128, som lastes fra cdnjs. Spillet krever derfor internett.
- Stemmen bruker nettleserens innebygde talesyntese (Web Speech API), med pipelyd laget i Web Audio som alternativ.
- Kjells hukommelse lagres i `localStorage` i nettleseren til den som spiller.
