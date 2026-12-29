# Int3rnxl Plugin

Launcher Windows écrit avec Electron. Il permet de lancer l'installateur du
Sampler, du Shaper ou l'installateur groupé des deux plugins. Les assistants
Inno Setup existants affichent leur propre interface et demandent les droits
Windows nécessaires.

## Utilisation

Lance `release-v1.0.3\Int3rnxl-Plugin-Launcher-1.0.3.exe`, puis choisis le ou les
plugins à installer. L'application indique aussi si les bundles VST3 sont déjà
présents dans le dossier commun de Windows.

## Développement

Prérequis : Node.js 22+ et npm.

```powershell
npm install
npm start
```

Pour créer l'application portable Windows x64 :

```powershell
npm run dist:win
```

Le binaire est généré dans `release-v1.0.3`. Les trois installateurs utilisés par le
launcher sont embarqués dans `assets\installers`. Après une mise à jour de l'un
des installateurs, remplace le fichier correspondant dans ce dossier avant de
reconstruire le launcher.
