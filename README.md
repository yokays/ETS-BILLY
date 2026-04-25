# EF COUVERTURE - Site web

Site vitrine 2 pages pour **EF Couverture**, entreprise de couverture, charpente, zinguerie, ravalement et dépannage toiture intervenant partout en France métropolitaine.

## Stack

- HTML5 statique
- [Tailwind CSS](https://tailwindcss.com/) (via CDN)
- [Lucide Icons](https://lucide.dev/) (via CDN)
- Google Fonts : Montserrat
- JavaScript vanilla (menu mobile, fade-in scroll, formulaire mailto)

Aucune dépendance backend, aucun build : c'est du HTML pur, prêt à déployer.

## Pages

- `index.html` - Accueil (hero, services, pourquoi nous choisir, avis Google, CTA, footer)
- `contact.html` - Contact (coordonnées, formulaire, bandeau urgence)

## Identité

- Bleu marine `#1e3a8a`, Rouge `#dc2626`, Blanc, Gris clair `#f3f4f6`
- Police Montserrat
- Logo SVG : `assets/logo.svg`
- Image hero placeholder : `assets/hero.svg` (à remplacer par une vraie photo de toiture)

## Coordonnées intégrées

- Téléphone : `07 81 98 22 95` (liens `tel:+33781982295`)
- Email : `efcouverture94@gmail.com` (liens `mailto:`)
- Zone : France métropolitaine, 7j/7

## Lancer en local

Ouvrir simplement `index.html` dans un navigateur, ou servir le dossier :

```bash
# avec Python
python3 -m http.server 8000

# ou avec npx
npx serve .
```

Puis visiter http://localhost:8000.

## Déploiement

Le site est 100% statique, déployable sans configuration sur :

### Netlify
1. Drag & drop du dossier sur https://app.netlify.com/drop
2. Ou connecter le repo Git, build command : *(vide)*, publish directory : `.`

### Vercel
```bash
npx vercel --prod
```
Framework preset : *Other* (HTML statique).

### OVH / hébergement mutualisé
Uploader tout le dossier (`index.html`, `contact.html`, `assets/`) à la racine du `www/` via FTP.

### GitHub Pages
Settings → Pages → Branch : `main` (ou la branche courante) → `/ (root)`.

## Personnalisation rapide

| Élément | Où ? |
|---|---|
| Téléphone | Recherche/remplacer `07 81 98 22 95` et `+33781982295` |
| Email | Recherche/remplacer `efcouverture94@gmail.com` |
| Couleurs | Bloc `tailwind.config` en haut de chaque HTML |
| Logo | `assets/logo.svg` |
| Image hero | `assets/hero.svg` (remplacer par une vraie photo `.jpg`) |
| Avis clients | Section `#avis` dans `index.html` |

## SEO

- Balises `<title>` et `<meta description>` sur chaque page
- Données structurées Schema.org `LocalBusiness` avec `areaServed: FR`
- Open Graph
- Liens canoniques (à ajuster avec le vrai domaine)
- Tous les CTA téléphone sont cliquables (`tel:`)

## Accessibilité & UX

- Mobile-first, menu burger sur mobile
- Bouton d'appel flottant rouge fixe en bas à droite (mobile uniquement)
- Animations fade-in au scroll via Intersection Observer
- Liens `tel:` et `mailto:` partout
- Formulaire de contact qui ouvre le client mail par défaut

## Anciens fichiers

Les fichiers issus de l'ancien site (Billy Couverture) sont conservés dans le repo (`services.html`, `Contact.html`, etc.) mais ne sont plus liés depuis les nouvelles pages. Ils peuvent être supprimés au besoin.

---

© 2026 EF Couverture
