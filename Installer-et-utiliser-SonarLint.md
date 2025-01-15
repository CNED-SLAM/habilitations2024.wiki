Sonarlint est un analyseur statique de code. Il permet de donner des conseils de corrections, lors de la saisie du code. C'est une extension qui s'installe dans la plupart des IDE, pour de nombreux langages.


<h1>1. Installer Sonarlint</h1>
Les procédures d'installation sont différentes d'un IDE à un autre. Voici deux procédures d'installation :

<h2>1A. Installer Sonarlint sous Eclipse</h2>
Allez sur le site officiel : <a href" https://www.sonarlint.org/"> https://www.sonarlint.org/</a><br>
Dans le menu du haut, cliquez sur "Install for Free" puis sur "Eclipse".<br>
Si une fenêtre s'ouvre demandant une adresse mail pour s'inscrire, cliquer directement sur "Install only".<br>
Si vous mettez la souris sur "Install" sans cliquer, vous verrez le message "Drag to Install". Effectivement, faites glisser "Install" dans Eclipse ouvert (pas dans le code mais par exemple dans la colonne des packages).<br>
L'installation se lance : acceptez les termes et finissez l'installation (c'est un peu long : surveillez la progression en bas).<br>
Vous devez ensuite relancer Eclipse.	

<h2>1B. Installer Sonarlint sous Visual Studio</h2>
Ouvrez un projet sous Visual Studio.<br>
Allez dans "Extensions > Gérer les extensions".<br>
Dans la nouvelle fenêtre, partie gauche, sélectionnez "Parcourir".<br>
Dans la zone "Rechercher", en haut à droite, tapez "sonarlint".<br>
Normalement, doit apparaître "SonarQube for Visual Studio 2022" (il contient sonarlint).<br>
Cliquez sur "Installer" et attendez la fin de l'installation (un message doit préciser que les modifications sont planifiées).<br>
Fermez Visual Studio : l'installeur va se lancer pour proposer d'installer SonarQube : cliquez sur "Modify".<br>
Attendez la fin de l'installation puis cliquez sur "Close".<br>
Ouvrez à nouveau le projet sous Visual Studio.<br>
<br>
Si pour une raison obscure, vous n'avez pas trouvé SonarLint ou si l'installation a échoué, voici un autre mode opératoire pour réaliser l'installation (à ne suivre que si le mode opératoire précédent n'a pas fonctionné) :<br>
Allez sur le site officiel : <a href" https://www.sonarlint.org/"> https://www.sonarlint.org/</a><br>
Dans le menu du haut, cliquez sur "Install for Free" puis sur "Visual Studio".<br>
cliquez sur "download".<br>
lancez le fichier téléchargé (attention, Visual Studio doit être fermé).<br>
au démarrage de l'installation, laissez "Visual Studio 2022" coché et installez jusqu'au bout.

<h2>1C. Installer Sonarlint sous NetBeans</h2>
Allez sur le site des plugins de NetBeans : <a href=" https://plugins.netbeans.apache.org/"> https://plugins.netbeans.apache.org/</a><br>
Dans la zone de recherche, tapez "sonarlint" puis cliquez sur Go.<br>
Cliquez sur "SonarLint for NetBeans".<br>
Dans la nouvelle page, plus bas, cliquez sur le lien vert contenant "NB" suivi du numéro de version de votre NetBeans : le fichier d'extension 'nbm' va être téléchargé.<br>
Ouvrez NetBeans.<br>
Allez dans le menu "Tools > Plugins".<br>
Onglet "Downloaded", cliquez sur "Add Plugins", allez chercher le fichier et cliquez sue Open.<br>
Le fichier apparait : cliquez sur Install et allez jusqu'au bout de l'installation.<br>
Relancez NetBeans.


<h1>2. Comprendre Sonarlint</h1>
Sornarlint va souligner (trait en forme de vague) les problèmes directement dans le code, et va lister les problèmes dans un onglet de la fenêtre du bas.<br>
<br>
Il y a globalement 2 types de problèmes recensés :<br>
les avertissements (warnings) : signalent qu'un code peut éventuellement poser problème (par exemple l'utilisation de "==" au lieu de "equals" pour comparer 2 objets).<br>
les messages : généralement pour signaler des manquements aux bonnes pratiques (camelCase non respecté en Java, PascalCase en C#, imports non utilisés, variables non utilisées…).<br>
<br>
Les IDE professionnels possèdent normalement déjà un analyseur statique de code intégré. L'installation d'un outil comme Sonarlint va permettre soit de repérer plus de problèmes, soit de se substituer à l'analyseur intégré. Dans tous les cas, il va apporter des informations détaillées sur l'origine du problème est les solutions proposées.<br>
<br>
<strong>Remarques :</strong><br>
SonarLint propose mais n'impose pas. Il se peut que certaines règles de codage internes à l'entreprise aillent à l'encontre de certaines propositions de Sonarlint. Il faut donc l'utiliser comme un outil d'aide pour rendre le code le plus propre possible, en accord avec le langage et l'IDE utilisés, tout en gardant la maîtrise des choix effectués.<br>
Sonarlint est un analyseur statique donc il n'est pas en mesure de détecter des erreurs liées à la logique du code, aux possibilités d'optimisation ni à l'utilisation des commentaires.


<h1>3. Utiliser Sonarlint</h1>

<h2>3A. Utiliser Sonarlint sous Eclipse</h2>
Sonarlint va souligner (en vague) le point de code qui pose problème. En plaçant la souris dessus, une petite fenêtre contextuelle va s'ouvrir contenant :
<ul>
<li>le logo Sonarlint (un cercle rouge contenant une vague).</li>
<li>un message explicatif du problème. </li>
<li>éventuellement un lien de proposition de correction. </li>
<li>un lien permettant d'avoir une explication plus détaillée et des solutions proposées. </li>
<li>un lien permettant de désactiver le repérage de ce type de problème. </li>
</ul>

<img src="https://github.com/user-attachments/assets/f356bede-12ee-4352-a9fa-eaf1ca935da2" alt="avertissement sur le =="/><br>

En cliquant sur le second lien "Open description of rule java", une description plus détaillée apparait dans la zone du bas (ou de droite), onglet "SonarLint Rule Description" avec un exemple de code incorrect et un exemple de solution :<br>

<img src="https://github.com/user-attachments/assets/ecc3d976-fa6e-41d8-9ed9-9b55adc406e4" alt="description de l'erreur et solution proposée" />

<br>
En plus des soulignements en vague dans le code, il est possible de retrouver la liste des problèmes détectés par Sonalint, dans la zone du bas, onglet "SonarLint On-The-Fly" (si l'onglet n'est pas ouvert, allez dans le menu "Window > Show View > Other > SonarLint > SonarLint On-The-Fly" puis "Open", et si la liste est vide, cliquez sur les 3 points verticaux, dans le coin haut droit de l'onglet et sélectionnez "Show > Show All") :<br><br>

<img src="https://github.com/user-attachments/assets/d9c1ba09-3ed9-4f3f-8c64-e90fb049b1e5" alt="liste des erreurs" />

<br>
Double-cliquer sur une des lignes permet de se positionner automatiquement sur la ligne de code correspondante.

<h2>3B. Utiliser Sonarlint sous Visual Studio</h2>
Visual Studio comporte déjà un analyseur statique de code assez poussé, directement visible dans le code (en soulignant le code concerné et en proposant des corrections), mais aussi accessible à partir du menu "Analyser".<br>
<br>
L'ajout de SonarLint permet d'ajouter une nouvelle analyse qui donne parfois des résultats complémentaires.<br>
<br>
En plus du code souligné directement dans la fenêtre de code, il est possible de retrouver la liste des problèmes dans la zone du bas, onglet "Liste d'erreurs". Vous pouvez afficher ou cacher les "Erreurs", "Avertissements" ou "Messages" en cliquant sur l'information correspondante, en haut de l'onglet.<br><br>

<img src="https://github.com/user-attachments/assets/f3a10c06-3b0c-4550-8f5e-a2185eaea040" alt="liste des erreurs" />

<br>
Chaque erreur commence par une icône précisant le type d'erreur (erreur, avertissement ou message), le code et la description.<br>
Les codes commencent :
<ul>
<li>soit par "IDE" (repérés par l'analyseur de code intégré dans Visual Studio). </li>
<li>soit par "S" (problèmes restants, repérés par SonarLint). </li>
</ul>
<br>
Le fait de cliquer sur le code va ouvrir une page Web donnant des explications détaillées et des conseils de corrections.

<h2>3C. Utiliser Sonarlint sous Netbeans</h2>
Dans l'onglet 'Projects', il suffit de faire un clic droit sur le dossier dont on veut analyse le contenu des fichiers, puis choisir "Tools > Analyze with Sonrlint".<br>
L'onglet du bas "Sonarlint Analyzer Windows" contient les mesages Sonarlint, regroupés en 3 catégories (critical, major, minor) qui peuvent être déroulés.<br>
Le principe est le même que pour les autres IDE : double cliquer sur une ligne permet d'accéder à la ligne concernée dans le code.