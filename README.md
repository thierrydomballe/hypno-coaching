# Thierry Domballe — Site V13

## Évolutions de la V13
- **Hero & mobile :** intégration de la nouvelle photo hero (`hero.jpg` et `hero.webp`, 1920 × 1080 px) avec cadrage ajusté et maintien sur une seule ligne de `COACHING · HYPNOSE ERICKSONNIENNE · EFT` sur écran mobile.
- **Contenus & différenciation :**
  - Correction grammaticale et stylistique de la section « Qui je suis » (suppression de la répétition de « qui » et accord de « basé ») et formulation plus incarnée sur `index.html`, `index-en.html`, `parcours.html` et `background.html`.
  - Enrichissement concret de l'apport du mentoring sur les situations professionnelles (`index.html`, `index-en.html`, `approche.html`, `approach.html`, `questions.html`, `questions-en.html`).
  - Vérification de l'absence totale des termes à exclure (`Hypno-MDR`, `accompagnement bénévole`, `démarche personnelle et indépendante`), de promesses de résultats garantis ou en quelques séances, et de toute présentation médicale de l'hypnose.
- **Mentions légales et RGPD :** finalisation complète (suppression des notes internes « À compléter avant publication » et du numéro de téléphone dans la modale), ajout des modalités RGPD, du prestataire de formulaire (Netlify Forms), de la durée de conservation (12 mois max) et de l'engagement de confidentialité encadré.
- **Compatibilité Google Search Console :** harmonisation stricte d'une forme unique d'URL sur tout le site (liens internes, balises `canonical`, `hreflang`, `og:url` et `sitemap.xml` alignés), avec redirections permanentes `301` dans `netlify.toml` des variantes sans `.html` et `/index.html` vers leurs URL canoniques.
