# Devis Réno

Application mobile de devis de **rénovation**. Tu crées un chantier, tu ajoutes les pièces avec leurs mesures, puis tu coches électricité, murs, sol, plafond, plomberie ou démolition. L'app calcule les surfaces, choisit les travaux et les prix (moyennes Belgique 2026, hors TVA, modifiables), applique la bonne TVA (6 % / 21 % en Belgique, 10 % / 20 % en France, autoliquidation pour une entreprise) et crée le devis PDF.

## Installer sur Android

1. Ouvre **https://masmin2424.github.io/Renovation/** dans Chrome.
2. Menu ⋮ → **Installer l'application** (ou **Ajouter à l'écran d'accueil**).
3. L'icône « Devis Réno » apparaît sur l'écran d'accueil. Après la première ouverture, l'app marche aussi sans internet.

Sur iPhone : Safari → **Partager** → **Sur l'écran d'accueil**.

## Données

Les chantiers et les réglages restent uniquement sur le téléphone. Pour garder une copie : **Réglages → Sauvegarder**, puis **Restaurer** sur l'autre appareil.

## Mise à jour

Remplace `index.html`, puis change `devis-reno-v1` en `devis-reno-v2` dans `sw.js` pour que les téléphones reçoivent la nouvelle version.

`pdf-lib.min.js` : bibliothèque PDF open source (licence MIT, voir `pdf-lib-LICENSE.md`).
