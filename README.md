# 🎯 Flow YAML Visual Editor

Extension VSCode pour éditer visuellement des fichiers `.flow.yaml` avec des diagrammes Mermaid interactifs.

## ✨ Fonctionnalités

- ✅ **Éditeur visuel** pour fichiers `.flow.yaml`
- ✅ **Synchronisation bidirectionnelle** : Visuel ↔ YAML
- ✅ **Diagrammes Mermaid** interactifs
- ✅ **Drag & Drop** pour réorganiser
- ✅ **Export PNG/SVG**
- ✅ **Format YAML simple** compatible avec l'IA

## 🚀 Installation

1. **Installer les dépendances :**
   ```bash
   npm install
   ```

2. **Compiler l'extension :**
   ```bash
   npm run compile
   ```

3. **Tester l'extension :**
   - Appuyez sur `F5` dans VSCode
   - Une nouvelle fenêtre VSCode s'ouvre
   - Ouvrez le fichier `example.flow.yaml`
   - L'éditeur visuel se lance automatiquement !

## 📝 Format YAML

```yaml
name: "Mon Flow"
description: "Description du processus"
steps:
  - id: "start"
    type: "start"
    title: "Début"
    next: ["step2"]
    
  - id: "step2"
    type: "action"
    title: "Action"
    description: "Description détaillée"
    next: ["end"]
    
  - id: "end"
    type: "end"
    title: "Fin"
```

## 🎨 Types d'Étapes

- **start** : Point de départ (forme ronde)
- **action** : Action/tâche (rectangle)
- **condition** : Décision (losange)
- **end** : Point final (rectangle double)

## 🔧 Utilisation

1. **Créer un fichier** `.flow.yaml`
2. **Double-cliquer** pour ouvrir l'éditeur visuel
3. **Ajouter des étapes** avec la barre d'outils
4. **Cliquer sur une étape** pour la modifier
5. **Modifications automatiquement sauvées** dans le YAML

## 📦 Publication

Pour publier l'extension :

```bash
npm install -g vsce
vsce package
vsce publish
```

## 🎯 Cas d'Usage Parfaits

- **Workflows métier**
- **Processus de validation**
- **Flows d'authentification**
- **Diagrammes de décision**
- **Documentation interactive**

L'IA peut lire et comprendre parfaitement le format YAML pour maintenir le contexte !















# vscode-extension
