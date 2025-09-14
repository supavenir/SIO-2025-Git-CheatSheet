## 🤝 Collaboration : Fork, Pull Request et Résolution de conflits

---

### 🔁 1. Forker un projet GitHub

Le fork est une copie d’un dépôt GitHub dans ton propre compte. Il te permet de travailler librement sur un projet open-source ou collaboratif.

#### Étapes :
1. Va sur le dépôt original (ex. : https://github.com/...)
2. Clique sur **Fork**
3. Une copie du projet est créée dans ton compte GitHub

---

### 📥 2. Cloner ton fork en local

```bash
git clone https://github.com/...
cd SIO-2025-Git-CheatSheet
```

### 🌳 3. Créer une nouvelle branche de travail

Travailler dans une branche permet d’éviter les conflits avec la branche main.

```bash
git checkout -b ajout-collaboration
```

### ✍️ 4. Faire des modifications

Modifie les fichiers nécessaires, par exemple le `README.md`, puis enregistre les changements :

```bash
git add README.md
git commit -m "Ajout de la section sur la collaboration"
```

### 🚀 5. Pousser les modifications vers ton fork

```bash
git push origin ajout-collaboration
```

### 📬 6. Créer une Pull Request (PR)

1. Va sur ton fork sur GitHub
2. Clique sur "**Compare & pull request**"
3. Vérifie que tu proposes les changements de ta branche vers le dépôt original
4. Rédige un titre et une description claire
5. Clique sur "**Create pull request**"

### ⚔️ 7. Résolution de conflits

Un conflit apparaît quand deux personnes modifient les mêmes lignes d’un fichier.
Exemple de conflit :

```
<<<<<<< HEAD
Version A
=======
Version B
>>>>>>> main
```

1. Étapes pour résoudre :
2. Ouvre le fichier concerné
3. Garde uniquement le code souhaité
4. Supprime les délimiteurs <<<<<<<, =======, >>>>>>>
5. Puis :

```
git add nom_du_fichier_conflit
git commit -m "Résolution de conflit"
git push origin ajout-collaboration
```

### ✅ Les Bonnes pratiques

Utilise une branche par fonctionnalité (*ajout-collaboration, fix-bug-titre, etc.*)
Fais des commits clairs et fréquents
Donne un titre et une description explicites à ta PR
Reste poli dans les commentaires de PR
N'hésite pas à synchroniser ton fork régulièrement avec l'original :
```
git remote add upstream https://github.com/...
git fetch upstream
git merge upstream/main
```
