# Thierry Domballe — Site V12

## Évolutions de la V12
- Intégration du nouveau snippet Testimonial.to (`widget-embed.js` + `div.testimonial-to-embed` avec `data-resize="true"`) juste avant la section finale de contact sur `index.html` et `index-en.html`.
- Conservation de la structure à 5 rubriques par langue et des évolutions de la V11 (alignement plein cadre de « Qui je suis », titre du hero sur 2 lignes, portrait sur `parcours.html` / `background.html`).

## Contrôles effectués avant livraison
- Vérification de l'intégrité de l'archive `thierry-domballe-site-reorganise-v12.zip` (26 fichiers) et de la présence exacte du snippet Testimonial.to dans `index.html` et `index-en.html`.
- Vérification automatisée de l'absence de liens internes cassés sur les 12 pages HTML, d'un `<h1>` unique par page, des balises `canonical` et `hreflang`, du JSON-LD, des formulaires Netlify et de `sitemap.xml` (10 URL).

## Contrôles NON effectués
- Aucun rendu graphique dans un navigateur réel (ordinateur ou mobile) ni chargement réseau du script externe `widget-embed.js` n'ont été exécutés.
- Aucun test réel de soumission de formulaire ni de déclenchement GA4 sur un site déployé sur Netlify n'a été réalisé.
