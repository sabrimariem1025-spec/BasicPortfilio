# Guide de Formation - Portfolio Professionnel

## 📚 Table des matières
1. [Introduction](#introduction)
2. [Structure du projet](#structure-du-projet)
3. [Personnalisation](#personnalisation)
4. [Configuration de l'envoi d'emails](#configuration-de-lenvoi-demails)
5. [Déploiement sur Vercel](#déploiement-sur-vercel)
6. [Exercices pratiques](#exercices-pratiques)
7. [Ressources supplémentaires](#ressources-supplémentaires)

---

## 🎯 Introduction

Bienvenue dans ce guide de formation pour créer votre portfolio professionnel!

### Qu'est-ce qu'un portfolio?
Un portfolio est votre vitrine en ligne. Il présente:
- Vos compétences
- Vos projets
- Votre personnalité professionnelle
- Un moyen de vous contacter

### Technologies utilisées
- **HTML5** - Structure du contenu
- **CSS3** - Design et mise en page
- **JavaScript** - Interactivité
- **Web3Forms** - Service d'envoi d'emails
- **Vercel** - Hébergement gratuit

---

## 📁 Structure du projet

```
portfolio/
│
├── index.html          # Page principale
├── styles.css          # Styles CSS
├── script.js           # Code JavaScript
└── GUIDE-FORMATION.md  # Ce guide
```

### Explication des fichiers

**index.html** - Contient toute la structure de votre page:
- Navigation
- Section Hero (présentation)
- À propos
- Compétences
- Projets
- Contact
- Footer

**styles.css** - Tous les styles visuels:
- Variables CSS (couleurs, espacements)
- Styles des sections
- Animations
- Responsive design (mobile, tablette, desktop)

**script.js** - Fonctionnalités interactives:
- Menu mobile
- Animations au scroll
- Formulaire de contact avec Web3Forms
- Navigation active

---

## ✏️ Personnalisation

### Étape 1: Informations personnelles

Ouvrez `index.html` et remplacez:

```html
<!-- Ligne 14: Titre de la page -->
<title>Mariem - Portfolio</title>

<!-- Ligne 21: Logo/Nom -->
<a href="#" class="logo">Mariem</a>

<!-- Ligne 37: Nom dans le Hero -->
<h1 class="hero-title">
    Bonjour, je suis <span class="highlight">Mariem</span>
</h1>

<!-- Ligne 39: Titre professionnel -->
<p class="hero-subtitle">Développeur Web | Créateur d'expériences numériques</p>
```

### Étape 2: Section À propos

Personnalisez votre présentation:

```html
<!-- À partir de la ligne 62 -->
<div class="about-text">
    <p>
        [Écrivez quelques phrases sur vous, votre parcours, vos passions]
    </p>
    <p>
        [Parlez de vos objectifs, ce que vous cherchez, vos ambitions]
    </p>
```

Mettez à jour vos informations:

```html
<!-- Ligne 78-89 -->
<div class="info-item">
    <span class="info-label">Localisation</span>
    <span class="info-value">Votre Ville</span>
</div>
<div class="info-item">
    <span class="info-label">Email</span>
    <span class="info-value">votre.email@exemple.com</span>
</div>
```

### Étape 3: Personnaliser les compétences

Ajoutez ou modifiez vos compétences dans la section Skills:

```html
<!-- Exemple: Ajouter une nouvelle compétence -->
<div class="skill-card">
    <div class="skill-icon">
        <!-- Choisissez une icône sur https://heroicons.com -->
        <svg width="40" height="40" viewBox="0 0 24 24">
            <!-- Code SVG de l'icône -->
        </svg>
    </div>
    <h3>Nom de la compétence</h3>
    <p>Description de la compétence</p>
</div>
```

### Étape 4: Ajouter vos projets

Pour chaque projet, dupliquez ce bloc:

```html
<article class="project-card">
    <div class="project-image">
        <img src="chemin/vers/image.jpg" alt="Description du projet">
    </div>
    <div class="project-content">
        <h3 class="project-title">Nom du Projet</h3>
        <p class="project-description">
            Description détaillée de votre projet
        </p>
        <div class="project-tags">
            <span class="tag">HTML</span>
            <span class="tag">CSS</span>
            <span class="tag">JavaScript</span>
        </div>
        <div class="project-links">
            <a href="URL_DU_PROJET" class="project-link" target="_blank">Voir le projet</a>
            <a href="URL_GITHUB" class="project-link" target="_blank">Code source</a>
        </div>
    </div>
</article>
```

### Étape 5: Personnaliser les couleurs

Dans `styles.css`, modifiez les variables CSS (lignes 2-18):

```css
:root {
    /* Couleur principale - Choisissez votre couleur de marque */
    --color-primary: #3b82f6;        /* Bleu par défaut */
    --color-primary-dark: #2563eb;   /* Version plus foncée */
    
    /* Couleur d'accent - Pour les détails */
    --color-accent: #06b6d4;         /* Cyan par défaut */
    
    /* Couleurs de texte */
    --color-text: #1e293b;           /* Texte principal */
    --color-text-light: #64748b;     /* Texte secondaire */
}
```

**Conseils pour choisir les couleurs:**
- Utilisez un générateur de palette comme [Coolors.co](https://coolors.co)
- Assurez-vous que le contraste est suffisant (accessibilité)
- Restez cohérent: 2-3 couleurs maximum

### Étape 6: Liens sociaux

Mettez à jour vos liens dans le footer:

```html
<div class="social-links">
    <a href="https://github.com/VOTRE_USERNAME" target="_blank" aria-label="GitHub">
        <!-- Icône GitHub -->
    </a>
    <a href="https://linkedin.com/in/VOTRE_PROFIL" target="_blank" aria-label="LinkedIn">
        <!-- Icône LinkedIn -->
    </a>
    <a href="mailto:votre.email@exemple.com" aria-label="Email">
        <!-- Icône Email -->
    </a>
</div>
```

---

## 📧 Configuration de l'envoi d'emails

Le formulaire de contact utilise **Web3Forms**, un service gratuit qui envoie les messages de contact directement à votre email.

### Pourquoi Web3Forms?
- ✅ Gratuit (1000 emails/mois)
- ✅ Pas de backend nécessaire
- ✅ Fonctionne sur Vercel
- ✅ Aucune configuration serveur
- ✅ Anti-spam intégré

### Configuration en 3 étapes

#### Étape 1: Créer un compte Web3Forms

1. Allez sur [web3forms.com](https://web3forms.com)
2. Cliquez sur "Create your Access Key"
3. Entrez votre email (celui où vous recevrez les messages)
4. Vérifiez votre email et confirmez
5. Copiez votre **Access Key** (ex: `abc123def-456g-789h-ijk012-lmn345opq678`)

#### Étape 2: Ajouter votre Access Key

Dans `index.html`, ligne 213, remplacez `VOTRE_CLE_WEB3FORMS_ICI` par votre clé:

```html
<input type="hidden" name="access_key" value="abc123def-456g-789h-ijk012-lmn345opq678">
```

#### Étape 3: Tester le formulaire

1. Ouvrez votre site dans un navigateur
2. Remplissez le formulaire de contact
3. Cliquez sur "Envoyer le message"
4. Vous devriez recevoir l'email dans quelques secondes!

### Options avancées (Optionnel)

Vous pouvez personnaliser le comportement dans `index.html`:

```html
<!-- Personnaliser le sujet de l'email -->
<input type="hidden" name="subject" value="Nouveau message depuis votre portfolio">

<!-- Redirection après envoi (optionnel) -->
<input type="hidden" name="redirect" value="https://votre-site.com/merci.html">

<!-- Champ CC pour recevoir une copie ailleurs -->
<input type="hidden" name="cc" value="autre.email@exemple.com">
```

### Alternatives à Web3Forms

Si vous préférez d'autres services:

**FormSpree** (Gratuit: 50 emails/mois)
1. Compte sur [formspree.io](https://formspree.io)
2. Créez un formulaire
3. Remplacez l'URL dans `script.js` ligne 32:
   ```javascript
   const response = await fetch("https://formspree.io/f/VOTRE_ID", {
   ```

**EmailJS** (Gratuit: 200 emails/mois)
- Plus de configuration mais plus de fonctionnalités
- Voir: [emailjs.com](https://www.emailjs.com)

**Netlify Forms** (Si vous hébergez sur Netlify)
- Ajoutez `data-netlify="true"` au formulaire
- Gratuit: 100 submissions/mois

---

## 🚀 Déploiement sur Vercel

### Méthode 1: Via le site Vercel (Recommandée pour débutants)

#### Préparation
1. Créez un compte sur [GitHub](https://github.com) si vous n'en avez pas
2. Créez un nouveau repository (dépôt) sur GitHub:
   - Cliquez sur "New repository"
   - Nommez-le "portfolio" ou "mon-portfolio"
   - Laissez-le public
   - Ne cochez pas "Add a README file"

#### Uploader votre code sur GitHub
1. Sur la page de votre nouveau repository, cliquez sur "uploading an existing file"
2. Glissez-déposez vos fichiers: `index.html`, `styles.css`, `script.js`
3. Cliquez sur "Commit changes"

#### Déployer sur Vercel
1. Allez sur [vercel.com](https://vercel.com)
2. Cliquez sur "Sign Up" et connectez-vous avec GitHub
3. Cliquez sur "Add New..." → "Project"
4. Sélectionnez votre repository "portfolio"
5. Cliquez sur "Deploy"
6. Attendez 30 secondes... **Votre site est en ligne!** 🎉

Vercel vous donne une URL du type: `votre-portfolio.vercel.app`

### Méthode 2: Via Git (Pour utilisateurs avancés)

```bash
# 1. Installer Git (si ce n'est pas déjà fait)
# Windows: Télécharger depuis git-scm.com
# Mac: git est préinstallé
# Linux: sudo apt install git

# 2. Initialiser un repository Git
git init
git add .
git commit -m "Premier commit - Portfolio"

# 3. Créer un repository sur GitHub et lier
git remote add origin https://github.com/VOTRE_USERNAME/portfolio.git
git branch -M main
git push -u origin main

# 4. Installer Vercel CLI
npm install -g vercel

# 5. Déployer
vercel
```

### Mise à jour de votre site

Chaque fois que vous modifiez votre code:

**Via GitHub:**
1. Uploadez les fichiers mis à jour sur GitHub
2. Vercel redéploie automatiquement!

**Via Git CLI:**
```bash
git add .
git commit -m "Description des changements"
git push
```

---

## 💪 Exercices pratiques

### Exercice 1: Changer les couleurs (Facile)
**Objectif:** Personnaliser la palette de couleurs

1. Choisissez 2-3 couleurs sur [Coolors.co](https://coolors.co)
2. Remplacez les valeurs dans `styles.css`:
   ```css
   --color-primary: #VOTRE_COULEUR;
   --color-accent: #VOTRE_COULEUR_2;
   ```
3. Testez dans le navigateur (F5 pour rafraîchir)

### Exercice 2: Ajouter une section "Expérience" (Moyen)
**Objectif:** Créer une nouvelle section

1. Dans `index.html`, ajoutez après la section "Compétences":
   ```html
   <section class="section" id="experience">
       <div class="container">
           <h2 class="section-title">Mon Expérience</h2>
           <!-- Ajoutez votre contenu ici -->
       </div>
   </section>
   ```
2. Ajoutez le lien dans la navigation
3. Stylez votre section dans `styles.css`

### Exercice 3: Personnaliser le message de confirmation (Facile)
**Objectif:** Modifier le message après envoi du formulaire

Dans `script.js`, ligne 36, changez le message de succès:
```javascript
formMessage.textContent = "Merci! Je vous répondrai dans les 24h 🚀"
```

### Exercice 4: Ajouter une animation de typing (Difficile)
**Objectif:** Animer le texte du titre

1. Ajoutez cette bibliothèque dans le `<head>` de `index.html`:
   ```html
   <script src="https://cdn.jsdelivr.net/npm/typed.js@2.0.12"></script>
   ```

2. Dans `script.js`, ajoutez à la fin:
   ```javascript
   const typed = new Typed('.hero-subtitle', {
       strings: ['Développeur Web', 'Designer UI/UX', 'Créateur de sites modernes'],
       typeSpeed: 50,
       backSpeed: 30,
       loop: true
   })
   ```

---

## 📖 Ressources supplémentaires

### Outils de développement
- **VS Code** - Éditeur de code: [code.visualstudio.com](https://code.visualstudio.com)
- **Live Server** - Extension VS Code pour prévisualiser en temps réel
- **Chrome DevTools** - Outils de débogage (F12 dans Chrome)

### Inspiration design
- [Dribbble](https://dribbble.com) - Designs de portfolios
- [Behance](https://behance.net) - Portfolios créatifs
- [awwwards.com](https://awwwards.com) - Sites primés

### Apprendre plus
- **HTML/CSS:**
  - [MDN Web Docs](https://developer.mozilla.org) - Documentation officielle
  - [CSS-Tricks](https://css-tricks.com) - Astuces et tutoriels
  
- **JavaScript:**
  - [JavaScript.info](https://javascript.info) - Tutoriel complet
  - [FreeCodeCamp](https://freecodecamp.org) - Cours gratuits

### Icons et images
- **Icônes gratuites:**
  - [Heroicons](https://heroicons.com)
  - [Font Awesome](https://fontawesome.com)
  - [Feather Icons](https://feathericons.com)

- **Images gratuites:**
  - [Unsplash](https://unsplash.com)
  - [Pexels](https://pexels.com)

### Polices de caractères
- [Google Fonts](https://fonts.google.com) - Polices gratuites
- [Font Pair](https://fontpair.co) - Combinaisons de polices

### Couleurs
- [Coolors.co](https://coolors.co) - Générateur de palettes
- [Color Hunt](https://colorhunt.co) - Palettes tendances
- [Adobe Color](https://color.adobe.com) - Roue chromatique

---

## 🎓 Checklist avant déploiement

- [ ] J'ai personnalisé toutes les informations (nom, email, etc.)
- [ ] J'ai configuré Web3Forms avec ma clé
- [ ] J'ai testé le formulaire de contact
- [ ] J'ai ajouté mes vrais projets
- [ ] J'ai mis à jour les liens sociaux
- [ ] J'ai testé sur mobile (responsive)
- [ ] J'ai vérifié qu'il n'y a pas de fautes d'orthographe
- [ ] Les liens fonctionnent tous
- [ ] Les images se chargent correctement
- [ ] J'ai testé dans différents navigateurs
- [ ] J'ai ajouté un favicon (icône du site)

---

## ❓ FAQ

**Q: Le formulaire ne m'envoie pas d'emails**
A: Vérifiez que:
- Vous avez bien remplacé `VOTRE_CLE_WEB3FORMS_ICI` par votre vraie clé
- Vous avez confirmé votre email sur Web3Forms
- Vous testez sur un site déployé (pas en local avec file://)

**Q: Mon site ne s'affiche pas correctement sur mobile**
A: Vérifiez que cette ligne est dans votre `<head>`:
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

**Q: Comment ajouter un favicon?**
A: Ajoutez dans le `<head>`:
```html
<link rel="icon" type="image/png" href="chemin/vers/favicon.png">
```

**Q: Comment obtenir un nom de domaine personnalisé?**
A: Dans Vercel:
1. Allez dans Settings → Domains
2. Achetez un domaine ou connectez-en un existant

**Q: Puis-je ajouter des animations plus complexes?**
A: Oui! Regardez des bibliothèques comme:
- [AOS](https://michalsnik.github.io/aos/) - Animate On Scroll
- [GSAP](https://greensock.com/gsap/) - Animations avancées

**Q: Web3Forms est-il vraiment gratuit?**
A: Oui! Le plan gratuit offre 1000 emails/mois, largement suffisant pour un portfolio.

---

## 🆘 Besoin d'aide?

Si vous rencontrez des problèmes:
1. Vérifiez la console du navigateur (F12)
2. Lisez les messages d'erreur
3. Cherchez sur [Stack Overflow](https://stackoverflow.com)
4. Demandez à votre formateur

---

## 🎉 Félicitations!

Vous avez maintenant un portfolio professionnel en ligne avec un formulaire de contact fonctionnel!

**Prochaines étapes:**
1. Partagez votre portfolio sur LinkedIn
2. Ajoutez-le à votre CV
3. Continuez à le mettre à jour avec vos nouveaux projets
4. Demandez des retours à vos pairs
5. Suivez les statistiques dans votre dashboard Vercel

**Bonne chance dans votre parcours de développeur! 🚀**

---

*Ce guide a été créé pour aider les étudiants à créer leur premier portfolio professionnel.*
