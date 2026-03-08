66nord-clone

Clone d’un site de voyages d’aventure inspiré de 66° Nord, construit avec React, Tailwind CSS et Vite.

Prérequis

Node.js v18 ou supérieur

npm (inclus avec Node.js)

Installation

Installer les dépendances :

npm install
Lancer le projet en développement

Vérifiez que le fichier vite.config.js existe à la racine et contient :

import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  server: {
    port: 3000,
    open: true
  }
});

Lancer le serveur de développement :

npm run dev

Ouvrir le navigateur sur :

http://localhost:3000

Le site se recharge automatiquement à chaque modification de fichier.

Build pour la production

Générer les fichiers optimisés :

npm run build

Prévisualiser le build :

npm run preview
Technologies utilisées

React 18

Tailwind CSS 3

Vite 5