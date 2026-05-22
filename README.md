# NavigationCheck

Application web PWA (Progressive Web App) pour navigateurs — installable sur iOS via Safari "Ajouter à l'écran d'accueil".

## Fonctionnalités

- **Checklists contextuelles** : navigation côtière (2–6 milles) ou fluviale
- **Gestion des sorties** : déclarer une sortie, suivre les items, archiver l'historique
- **6 fiches réflexes** illustrées :
  1. RIPAM — règles de barre et de route (avec diagrammes SVG)
  2. Balisage AISM Région A — marques latérales, cardinales, spéciales (buoys SVG)
  3. Livre des feux — abréviations, couleurs, secteurs de feux (diagramme SVG)
  4. Instructions nautiques & sécurité — MAYDAY, météo Beaufort, CROSS
  5. Signalisation fluviale CEVNI/VNF — panneaux d'interdiction, obligation, restriction
  6. Procédure d'éclusage — signaux lumineux (5 états SVG) + étapes

## Usage

Ouvrir `navicheck.html` directement dans le navigateur, ou servir localement :

```bash
python -m http.server 7788
```

Puis ouvrir `http://localhost:7788/navicheck.html`.

### Installation iOS (PWA)

1. Ouvrir dans Safari sur iPhone/iPad
2. Bouton partage → **Ajouter à l'écran d'accueil**
3. L'app s'installe sans XCode ni App Store

## Architecture

Fichier unique auto-contenu : HTML + CSS + JS + SVG inline. Persistence via `localStorage`.
