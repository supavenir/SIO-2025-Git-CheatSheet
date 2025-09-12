# SIO-2025-Git-CheatSheet

# Installation et Configuration de Git

Ce guide explique comment installer et configurer **Git**, un outil indispensable pour le suivie de versions et la colaboration sur des projets de développement.

---

## 📥 Installation

### Windows
1. Télécharger l’installateur depuis [git-scm.com](https://git-scm.com/).
2. Lancer le fichier `.exe` et suivre les étape par défault.
3. Vérifier l’installation :
   ```bash
   git --version
  ```

## ⚙️ Configuration initiale

Configurer votre identité (necessaire pour les commits) :

```
git config --global user.name "Votre Nom"
git config --global user.email "votre.email@example.com"
```

Configurer l’éditeur par défault (exemple avec VS Code) :

```
git config --global core.editor "code --wait"
```

Activer les couleurs dans la console :

```
git config --global color.ui auto
```

## 📖 Ressources utiles

- Documentation officiel : https://git-scm.com/doc
- Tutoriel interactif : https://learngitbranching.js.org/
