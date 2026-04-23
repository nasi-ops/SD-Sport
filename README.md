# 🎯 Sports Schedule Manager

**Une application web moderne et gratuite de gestion d'emploi du temps sportif**

---

## 📸 Aperçu

```
┌─────────────────────────────────────────────┐
│  SportsDash                    🌓  + Ajouter│
├─────────────────────────────────────────────┤
│ Dashboard                                    │
│ ┌────────────┐ ┌────────────┐ ┌────────────┤
│ │ Séances    │ │ Durée (h)  │ │ Sports     │
│ │ ce mois    │ │            │ │            │
│ │ 12         │ │ 18.5       │ │ 5          │
│ └────────────┘ └────────────┘ └────────────┘
│                                             │
│ Prochaines séances                         │
│ ┌──────────────────────────────────────────┤
│ │ Musculation - 15 mai, 18:30 - 19:30    │
│ │ Natation - 17 mai, 10:00 - 11:00       │
│ │ Running - 18 mai, 07:00 - 08:00        │
│ └──────────────────────────────────────────┘
└─────────────────────────────────────────────┘
```

---

## ✨ Fonctionnalités

### 🎯 Gestion Complète des Activités
- ✅ Créer/éditer/supprimer des sports
- ✅ Personnaliser avec des couleurs uniques
- ✅ Ajouter des descriptions

### 📅 Gestion de l'Emploi du Temps
- ✅ Créer des séances d'entraînement
- ✅ Définir date, heure début/fin, lieu, notes
- ✅ Modifier ou supprimer des séances

### 📊 Dashboard Intuitif
- ✅ Statistiques mensuelles (séances, durée, sports)
- ✅ Liste des 5 prochaines séances
- ✅ Accès rapide aux informations clés

### 📆 Calendrier Interactif
- ✅ Vue mensuelle complète
- ✅ Mise en évidence des jours avec séances
- ✅ Navigation mois précédent/suivant
- ✅ Code couleur par activité

### 🔍 Recherche et Filtrage
- ✅ Recherche par sport, lieu, date
- ✅ Filtrage par activité
- ✅ Liste triée par date

### 🌓 Thème Clair/Sombre
- ✅ Toggle avec 1 clic
- ✅ Thème automatique selon le système
- ✅ Sauvegarde de la préférence

### 💾 Persistance des Données
- ✅ LocalStorage (données restent après rechargement)
- ✅ Export/Import en JSON
- ✅ Pas de compte requis

### 🎨 Design Moderne
- ✅ Interface responsive (mobile, tablette, desktop)
- ✅ 20+ icônes (Lucide React)
- ✅ Animations fluides
- ✅ Palette de couleurs épurée

---

## 🚀 Déploiement Rapide

### Option 1 : Déployer en 30 secondes (Drag & Drop)

```bash
1. Télécharge sports-schedule-manager.html
2. Va sur https://pages.cloudflare.com
3. Connecte-toi
4. "Upload assets"
5. Glisse le fichier
6. C'est live ! 🎉
```

### Option 2 : Avec GitHub (Auto-deployment)

```bash
1. Crée un repo GitHub public
2. Ajoute sports-schedule-manager.html
3. Va sur Cloudflare Pages
4. "Connect to Git"
5. Sélectionne ton repo
6. Auto-déploiement à chaque push
```

👉 **Voir le guide complet** : `DEPLOIEMENT_CLOUDFLARE.md`

---

## 💻 Utilisation Locale

### Ouvrir le fichier
```bash
# Simplement double-cliquer sur sports-schedule-manager.html
# Ou ouvrir avec ton navigateur préféré
```

Aucune installation nécessaire ! C'est une application autonome.

---

## 📱 Responsive Design

✅ **Desktop** (1440px+)
- Sidebar pleine largeur
- Grille 4 colonnes
- Vue optimale

✅ **Tablette** (768px - 1440px)
- Sidebar compacte
- Grille 2 colonnes
- Interface fluide

✅ **Mobile** (< 768px)
- Sidebar minimaliste (icônes seules)
- Grille single colonne
- Touch-friendly

---

## 🎨 Personnalisation

### Couleurs Disponibles
Voici les 10 couleurs de sport prédéfinies :

| Couleur | Code | Exemple |
|---------|------|---------|
| 🔴 Rouge | `#FF6B6B` | Musculation |
| 🟢 Teal | `#4ECDC4` | Natation |
| 🔵 Bleu | `#45B7D1` | Running |
| 🧡 Orange | `#FFA07A` | Cyclisme |
| 💚 Vert Menthe | `#98D8C8` | Yoga |
| 💛 Jaune | `#F7DC6F` | Tennis |
| 💜 Violet | `#BB8FCE` | Boxe |
| 💙 Bleu Ciel | `#85C1E2` | Escalade |
| 🟠 Orange Clair | `#F8B88B` | Danse |
| 🔷 Bleu Clair | `#A9CCE3` | Randonnée |

### Ajouter des Couleurs
Édite le fichier `sports-schedule-manager.html` :
```javascript
const colors = [
    '#FF6B6B',
    '#4ECDC4',
    '#45B7D1',
    '#FFA07A',
    // Ajoute tes couleurs ici
    '#YOUR_COLOR_HEX'
];
```

---

## 📊 Structure des Données

### Format Sport
```json
{
    "id": "id_1234567890_abc123",
    "name": "Musculation",
    "description": "Entraînement en salle",
    "color": "#FF6B6B"
}
```

### Format Séance
```json
{
    "id": "id_1234567890_def456",
    "activityId": "id_1234567890_abc123",
    "date": "2024-05-15",
    "startTime": "18:30",
    "endTime": "19:30",
    "location": "Salle de sport XYZ",
    "notes": "Focus jambes"
}
```

### Export/Import
L'app exporte en JSON facilement exploitable :
```bash
1. Paramètres → Télécharger (JSON)
2. Sauvegarde complète de tes données
3. Réimporte dans une autre instance
```

---

## 🛠️ Technologies Utilisées

| Tech | Usage |
|------|-------|
| **HTML5** | Structure |
| **CSS3** | Styling responsive |
| **Vanilla JavaScript** | Logique (0 dépendance JS) |
| **Lucide Icons** | 20+ icônes SVG via CDN |
| **LocalStorage API** | Persistance données |
| **Cloudflare Pages** | Hébergement gratuit |

**Avantages** :
- ⚡ Très rapide (< 100KB)
- 🔒 Sécurisé (données locales)
- 🌍 Works offline après 1er load
- 📦 Fichier unique
- ♻️ Pas de mise à jour/serveur

---

## 🎯 Cas d'Usage

### 👤 Pour un Sportif Individuel
```
- Suivi de tes entraînements
- Planification mensuelle
- Statistiques personnelles
- Partage d'emploi du temps avec coach
```

### 👥 Pour un Coach/Entraîneur
```
- Planification des séances équipe
- Gestion des horaires
- Statistiques d'utilisation
- Export pour rapports
```

### 🏋️ Pour une Salle de Sport
```
- Calendrier des cours collectifs
- Gestion des créneaux
- Planification saisonnière
- Accès public/interne
```

---

## 📈 Statistiques

L'app calcule automatiquement :

- **Séances ce mois** : Total des séances du mois courant
- **Durée totale (h)** : Sum des durées de toutes les séances
- **Sports** : Nombre de types d'activités
- **Prochaine séance** : Date de la prochaine activité

---

## 🔒 Confidentialité & Sécurité

✅ **Aucune transmission de données** :
- Les données restent dans le navigateur
- Pas de serveur backend
- Pas de compte utilisateur
- Pas de tracking/analytics

✅ **HTTPS par défaut** :
- Cloudflare fournit HTTPS gratuit
- Protocole sécurisé automatique

✅ **Contrôle complet** :
- Tu es propriétaire de tes données
- Export possible à tout moment
- Suppression facile

---

## ⌨️ Raccourcis

| Action | Raccourci |
|--------|-----------|
| Ajouter une séance | Bouton `+` bleu |
| Rechercher | Zone recherche (page Séances) |
| Changer de thème | Bouton `Thème` en haut |
| Exporter | Paramètres → Télécharger |
| Supprimer une séance | Icône poubelle à droite |

---

## 🐛 Signaler un Bug

Si tu trouves un bug :

1. Ouvre la **console** (F12)
2. Note le message d'erreur
3. Essaie de reproduire le problème
4. Note les étapes

**Problèmes courants** :
- Données qui ne persistent pas → Vérifier localStorage (F12 → Storage)
- Styles qui ne s'appliquent pas → Hard refresh (Ctrl+Shift+R)
- Navigateur ancien → Utiliser Chrome/Firefox/Edge récent

---

## 🤝 Améliorations Futures

Fonctionnalités possibles :
- 📱 App mobile native (React Native)
- ☁️ Sync en cloud (Firebase)
- 📊 Graphiques avancés (Chart.js)
- 👥 Partage/collaboration
- 🔔 Notifications (push)
- 🌍 Internationalisation
- 📤 Export PDF/Excel
- 🎯 Goals & challenges

---

## 📄 Licence

**Libre d'utilisation** - Code fourni gratuitement  
Utilise-le, modifie-le, partage-le comme tu veux ! 

---

## 📞 Support

Besoin d'aide ?

1. **Consulte le README** (ce fichier)
2. **Guide de déploiement** : `DEPLOIEMENT_CLOUDFLARE.md`
3. **Essaie de hard refresh** : Ctrl+Shift+R
4. **Vérифie la console** : F12 → Console

---

## 🎓 Apprentissage

C'est un super projet pour apprendre :
- ✅ HTML/CSS/JavaScript
- ✅ LocalStorage API
- ✅ Responsive design
- ✅ DOM manipulation
- ✅ Gestion d'état
- ✅ Déploiement web

**Code lisible et commenté** pour les débutants !

---

## 🙏 Merci !

Merci d'utiliser Sports Schedule Manager ! 

Si tu aimes l'app, partage-la avec tes amis et famille ! 🚀

---

**Créée avec ❤️ pour les sportifs du monde entier**

Dernière mise à jour : Mai 2024  
Version : 1.0.0
