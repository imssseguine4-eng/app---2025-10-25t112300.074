# Le Connaisseur des Catalogues - Blog Statique (Édition Élégance Sombre)

Ce projet est un blog statique en HTML et CSS conçu pour CatalogueThisWeek.com. Il est pensé pour être léger, rapide, optimisé pour le SEO et entièrement réactif, sans utiliser de JavaScript ni de frameworks externes. Cette version présente un thème sophistiqué et luxueux "Élégance Sombre".

## Aperçu du Projet

Le blog sert de plateforme de marketing de contenu pour offrir de la valeur aux utilisateurs à travers des conseils et des stratégies élégantes pour optimiser leurs achats dans divers supermarchés à travers le monde. Avec un accent sur un design raffiné et un ton luxueux, il vise à générer du trafic vers le site principal `cataloguethisweek.com`. Tout le contenu est en français.

### Caractéristiques

- **HTML & CSS Purs :** Pas de JavaScript, garantissant une performance et une compatibilité maximales.
- **Thème Élégance Sombre :** Un design professionnel et immersif utilisant une palette de couleurs sombres avec des accents dorés, et la police "Playfair Display" pour une touche de prestige.
- **Design Réactif :** Une mise en page "mobile-first" construite avec CSS Grid et Flexbox, offrant une expérience transparente sur tous les appareils.
- **Optimisé pour le SEO :** Structure HTML sémantique et propre avec des balises méta uniques (titre, description, mots-clés) pour chaque page.
- **Interface Utilisateur Cohérente :** Une mise en page unifiée, conviviale et facile à naviguer sur toutes les pages.

## Structure des Fichiers

Le projet suit une structure de fichiers simple et intuitive :

```
/
|-- index.html                       # Page d'accueil principale
|-- offers.html                      # Sous-page des offres par pays
|-- about.html                       # Sous-page "À Propos"
|-- contact.html                     # Sous-page de contact
|-- styles.css                       # Feuille de style unique pour toutes les pages
|-- article-uk-sainsburys.html       # Exemple de page d'article
|-- article-us-publix.html           # Exemple de page d'article
|-- article-de-rewe.html             # Exemple de page d'article
|-- article-ca-no-frills.html        # Exemple de page d'article
|-- article-au-woolworths.html       # Exemple de page d'article
|-- article-za-shoprite.html         # Exemple de page d'article
|-- README.md                        # Ce fichier de documentation
```

## Comment Ajouter un Nouvel Article

1.  **Dupliquer un Fichier d'Article Existant :** Copiez et collez un fichier HTML d'article existant (par ex., `article-uk-sainsburys.html`).
2.  **Renommer le Nouveau Fichier :** Utilisez un nom convivial pour les URL et descriptif (par ex., `article-fr-carrefour.html`).
3.  **Mettre à Jour le Contenu (en français) :**
    -   Modifiez le `<title>`, `<meta name="description">`, et `<meta name="keywords">` dans la section `<head>`.
    -   Mettez à jour le titre `<h1>` dans la section `.article-header`.
    -   Modifiez la date de publication et le lien de la catégorie dans le paragraphe `.article-meta`.
    -   Remplacez le corps de l'article par votre nouveau texte, en utilisant des balises sémantiques comme `<h2>`, `<h3>`, `<p>`, `<ul>`, etc.
    -   Mettez à jour les liens dans le widget "Articles Connexes" dans la barre latérale (`<aside>`).
4.  **Lier le Nouvel Article :** Sur la page d'accueil (`index.html`), ajoutez une nouvelle carte d'article menant à votre nouveau fichier.

## Personnalisation

### Couleurs et Polices

Les couleurs primaires, les polices et autres éléments de design sont définis comme des variables CSS dans le sélecteur `:root` au début de `styles.css`. Vous pouvez facilement changer l'apparence du site en modifiant ces variables.

```css
:root {
    --background-color: #1a1a1a;
    --text-color: #e0e0e0;
    --heading-color: #ffffff;
    --accent-color: #d4af37;
    --font-family-heading: 'Playfair Display', serif;
    --font-family-body: 'Merriweather', serif;
    /* ... etc. */
}
```

### Contenu

Tout le contenu est codé en dur directement dans les fichiers HTML. Pour modifier le texte sur n'importe quelle page, ouvrez simplement le fichier `.html` correspondant et modifiez-le directement.
