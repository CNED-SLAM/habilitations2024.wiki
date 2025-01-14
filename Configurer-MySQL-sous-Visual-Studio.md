<strong>Important :<br>
Ce guide est adapté à Visual Studio Entreprise 2022.</strong><br>
<br>
Pour pouvoir faire le test, vous devez avoir une base de données créée sous MySQL. Si ce n'est pas le cas, créez rapidement une petite base de données 'test' contenant la table 'personne' avec au moins le champ 'nom' de type varchar et remplissez quelques lignes (quelques noms). <br>
Bien sûr WampServer doit être lancé pour réaliser la suite des manipulations.<br><br>

Ouvrez Visual Studio et créez un nouveau projet de type application de bureau "Application Windows Forms (.NET Framework)" en contrôlant bien que l'infrastructure est ".NET Framework 4.8".<br><br>

Le but est de configurer Visual Studio pour qu’il se connecte à une base MySQL.


<h1>1. Installer le connecteur pour MySQL</h1>
Allez sur le site : <a href="https://dev.mysql.com/downloads/connector/net/">https://dev.mysql.com/downloads/connector/net/</a><br>
Sur la page, choisissez "Microsoft Windows" (Windows MSI Installer) et cliquez sur Download.<br>
A la page suivante, ne cliquez pas n'importe où : cliquez sur le lien "No thanks, juste start my download".<br>
 Au moment de l'écriture de ce guide, c'est la version 9.1.0 qui était proposée Prenez la plus récente mais si par la suite, vous rencontrez des difficultés, alors revenez sur cette page, allez dans l'onglet Archives et prenez la version 9.1.0.<br>
Une fois le logiciel récupérez, installez-le.<br>


<h1>2. Configurer le projet pour exploiter la connexion</h1>
Pour exploiter une connexion dans un projet, voici la démarche à suivre :<br>
Dans l'explorateur de solutions (à droite), faites un clic droit sur le nom du projet > Ajouter > Référence.<br>
A gauche, cliquez sur "Parcourir". En bas, cliquez sur le bouton "Parcourir", allez dans le dossier "C:\Program Files (x86)\MySQL\MySQL Connector NET 9.1" (ou un numéro différent suivant la version téléchargée), sélectionnez le fichier MySql.Data.dll et cliquez sur "Ajouter".<br>
De retour dans la fenêtre précédente, cochez "MySql.Data.dll" qui s'est ajotué, puis cliquez sur OK.


<h1>3. Faire un test dans une application</h1>
Pour simplifier le test, tout va être mis dans le code du formulaire, ce qui en réalité est totalement à proscrire. <br>
Vous verrez plus tard comment coder proprement une application qui se connecte à une BDD.<br>
<br>
Dans la fenêtre, ajoutez un objet graphique de type ListBox (si vous ne voyez pas la boite à outils, affichez-là en passant par le menu "Affichage").<br>
A cette liste, donnez le nom (name) : lstValeurs<br>
<br>
Le but est de remplir cette liste, dès le chargement de la fenêtre, avec des valeurs provenant de la BDD.<br>
Pour que le remplissage se fasse dès le chargement, double-cliquez n'importe où dans la fenêtre (excepté sur la liste) pour générer automatiquement la méthode événementielle "Form1_Load".<br>
<br>
Avant de remplir cette fonction, ajoutez tout en haut le 'using' suivant :
<pre><code>using MySql.Data.MySqlClient;
</code></pre>
On va partir du principe que la BDD que vous exploitez s'appelle 'test', qu'elle contient une table 'personne' qui contient, entre autres, le champ 'nom'. <br>
Voici le code à ajouter dans 'Form1_Load', qu'il faudra adapter suivant le nom de votre BDD, de la table et du champ à récupérer (ce qu'il faut éventuellement modifier est en gras) :

<pre><code>// Chaîne de connexion à la base de données<br>
string connectionString = "Server=localhost;Database=test;User Id=root;Password=;";<br>
// Requête SQL pour récupérer les noms<br>
string query = "SELECT nom FROM personne";<br>
try<br>
{<br>
	MySqlConnection connection = new MySqlConnection(connectionString);<br>
	connection.Open();<br>
	MySqlCommand command = new MySqlCommand(query, connection);<br>
	MySqlDataReader reader = command.ExecuteReader();<br>
	while (reader.Read())<br>
	{<br>
		lstValeurs.Items.Add(reader["nom"].ToString());<br>
	}<br>
}<br>
catch (Exception ex)<br>
{<br>
	MessageBox.Show("Erreur : " + ex.Message);<br>
}<br>
</code></pre>
Ce code n'est pas expliqué ici car ce n'est pas le but. Les instructions nécessaires pour exploiter une BDD dans une application, sera présenté séparément. Ici, le but est juste de contrôler que la configuration générale fonctionne correctement.<br>
<br>
Enregistrez et lancez l'application. Si tout va bien, dès le chargement, la liste va se remplir de valeurs récupérées dans la BDD.
