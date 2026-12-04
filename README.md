# Planning — installateurs

Ce dépôt ne contient que les installateurs Windows de **Planning**, l’application de planification de projets en phases et en tâches. Ils sont publiés automatiquement à chaque nouvelle version.

## Installer

1. Ouvrez la [dernière version](https://github.com/pierreadmcri/PlanningTool-releases/releases/latest).
2. Téléchargez `Planning_<version>_x64-setup.exe` et lancez-le. L’installation se fait pour l’utilisateur courant, sans droits administrateur.
3. Si Windows SmartScreen affiche un avertissement, cliquez sur « Informations complémentaires », puis sur « Exécuter quand même » (l’application n’est pas signée avec un certificat Windows).

Ensuite, l’application se met à jour toute seule : au démarrage, elle propose les nouvelles versions publiées ici. Chaque mise à jour est signée, et l’application refuse un installateur dont la signature ne correspond pas.

Les données restent sur l’ordinateur, dans `%LOCALAPPDATA%\PlanningTool`.
