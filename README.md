# GAZ - Extraction Commande

Outil web pour extraire des numéros d'articles et quantités depuis une capture d'écran, et télécharger un fichier Excel.

---

## Déploiement sur Vercel (5 minutes)

### Étape 1 — Mettre les fichiers sur GitHub

1. Allez sur **github.com** et connectez-vous
2. Cliquez sur le **+** en haut à droite → **New repository**
3. Nom : `commande-gaz` → cliquez **Create repository**
4. Sur la page suivante, cliquez **"uploading an existing file"**
5. Glissez-déposez **tous les fichiers** de ce dossier (en respectant la structure)
6. Cliquez **Commit changes**

### Étape 2 — Déployer sur Vercel

1. Allez sur **vercel.com** et connectez-vous avec GitHub
2. Cliquez **"Add New Project"**
3. Sélectionnez votre repository `commande-gaz`
4. Cliquez **Deploy** (sans rien changer)

### Étape 3 — Ajouter la clé API

1. Dans votre projet Vercel, allez dans **Settings → Environment Variables**
2. Ajoutez :
   - **Name** : `ANTHROPIC_API_KEY`
   - **Value** : votre clé API (sk-ant-...)
3. Cliquez **Save**
4. Allez dans **Deployments** → cliquez les **3 points** → **Redeploy**

### Votre lien est prêt !

Vercel vous donne une URL du type `https://commande-gaz-xxxx.vercel.app`
Partagez ce lien — tout le monde peut l'utiliser sans clé API.

---

## Structure des fichiers

```
commande-gaz/
├── api/
│   └── analyze.js      ← Serveur (cache la clé API)
├── public/
│   └── index.html      ← Interface utilisateur
└── vercel.json         ← Configuration
```
