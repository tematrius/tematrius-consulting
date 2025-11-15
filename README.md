# Thematrius Consulting - Site Web

Site web professionnel pour Thematrius Consulting, agence de services informatiques et technologiques.

## 🚀 Services Proposés

- **Design Graphique** : Affiches, logos, cartes de visite
- **Développement Web** : Applications web et sites vitrines
- **Maintenance Informatique** : Maintenance à domicile (ordinateurs, imprimantes, équipements)
- **Bases de Données** : Création et administration de bases de données
- **Installation Réseaux** : Installation de réseaux domestiques
- **Support Technique** : Assistance et conseils personnalisés

## 📋 Prérequis

Aucun prérequis nécessaire ! C'est un site statique HTML/CSS/JS qui peut être déployé directement.

## 🛠️ Installation Locale

1. Clonez ou téléchargez ce projet
2. Ouvrez `index.html` dans votre navigateur
3. Ou utilisez un serveur local :
   ```bash
   # Avec Python
   python -m http.server 8000
   
   # Avec Node.js (http-server)
   npx http-server
   ```

## 📝 Configuration WhatsApp

**IMPORTANT** : Avant de déployer, remplacez le numéro WhatsApp dans les fichiers suivants :

1. Dans `index.html`, remplacez `33600000000` par votre numéro WhatsApp réel (format international sans le +)
   - Exemple : Si votre numéro est +33 6 12 34 56 78, utilisez `33612345678`
   - Recherchez `wa.me/33600000000` et remplacez-le

2. Les emplacements à modifier :
   - Ligne du bouton WhatsApp dans la section contact
   - Ligne du bouton flottant WhatsApp

## 🌐 Déploiement sur Netlify

### Méthode 1 : Drag & Drop
1. Allez sur [Netlify](https://www.netlify.com)
2. Connectez-vous ou créez un compte
3. Glissez-déposez le dossier du projet dans la zone de déploiement

### Méthode 2 : Via Git
1. Créez un dépôt Git (GitHub, GitLab, etc.)
2. Poussez votre code
3. Connectez votre dépôt à Netlify
4. Netlify détectera automatiquement la configuration

### Méthode 3 : Netlify CLI
```bash
# Installer Netlify CLI
npm install -g netlify-cli

# Se connecter
netlify login

# Déployer
netlify deploy --prod
```

## 📱 Fonctionnalités

- ✅ Design moderne et responsive
- ✅ Navigation fluide
- ✅ Bouton WhatsApp flottant
- ✅ Animations au scroll
- ✅ Optimisé pour mobile et desktop
- ✅ Prêt pour le SEO

## 🎨 Personnalisation

### Couleurs
Modifiez les variables CSS dans `styles.css` :
```css
:root {
    --primary-color: #2563eb;
    --secondary-color: #25D366;
    /* ... */
}
```

### Contenu
Modifiez directement le contenu dans `index.html` pour personnaliser les textes et services.

## 📞 Support

Pour toute question ou modification, contactez Thematrius Consulting.

---

© 2024 Thematrius Consulting. Tous droits réservés.

