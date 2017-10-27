# Installation d'un environement de travail pour Windows

# 1- MongoDB 
Suivre le tuto à la lettre : https://projetsdiy.fr/mongodb-partie1-installation-windows-macos-raspberrypi/

# 2- NodeJs
Suivre le tuto d'OpenClassroom : https://openclassrooms.com/courses/des-applications-ultra-rapides-avec-node-js/installer-node-js

# 3- Environnement de travail
- Ouvrir la cmd puis se deplacer jusqu'au dossier du projet.
- Ecrire "npm install"
- "npm install --save -dev mocha"
- "npm install sinon"
- Express : "npm install -g --save express-generator"

# Paramétrage des fichiers de configuration
# site_map.json
- Event : change le nom de la page (afficher sur l'onglet) et le titre le la page (change le header)
- Cam : si "OFF" cache le lecteur QRcode. Si il y a autre chose que "OFF" il affiche la cam
# config.json
Mettre entre "" le nom du profil puis après les ':' écrire entre "" en premier le profil puis ajouter une ',' et enfin la liste de toous les metiers liés au profil, séparer par une virgule. Pour terminer la ligne il faut mettre une virgule sauf si c'est la derniere ligne.

