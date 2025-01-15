<h1>Ajouter l'extension</h1><br>
Lancer Visual Studio et ouvrir le projet.<br>
Menu Extensions > Gérer les extensions<br>
Aller dans "Parcourir", taper dans la recherche "Installer" pour trouver "Microsoft Visual Studio Installer Projects 2022".<br>
Cliquer sur Installer.<br>
Fermer VS pour terminer l'installation.<br>
<br>
L'outil d'installation va se lancer précisant le composant qui va être installé : cliquer sur Modify.<br>
Laisser l'installation se faire puis cliquer sur Close.<br>
Relancer Visual Studio et ouvrir à nouveau le projet.


<h1>Créer le projet Setup</h1><br>
Dans "Explorateur de solutions", clic droit sur la solution > Ajouter > Nouveau projet.<br>
Dans la zone de recherche, taper "Setup Wizard" et sélectionner "Setup Wizard - create a Windows Installer project with the aid of a wizard". <br>
Cliquer sur Suivant.<br>
<br>
Au niveau du nom, donner le nom de votre choix (le reste de ce mode opératoire a été fait avec le nom "Habilitations2024Installeur" car il est préférable de donner un nom plus parlant, contenant le nom du projet, car ce nom sera celui qui apparait lors de l'installation de l'application) puis cliquer sur Créer.<br>
<br>
La fenêtre "Welcome to the setup project wizard" apparait : cliquer sur Suivant.<br>
Dans la fenêtre "Choos a project type", sélectionner "Create un setup for a Windows application" puis Suivant.<br>
Dans la fenêtre "Choose project outputs to include", cocher "Sortie principale from…" puis Suivant.<br>
Dans la fenêtre "Choose files to include", cliquer directement sur Suivant.<br>
Dernière fenêtre, cliquer sur Terminer.<br>
<br>
Au bout d'un moment, le projet "Habilitations2024Installeur" est ajouté à la solution.


<h1>Ajouter une icône pour le projet</h1><br>
En dehors de Visual Studio, créer un fichier image de 128x128 contenant une image représentative de l'application (qui servira d'icône).<br>
Convertir cette image en ".ico" (il existe des sites de conversion gratuite).<br>
<br>
Dans Visual Studio, si l'onglet "File System (Habilitations2024Installeur)" ne s'est pas ouvert au milieu, dans "Explorateur de solutions", clic droit sur le projet "Habilitations2024Installeur" > View > Système de fichiers.<br>
<br>
Dans l'onglet "File System (Habilitations2024Installeur)", clic droit sur "Application Folder" > Add > Fichier.<br>
Sélectionner le fichier contenant l'icône : il va être ajouté à droite (contenu du dossier "Application Folder") et aussi dans "Explorateur de solutions".<br>
<br>
Toujours dans l'onglet "File System", sélectionner "Application Folder".<br>
Dans la partie droite faire un <strong>clic droit sur "Sortie principale from…"</strong> et sélectionner "Create Shortcut to Sortie principale from…" ("Shortcut to Sortie principale from …" a été ajouté et dans "Explorateur de solutions", projet "Habilitations2024Installeur", "Sortie principale from … (Active)" a été ajouté).<br>
Toujours dans la partie droite de "File System", dossier "Application Folder", faire un clic droit sur le raccourci "Shortcut to Sortie principale from …" > renommer et donner juste le nom de l'application.<br>
<br>
Une fois renommé, déplacer le raccourci (drag and drop) dans le dossier "User's desktop" (à gauche).<br>
Clic gauche sur le dossier "User's Desktop" pour le sélectionner : normalement il contient le précédent raccourci.<br>
Clic sur le raccourci pour voir ses propriétés (dans l'onglet des propriétés). Si vous ne les voyez pas, clic droit sur le racourci > fenêtre propriétés.<br>
Sélectionner la propriété "Icon", cliquer sur la petite flèche > browse.<br>
Dans la nouvelle fenêtre, cliquer sur Browse. <br>
Une fenêtre s'ouvre, double cliquer sur "Application folder", sélectionner le fichier ico puis OK.<br>
Le dessin de l'icône apparait dans la fenêtre précédente : le sélectionner puis OK.<br>
<br>
De retour dans "Application Folder", refaire les mêmes manipulations pour créer le shortcut mais cette fois pour le mettre dans "User's Program Menu" (repartir de l'étape du clic droit sur "Sortie principale from…", mis en gras plus haut, pour sélectionner "Create Shortcut …").


<h1>Générer l'installeur</h1><br>
Dans "Explorateur de solutions", clic sur le projet "Habilitations2024Installeur" (pour le sélectionner) et, dans la partie "Propriétés" (comme pour les propriétés d'objets graphiques), changer Author (mettre votre nom) et Manufacturer (mettre le nom de l'application : c'est le nom qui sera utilisé pour créer le dossier lors de l'installation de l'application).<br>
<br>
Menu "Générer > Gestionnaire de configuration".<br>
"Configuration de la solution active" : sélectionner "Debug" et dans le tableau, cocher toutes les cases "Générer".<br>
"Configuration de la solution active" : sélectionner "Release" et dans le tableau, cocher toutes les cases "Générer".<br>
Cliquer sur Fermer.<br>
<br>
Dans "Explorateur de solutions", clic droit sur la solution > générer la solution (attendre la fin : icône de génération tout en bas).


<h1>Exécuter l'installeur pour installer l'application</h1><br>
Dans "Explorateur de solutions", clic droit sur le projet "Habilitations2024Installeur" > Ouvrir le dossier dans l'Explorateur de fichiers.<br>
<br>
Aller dans le dossier "release".<br>
Il contient 2 fichiers : "setup.exe" et "Habilitations2024Installeur.msi". <br>
<br>
Le fichier "Habilitations2024Installeur.msi" est un installeur indépendant : il contient tous les fichiers nécessaires pour faire tourner l'application (excepté bien sûr la BDD). Il est donc possible de donner juste ce fichier.<br>
<br>
Pour tester, copier ce fichier à un autre endroit du disque (en dehors du projet).<br>
Double cliquer sur ce fichier : la fenêtre "Bienvenue dans l'Assistant Installation de Setup" s'ouvre. Cliquez sur "Suivant".<br>
Garder le dossier proposé, sélectionner "Tout le monde" puis cliquer sur Suivant.<br>
Confirmer en cliquant à nouveau sur Suivant.<br>
A la fin de l'installation, cliquer sur "Fermer".<br>
<br>
Normalement :<br>
- un raccourci a été ajouté sur le bureau et dans le menu Démarrer.<br>
- dans le dossier "Program Files (x86)", un dossier du nom du projet a été ajouté, contenant le dossier "Habilitations2024Installeur" qui lui-même contient une liste de fichiers.


<h1>Tester l'application</h1><br>
Double cliquer sur le raccourci sur le bureau (ou dans le menu) pour lancer l'application et la tester (donc sans avoir à passer par Visual Studio).