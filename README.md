# Portfolio - Mode d'emploi

## 📁 Structure des fichiers

Votre portfolio doit contenir **tous ces fichiers dans le même dossier** :

```
mon-portfolio/
├── index.html                              (Page d'accueil)
├── project.html                            (Page de détail des projets)
├── projects-data.json                      (Base de données des projets)
├── File_Adobe_InDesign_CC_icon.svg        (Icône InDesign)
├── File_Adobe_Photoshop_CC_icon.svg       (Icône Photoshop)
├── File_Adobe_Illustrator_CC_icon.svg     (Icône Illustrator)
├── Capture_d_écran_2025-08-28_095842.png (Image 1 - Couverture)
├── Capture_d_écran_2025-08-28_103007.png (Image 2)
├── Capture_d_écran_2025-08-28_104038.png (Image 3)
├── Capture_d_écran_2025-08-28_104106.png (Image 4)
└── Capture_d_écran_2025-08-28_104136.png (Image 5)
```

## 🚀 Comment l'utiliser

### Option 1 : Ouvrir localement (peut avoir des problèmes)
1. Téléchargez TOUS les fichiers
2. Mettez-les dans le même dossier
3. Double-cliquez sur `index.html`

⚠️ **Problème potentiel** : Certains navigateurs bloquent le chargement du fichier JSON à cause de la sécurité CORS.

### Option 2 : Utiliser un serveur local (recommandé)

#### Avec Python (si installé) :
```bash
# Dans le dossier du portfolio
python -m http.server 8000
```
Puis ouvrez : `http://localhost:8000`

#### Avec Node.js (si installé) :
```bash
# Installer http-server globalement (une seule fois)
npm install -g http-server

# Dans le dossier du portfolio
http-server
```
Puis ouvrez : `http://localhost:8080`

#### Avec VS Code :
1. Installez l'extension "Live Server"
2. Clic droit sur `index.html` → "Open with Live Server"

### Option 3 : Héberger en ligne (meilleure solution)

#### Sur GitHub Pages (gratuit) :
1. Créez un compte GitHub
2. Créez un nouveau repository
3. Uploadez tous les fichiers
4. Activez GitHub Pages dans Settings
5. Votre portfolio sera accessible à : `votre-nom.github.io/nom-du-repo`

#### Sur Netlify (gratuit) :
1. Créez un compte sur netlify.com
2. Glissez-déposez votre dossier
3. Votre portfolio est en ligne en quelques secondes !

## ✨ Fonctionnalités

- **Page d'accueil** : Présentation, compétences, expériences et projets
- **Navigation fluide** : Animations smooth scroll
- **Projets dynamiques** : Chargés depuis le fichier JSON
- **Page détaillée** : Cliquez sur un projet pour voir tous les détails
- **Responsive** : Fonctionne sur mobile, tablette et desktop
- **Icônes Adobe** : Affichage des logos officiels pour vos outils

## 🎨 Personnalisation

### Modifier vos informations personnelles
Éditez `index.html` et cherchez :
- Hero section (ligne ~656) : Votre titre et description
- Expériences (ligne ~775) : Vos expériences professionnelles

### Ajouter/Modifier des projets
Éditez `projects-data.json` :

```json
{
  "id": "mon-projet",
  "title": "Titre du projet",
  "slug": "mon-projet",
  "category": "Catégorie",
  "thumbnail": "image.png",
  "description": "Description longue",
  "shortDescription": "Description courte",
  "technologies": ["Tech1", "Tech2"],
  "date": "2025-01",
  "client": "Nom du client",
  "duration": "2 mois",
  "role": "Votre rôle",
  "challenges": "Le défi",
  "solution": "La solution",
  "results": ["Résultat 1", "Résultat 2"],
  "images": ["image1.png", "image2.png"],
  "links": {
    "live": "https://...",
    "github": null
  }
}
```

### Ajouter des icônes personnalisées
Pour utiliser des icônes comme pour Adobe, modifiez le format de `technologies` :

```json
"technologies": [
  {
    "name": "Nom de l'outil",
    "icon": "chemin-vers-icone.svg"
  }
]
```

## 🎯 Couleurs et style

Le portfolio utilise un thème sombre avec des accents roses. Pour modifier les couleurs, éditez les variables CSS dans `index.html` (ligne ~17) :

```css
:root {
    --bg-primary: #0a0a0f;        /* Fond principal */
    --bg-secondary: #121218;      /* Fond secondaire */
    --bg-card: #1a1a24;          /* Fond des cartes */
    --accent: #ff3366;           /* Couleur d'accent */
    --text-primary: #ffffff;     /* Texte principal */
    --text-secondary: #9ca3af;   /* Texte secondaire */
}
```

## 🐛 Problèmes courants

### Les projets ne s'affichent pas
- Vérifiez que `projects-data.json` est bien dans le même dossier
- Utilisez un serveur local au lieu d'ouvrir directement le fichier
- Ouvrez la console (F12) pour voir les erreurs

### Les images ne s'affichent pas
- Vérifiez que les noms de fichiers sont exactement les mêmes (avec accents, espaces, etc.)
- Les chemins dans le JSON doivent correspondre aux noms des fichiers

### Les icônes Adobe ne s'affichent pas
- Vérifiez que les 3 fichiers SVG sont bien présents
- Les noms doivent être exactement : `File_Adobe_InDesign_CC_icon.svg`, etc.

## 📧 Support

Si vous rencontrez des problèmes, vérifiez :
1. Que tous les fichiers sont dans le même dossier
2. Que vous utilisez un serveur local ou un hébergement web
3. La console du navigateur (F12 → Console) pour les erreurs

Bon courage avec votre portfolio ! 🚀
