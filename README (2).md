# KARTHALA ENERGY — Site one-page

Site web one-page moderne, responsive et éditorial pour KARTHALA ENERGY, expert en énergie solaire aux Comores.

## Structure du livrable

```
karthala-energy/
├── index.html          (site complet, 78 KB)
├── logo.png            (logo avec fond transparent, 82 KB)
├── README.md           (ce fichier)
└── img/
    ├── hero.webp                   (photo hero — toit tropical avec mer)
    ├── installation-equipe.webp    (équipe en installation)
    ├── karthala-vue.webp           (panneaux avec massif du Karthala)
    ├── installation-toit.webp      (grande installation sur toit rouge)
    ├── coucher-soleil.webp         (panneaux au coucher de soleil)
    ├── ref-assemblee.webp          (logo Assemblée Nationale)
    ├── ref-douane.webp             (emblème Douane Nationale)
    ├── ref-anrtic.webp             (logo ANRTIC)
    ├── ref-yas.webp                (logo YAS)
    ├── ref-telma.webp              (logo Telma — disponible, non utilisé)
    ├── ref-hopital.webp            (photo Hôpital)
    └── ref-pharmacie.webp          (panneau pharmacie)
```

**Poids total : ~660 KB** — excellent pour de la 4G aux Comores.

## Technologie

- HTML5 / CSS3 vanilla (aucun framework, aucune dépendance build)
- JavaScript vanilla pour les interactions
- Fonts Google : **Fraunces** (titres) + **Manrope** (corps)
- Photos en WebP avec lazy-loading pour la performance
- Icônes SVG inline

## Sections

1. **Hero** — titre éditorial + photo réelle d'une installation comorienne vue mer
2. **Marquee** — bandeau défilant clients
3. **Notre histoire** — photo équipe en installation + badge "13 ans" jaune
4. **Bandeau photo Karthala** — citation éditoriale sur fond de paysage avec le volcan
5. **Nos formules** — 6 packs (5 du PDF + sur-mesure pro)
6. **Nos références** — 4 logos clients réels (Assemblée, Douane, ANRTIC, YAS) + 4 tuiles sectorielles
7. **Financement** — 3 options + carte parrainage
8. **Devis** — formulaire avec grille d'appareils interactifs → WhatsApp
9. **CTA final** — fond photo coucher de soleil
10. **Footer** — direction, contact, drapeau comorien

## Palette (fidèle au logo)

| Rôle | Hex |
|---|---|
| Vert Karthala | `#1B3A2F` |
| Vert feuille | `#2F6B3E` |
| Jaune soleil | `#F5C518` |
| Orange ember | `#E67E22` |
| Rouge drapeau | `#C0392B` |
| Crème | `#FAF6EE` |
| Sable | `#F1E9D6` |

## À personnaliser avant mise en ligne

### 1. Numéro WhatsApp du formulaire
Dans `index.html` : `const whatsappNumber = '2693250304';`
Format : indicatif + numéro sans espaces ni +.

### 2. Liens tel:
Cherche `tel:+269325 03 04` → remplace par `tel:+2693250304`.

### 3. Lien WhatsApp flottant
Cherche `https://wa.me/269325 03 04` → `https://wa.me/2693250304`.

### 4. Meta SEO
- `<title>` et `<meta description>` déjà définis
- À ajouter : `<meta property="og:image" content="img/hero.webp">` pour le partage social
- Favicon : ajouter `<link rel="icon" href="logo.png">` dans le `<head>`

### 5. Photos additionnelles (optionnel)
Pour remplacer les 4 dernières tuiles références (Hôpitaux, Pharmacies, Particuliers, Supermarchés) qui utilisent encore des icônes SVG, tu peux fournir des photos réelles de tes installations dans ces secteurs.

## Déploiement

Site 100% statique, déployable partout :

- **Netlify / Vercel** : drag-and-drop du dossier complet, domaine gratuit puis branché sur `karthala-energy.com`
- **GitHub Pages** : push sur une branche `gh-pages`
- **OVH / O2Switch** : upload FTP dans le dossier `www/`
- **Odoo Website** : import du HTML dans un module Website custom

## Responsive

- **Desktop** (>960px) : grille 2 colonnes hero, 3 colonnes packs, 4 colonnes refs
- **Tablette** (600-960px) : hero 1 colonne, packs/refs 2 colonnes
- **Mobile** (<600px) : tout 1 colonne, nav burger, grille appareils 2 colonnes

## Performance

- Temps de chargement attendu : < 1s en 4G
- Photos WebP optimisées (qualité 82, méthode 6)
- Fonts Google : chargement asynchrone via `<link rel="preconnect">`
- SVG inline : pas de requêtes supplémentaires
- `loading="lazy"` sur toutes les images hors du hero

## Prochaines évolutions

- Intégrer le formulaire devis directement à Odoo (via API custom sur `hr.applicant` ou module CRM)
- Page dédiée "Projets réalisés" avec galerie photo
- Blog / actualités
- Simulateur d'économies solaires (consommation SONELEC → ROI)
- Multilingue FR / AR / Shikomori
- Analytics sobre (Plausible / Matomo)
