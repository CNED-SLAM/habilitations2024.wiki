Pour correctement gérer la maintenance de code déposé sur GitHub, à partir de Visual Studio, voici les étapes à suivre :


<h1>1. Forker un dépôt</h1><br>
Allez sur votre compte GitHub (si vous n'en avez pas, créez-en un).<br>
Dans l'url, copiez l'adresse du dépôt à récupérer :<br>
<a href="https://github.com/CNED-SLAM/habilitations2024"> https://github.com/CNED-SLAM/habilitations2024</a>
et validez pour aller sur ce dépôt.<br>
<br>
Dans la page du dépôt distant, cliquez sur "Fork" en haut à droite : vous devriez voir "Create a new fork" avec le login de votre compte GitHub, suivi de "/" et du nom du dépôt ("habilitations2024").<br>
Cloquez sur "Create fork".<br>
<br>
Vous êtes de retour dans votre page GitHub avec un dépôt créé à partir du dépôt qui a été "forké". D'ailleurs, sous le nom du dépôt, il y a marqué "forked from CNED-SLAM/habilitations2024".


<h1>2. Cloner le dépôt forké</h1><br>
Toujours sur GitHub, ouvrez le menu "Code" et cliquez sur l'icône à droite de l'adresse du dépôt, pour copier l'adresse, se terminant par ".git" (que vous aurez besoin de coller plus tard).<br>
<br>
Ouvrez Visual Studio.<br>
Choisissez "Cloner un dépôt".<br>
Dans la fenêtre "Cloner le dépôt", coller l'adresse du dépôt de votre compte (que vous aviez préalablement copié). Attention, ne vous trompez pas d'adresse : ce n'est pas le dépôt d'origine mais bien le dépôt sur votre propre compte GitHub. Choisissez un chemin pour copier le projet en local, puis cliquez sur "Cloner".


<h1>3. Créer le lien entre Visual Studio et GitHub</h1><br>
Allez dans le menu "Git > paramètres". Dans la fenêtre, à gauche, déroulez "Contrôle de code source", sélectionnez "Paramètres globaux Git" et vérifiez ou remplissez "Nom d'utilisateur", "email" avec vos informations par rapport à votre compte GitHub. Pour "Emplacement par défaut", mettez le dossier où vous avez copié le dossier cloné du projet. Faites OK.<br>
<br>
Allez dans le menu "Aide > A propos de Microsoft Visual Studio". Dans la fenêtre qui apparaît, cliquez sur le lien en haut à droite "Etat de la licence". Dans la nouvelle fenêtre, partie "Tous les comptes", si ce n'est pas votre compte Github qui apparait (celui utilisé pour le fork), cliquez sur "+Ajouter" pour sélectionner "Github". Il est possible que dans le navigateur, il vous soit proposé de sélectionner votre compte GitHub. <br>
Ensuite, vous devriez voir une page de demande d'autorisation de lier Visual Studio à GitHub : cliquez en bas sur "Authorize github". Vous devriez obtenir "Opération réussie !".<br>
Cette fois, dans Visual Studio, toujours dans la fenêtre d'état de la licence, au niveau de "Tous les comptes", vous devriez voir "GitHub" avec votre login et la mention "Actif". Vous pouvez cliquer sur Fermer.


<h1>4. Modifier l'application</h1><br>
Il est maintenant possible d'apporter les modifications et corrections à l'application. <br>
Dans l'onglet "Explorateur de solutions", ouvrez les fichiers à modifier et apporter les corrections voulues.<br>
Enregistrez et testez pour voir si les modifications apportées fonctionnent comme attendu.<br>
<br>
Pour enregistrer les modifications sur votre dépôt distant, dans la partie droite, onglet "Modifications Git" (si l'onglet n'apparait pas, menu "Affichage > Modifications Git"), mettez un commentaire pour le commit puis sélectionnez "Validez tout et poussez".<br>
Au bout de quelques instants, vous devriez avoir le message "Envoyé avec succès".<br>
Dans votre dépôt distant sur GitHub, contrôlez que le commit est bien enregistré.


<h1>5. Créer un pull request</h1><br>
Vous allez pouvoir maintenant informer le développeur responsable du code, de vos propositions de modifications, en lui envoyant une requête "Pull Request" (demande de tirage) mais pas à partir de Visual Studio. Voici la démarche.<br>
Toujours dans votre dépôt GitHub, cliquez sur le bouton du 'pull request' (normalement marqué "Contribute" avec 2 lignes verticales dont l'une avec une flèche courbée).<br>
Dans la petite fenêtre, vous devriez voir le nombre de nouveau commit (1) et le nom du dépôt d'origine.<br>
Cliquez sur "Open pull request".<br>
Vous êtes redirigé sur le dépôt d'origine. Mettez un titre et un commentaire plus détaillé pour expliquer les modifications apportées, puis cliquez sur "Create pull request".<br>
<br>
A partir de là, c'est au propriétaire du dépôt d'origine de décider ce qu'il fait de votre requête de tirage. <br>
Il peut par exemple vous envoyer un commentaire : vous le recevrez sur votre boite mail liée à votre dépôt GitHub, contenant le lien pour retourner sur le dépôt distant, voir le commentaire et éventuellement y répondre.<br>
Il peut aussi accepter ou refuser la demande.