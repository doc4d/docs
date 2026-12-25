---
id: cs-get-started
title: Prise en main
slug: /Desktop/clent-server-getting-started
---

Ce tutoriel explique rapidement comment créer et utiliser une application de bureau client/serveur avec 4D Server, en utilisant :

- l'[**architecture projet**](../Project/architecture.md) (`.4DProject`) ;
- la [technologie **ORDA**](../ORDA/overview.md) (`ds`, dataclasses, entités, entity selections, classes de modèle de données) pour accéder aux données ;
- de formulaires avec [**list box**](../FormObjects/listbox_overview.md) liés à une entity selection.

Vous allez créer un projet serveur directement à partir de 4D Server, vous y connecter, définir une table, saisir et interroger des données avec ORDA, créer un menu et un formulaire, puis travailler avec plusieurs utilisateurs et observer comment 4D Server gère les accès simultanés.

## Vérification de votre installation

Il vous faut au moins :

- une machine sur laquelle sont installés **4D Server**, **4D** et un navigateur Web ;
- une seconde machine avec **4D** installé et TCP/IP configuré (optionnel pour la plupart du tutoriel, requis pour la section "Travailler simultanément avec plusieurs clients 4D").
- une licence développeur 4D pour pouvoir ouvrir une structure 4D.

## Création d'un projet vierge sur le serveur

> Votre licence 4D Server doit être activée. L'utilisation de 4D en mode distant ne nécessite pas de licence sur la machine cliente : les licences sont gérées sur la machine 4D Server.

1. Lancez **4D Server**. Lors du tout premier démarrage, la boîte de dialogue d'activation s'affiche. Par la suite, une fenêtre vide s'affiche à chaque démarrage ([paramétrable dans les Préférences de l'application](../Preferences/general.md#at-startup)).
2. Dans 4D Server, sélectionnez **Fichier > Nouveau > Projet...**. Une boîte de dialogue standard d’ouverture de fichiers apparaît.
3. Choisissez un emplacement, saisissez **Employees** comme nom, puis cliquez sur **Enregistrer**.

4D Server crée le dossier du projet à l'emplacement sélectionné, qui contient notamment :

```
Employees/
├── Project/
│   ├── Employees.4DProject
│   └── Sources/            (catalog.4DCatalog, settings, Methods, Classes, Forms...)
├── Data/
└── Logs/
```

La [fenêtre d'administration de 4D Server](../ServerWindow/monitor.md) s'affiche alors sur la page **Moniteur**, qui présente des informations dynamiques sur le serveur. Les pages **Sessions** et **Processes** indiquent respectivement le nombre d'utilisateurs connectés (zéro pour l'instant) et les process actuellement en cours d'exécution ; ceux-ci sont créés par le moteur et les serveurs intégrés (application, HTTP, SOAP, SQL).

Le projet est désormais accessible pour des 4D distants. Les connexions HTTP/REST ne sont pas activées par défaut.

## Connexion au projet serveur à l'aide d'un client 4D

Un client 4D peut se connecter à un projet ouvert par 4D Server dans trois modes différents :

| Mode                                                   | Utilisation                                                                 | Accès aux fichiers du projet                                                                             |
| ------------------------------------------------------ | --------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| **4D sur la même machine que 4D Server**               | Ce tutoriel, développement en solo dans le même contexte que le déploiement | Lecture/écriture (le mode développement est activé automatiquement)                                      |
| **4D distant, standard**                               | Tests d'applications                                                        | Lecture seule (reçoit la version `.4dz` du projet)                                                       |
| **4D distant, option "Activer le mode développement"** | Développement en équipe                                                     | Lecture/écriture ; le dossier du projet doit être partagé sur le réseau et accessible depuis les clients |

Pour ce tutoriel, **connectez 4D sur la même machine que le serveur** :

1. Lancez l'application **4D** installée sur la même machine que 4D Server.
2. Dans la boîte de dialogue de l'assistant de bienvenue, cliquez sur **Me connecter à 4D Server** ou sélectionnez **Fichier > Ouvrir > Projet distant...**.
3. Ouvrez l'onglet **Disponible** : le projet **Employees** doit s'afficher. Sélectionnez-le puis cliquez sur **OK**.

Le projet s'ouvre en mode Développement. Comme [4D et 4D Server s'exécutent sur la même machine](./cs-connect.md#using-4d-and-4d-server-on-the-same-machine), vous pouvez modifier les fichiers du projet.

### Activité du serveur

Dans la fenêtre d'administration de 4D Server, le nombre d'utilisateurs connectés est désormais de un (1), et de nouveaux process apparaissent, comme le process principal.  Vous pouvez filtrer la liste à l'aide des boutons **Process utilisateurs**, **Process 4D**, **Process en attente** et de la zone de filtrage.

### Enregistrement et rechargement

Chaque fois que vous effectuez **Tout enregistrer** en mode Développement (à partir du menu **Fichier**, ou implicitement lors du passage en mode Application), 4D Server **recharge** de manière synchrone les fichiers du projet. Dans ce mode, les autres machines 4D distantes connectées doivent se déconnecter puis se reconnecter pour obtenir la version mise à jour des fichiers de développement.

## Définition de la structure

1. Dans le client 4D, sélectionnez **Développement > Structure**. La fenêtre Structure s'affiche, vide.
2. Créer une table : cliquez sur le bouton **+** de la fenêtre Structure et choisissez **Table**, ou cliquez avec le bouton droit et choisissez **Ajouter table**.
3. Renommez-la **Employee**.
4. Ajoutez les champs suivants :

    | Champ        | Type |
    | ------------ | ---- |
    | `LastName`   | Text |
    | `FirstName`  | Text |
    | `Salary`     | Real |
    | `Department` | Text |

> **Nommage** : avec ORDA, les noms de tables et de champs deviennent des noms de dataclasses et d'attributs (`ds.Employee`, `$emp.FirstName`) utilisés dans le code, les formulaires et les requêtes REST. Utilisez des noms simples, sans espaces ni caractères accentués.

5. Notez que la table se voit automatiquement attribuer une **clé primaire** (par défaut, un champ `ID` de type Longint à incrémentation automatique). ORDA s'en sert pour identifier des entités (`ds.Employee.get(1)`).

    ![](../assets/en/Desktop/getstart-server-table.png)

6. Sélectionnez **Fichier > Tout enregistrer** : 4D Server recharge le projet.

### Classes du modèle de données

Les [classes du modèle de données](../ORDA/ordaClasses.md) peuvent être étendues à l'aide de classes définies par l'utilisateur. 4D pré-crée automatiquement une classe vide en mémoire pour chaque objet du modèle de données (le datastore, chaque dataclass, ainsi que son entité et son entity selection). C'est depuis l'Explorateur que vous créez le fichier de classe `.4dm` à proprement parler.

Dans ce tutoriel, nous allons créer quelques fonctions de base pour les dataclasses, que nous utiliserons plus tard :

1. Ouvrez l'**Explorateur** et accédez à la page **Méthodes**.
2. Cliquez sur le menu des options situé en bas de la fenêtre de l'Explorateur, puis sélectionnez **Montrer toutes les data classes**. Par défaut, les classes ORDA vides ne s'affichent pas.
3. Développez la catégorie **Classes**. Les classes ORDA de la table `Employee` apparaissent en gris (classes vides), accompagnées d'une icône spécifique :
   - `Employee` : la classe de type "dataclass" ;
   - `EmployeeSelection` : la class d'entity selection ;
   - `EmployeeEntity` : la classe d'entité.
4. Double-cliquez sur **`Employee`**. 4D crée le fichier `Employee.4dm` dans le dossier `Project\Sources\Classes\`, ajoute la ligne `Class extends DataClass` et l'ouvre dans l'éditeur de code. Le nom de la classe n'apparaît plus en grisé dans l'Explorateur.
5. Ajoutez la fonction de dataclass `importSamples()` sous la ligne `Class extends DataClass` (voir le code ci-dessous).

```4d title="Project\Sources\Classes\Employee.4dm"
Class extends DataClass

Function importSamples() : Integer
	var $rows : Collection
	var $sel : cs.EmployeeSelection

	$rows:=New collection
	$rows.push(New object("LastName"; "Parker"; "FirstName"; "Arthur"; "Salary"; 40000; "Department"; "Engineering"))
	$rows.push(New object("LastName"; "Howard"; "FirstName"; "Mike"; "Salary"; 39500; "Department"; "Engineering"))
	$rows.push(New object("LastName"; "Smith"; "FirstName"; "John"; "Salary"; 32500; "Department"; "Production"))
	$rows.push(New object("LastName"; "Doe"; "FirstName"; "Jane"; "Salary"; 43000; "Department"; "Engineering"))
	$rows.push(New object("LastName"; "Harrison"; "FirstName"; "Bill"; "Salary"; 34250; "Department"; "Production"))
	$rows.push(New object("LastName"; "Jones"; "FirstName"; "Louise"; "Salary"; 35000; "Department"; "Production"))

	$sel:=This.fromCollection($rows)
	return $sel.length
```
6. Double-cliquez sur **`EmployeeSelection`** et ajoutez le code suivant sous la ligne `Class extends EntitySelection` :

```4d title="Project\Sources\Classes\EmployeeSelection.4dm"
Class extends EntitySelection

Function byDepartment($department : Text) : cs.EmployeeSelection
	return This.query("Department = :1"; $department).orderBy("LastName")
```

7. Double-cliquez sur **`EmployeeSelection`** et ajoutez le code suivant sous la ligne `Class extends EntitySelection`. Il crée un [attribut calculé](../ORDA/ordaClasses.md#computed-attributes) nommé `fullName` :

```4d title="Project\Sources\Classes\EmployeeEntity.4dm"
Class extends Entity

Function get fullName() : Text
	return This.FirstName+" "+This.LastName
```

Une fois enregistrés, `cs.EmployeeSelection` et `cs.EmployeeEntity` sont des objets disponibles. L'attribut calculé `fullName` peut être utilisé comme n'importe quel autre attribut : `$emp.fullName`.

## Manipulation des données avec ORDA

Avec ORDA, vous manipulez les données via des objets. Vous pouvez créer autant d'entités et d'entity selections que vous le souhaitez, simultanément. Une entité est modifiée en mémoire, puis enregistrée explicitement à l'aide de la fonction `save()`.

### Saisie des entités

1. Créez une méthode projet nommée **`Tutorial_Data`** (**Fichier > Nouveau > Méthode...** ou utilisez l'Explorateur) :

```4d title="Project\Sources\Methods\Tutorial_Data.4dm"
var $count : Integer

$count:=ds.Employee.importSamples() //notre fonction
ALERT(String($count)+" employees created.")
```

2. Cliquez sur le bouton **Exécuter la méthode** situé en haut à gauche de l'éditeur de méthode. Les six entités sont créées sur le serveur.

### Visualisation des entités sur le serveur

L'**Explporateur de données** est une page Web qui vous permet de parcourir, de rechercher et de trier les entités de votre datastore.

1. Dans 4D Server, sélectionnez **Explorateur de données dans le navigateur** dans le menu **Fenêtre**. Le serveur Web Admin démarre automatiquement si nécessaire, et votre navigateur par défaut ouvre directement l'Explorateur de données.
2. Sélectionnez la dataclass **Employee** dans le volet de gauche : les six entités s'affichent. Utilisez la liste des attributs pour sélectionner les colonnes à afficher, et cliquez sur l'en-tête d'une colonne pour trier les données.

    ![](../assets/en/Desktop/getstart-server-data-explorer.png)

3. Pour effectuer une recherche, entrez une requête dans la zone de recherche, par exemple `Department = "Engineering"` ou `Salary > 33000`, puis appuyez sur **Entrée**.

Après une modification côté 4D (entités nouvelles ou modifiées), actualisez la page dans le navigateur (**F5**).

:::note

L'ouverture de l'Explorateur de données à partir de 4D Server n'est utilisée ici que pour simplifier ce tutoriel. En pratique, l'Explorateur de données est utilisé à partir d'un 4D distant (**Explorateur de données** ou \*\*Explorateur de données dans le navigateur"" dans le menu **Enregistrements**). La connexion s'effectuant via HTTPS, il est nécessaire d'installer au préalable un certificat TLS personnalisé (indiquez son emplacement dans le champ **Chemin d'accès au dossier des certificats** des Propriétés de l'administration Web).

:::

## Ajouter une barre de menus personnalisée et un formulaire

Dans cette section, vous allez créer deux formulaires, une classe de formulaire, deux méthodes et une barre de menu personnalisée. En résumé, vous allez développer une application 4D complète.

### La classe de formulaire liste

De retour dans 4D, créez la classe utilisateur **`EmployeeList`** :

```4d title="Project\Sources\Classes\EmployeeList.4dm"
property department : Text
property employees : cs.EmployeeSelection
property currentEmployee : cs.EmployeeEntity

Class constructor
	This.department:=""
	This.employees:=ds.Employee.all().orderBy("LastName")
	This.currentEmployee:=Null

Function search()
	If (This.department#"")
		This.employees:=ds.Employee.all().byDepartment(This.department)
	Else
		This.employees:=ds.Employee.all().orderBy("LastName")
	End if

Function showAll()
	This.department:=""
	This.employees:=ds.Employee.all().orderBy("LastName")

Function add()
	M_ADD_EMPLOYEE
	This.search()
```

### Le formulaire "List"

1. Créez un formulaire projet nommé **List** (**Fichier > Nouveau > Formulaire...**), sans table.
2. Dans les propriétés du formulaire, saisissez `EmployeeList` comme valeur de **Form class** : 4D instancie automatiquement la classe à l'ouverture du formulaire et expose ses propriétés et fonctions via `Form`.
3. Dans la barre d'outils de l'éditeur de formulaires, cliquez sur l'outil **Générateur de list box** et configurez la liste :
   - **Table** : `Employee`
   - **Champs** : `LastName`, `FirstName`, `Salary`, `Department` -- classez-les par glisser-déposer et décochez les autres
   - **Expression** : `Form.employees`

   Cliquez sur **Générer** pour insérer la list box, puis définissez sa propriété **Élément courant** sur `Form.currentEmployee`.
4. Ajoutez un champ de saisie **Department** lié à `Form.department`, ainsi qu'un libellé.
5. Ajoutez trois boutons. Pour chaque bouton, cliquez sur le bouton **[...]** dans la zone "Méthode" de la Liste des propriétés afin de créer une méthode objet, puis écrivez les appels à la fonction correspondante de la classe du formulaire :

| Bouton     | Code de méthode objet |
| ---------- | --------------------- |
| Rechercher | `Form.search()`       |
| Show all   | `Form.showAll()`      |
| Add...     | `Form.add()`          |

Le formulaire se présente comme suit :

![](../assets/en/Desktop/getstart-server-listform.png)

Comme `Form.employees` est une entity selection, la liste déroulante est actualisée dès qu'une fonction attribue une nouvelle sélection à cette propriété.

### Le formulaire "Entry"

1. Créez un formulaire projet nommé **Entry**.
2. Ajoutez quatre champs de saisie liés à `Form.employee.LastName`, `Form.employee.FirstName`, `Form.employee.Salary` et `Form.employee.Department`, ainsi que leurs libellés.
3. Ajoutez un bouton **Save** avec le code de méthode objet suivant :

```4d title="\Project\Sources\Forms\Entry\ObjectMethods\Button.4dm"
var $status : Object

$status:=Form.employee.save()
If ($status.success)
	ACCEPT
Else
	ALERT($status.statusText)
End if
```

4. Ajoutez un bouton **Cancel** avec l'action standard **Annuler**.

Le formulaire se présente comme suit :

![](../assets/en/Desktop/getstart-server-entryform.png)

### Les deux méthodes menu

Dans l'Explorateur, créez les méthodes projet suivantes :

**`M_ADD_EMPLOYEE`**

```4d title="\Project\Sources\Methods\M_ADD_EMPLOYEE.4dm"
var $window : Integer
var $formData : Object

$formData:=New object("employee"; ds.Employee.new())
$window:=Open form window("Entry"; Plain form window)
DIALOG("Entry"; $formData)
CLOSE WINDOW($window)
```

**`M_LIST_EMPLOYEES`**

```4d title="\Project\Sources\Methods\M_LIST_EMPLOYEES.4dm"
var $window : Integer

$window:=Open form window("List"; Plain form window)
DIALOG("List")
CLOSE WINDOW($window)
```

### La barre de menus

1. Choisissez **Développement > Boîte à outils > Menus**. L'[éditeur de barre de menus](../Menus/overview.md#menu-editor) contient une barre de menus par défaut.
2. Sélectionnez "Barre #1" et cliquez sur le bouton d'ajout.
3. Nommez le menu **Tutoriel**.
4. Cliquez avec le bouton droit sur "Tutoriel" et ajoutez deux lignes : **Add employee...** et **Employee list...**.
5. Associez **M_ADD_EMPLOYEE** et **M_LIST_EMPLOYEES** à ces lignes (utilisez la combo box **Nom de la méthode**).
6. Fermez la fenêtre de la Boîte à outils, puis choisissez **Exécuter > Tester l'application**.

Le menu **Tutoriel** est opérationnel. Les formulaires, méthodes, la classe de formulaire et les menus sont des fichiers de projet : ils sont partagés par tous les clients, aussi bien sous Windows que sous macOS.

## Travailler simultanément avec plusieurs clients 4D

Pour cette section, connectez-vous en utilisant un **deuxième 4D** (de préférence sur une autre machine, équipée d'un autre système d'exploitation) en **mode distant**, via **Fichier > Ouvrir > Projet distant...**. Le deuxième utilisateur apparaît sur la page **Session** de 4D Server (la première colonne indique le système d'exploitation de la machine distante).

> **Dépannage** : si le projet n'apparaît pas, vérifiez que 4D Server est toujours en cours d'exécution, que les deux machines sont connectées au réseau et que le protocole TCP/IP est correctement configuré. Vous pouvez également utiliser l'onglet **Personnalisé** en indiquant l'adresse IP du serveur (port de publication par défaut : 19813).

Chaque client reçoit le projet depuis le serveur : la table, les classes, les formulaires, les méthodes et les menus y figurent tous. Les données (vos employés) sont stockées sur le serveur et accessibles à tous.

> En mode distant standard, le projet est reçu en lecture seule. Pour permettre à **plusieurs développeurs** de modifier le projet simultanément, activez l'option **Activer le mode développement** (le dossier du projet doit être accessible depuis le 4D distant).

### Travail simultané sur les données : verrouillage optimiste (par défaut)

ORDA n'applique **aucun verrouillage automatique** : chaque entité porte un marqueur (*stamp*) interne. La fonction `save()` échoue si l'entité a été modifiée par quelqu'un d'autre entre-temps.

1. Sur les deux machines, en mode **Test Application**, sélectionnez **Tutoriel > Employee list...** et recherchez le département **Engineering** (trois employés).
2. Sur les deux ordinateurs, sélectionnez l'employé "Parker, Arthur" (cela remplit la variable `Form.currentEmployee`).
3. Sur la machine 1, modifiez le prénom en **Arthur Jr** et enregistrez ; puis, sur la machine 2, modifiez le salaire et enregistrez l'entité telle qu'elle était avant la modification : la fonction `save()` échoue avec le statut `dk status stamp has changed` ("Le marqueur a changé").

Pour gérer ce cas dans le code :

```4d
var $emp : cs.EmployeeEntity
var $status : Object

$emp:= ds.Employee.query("LastName = :1"; "Parker").first()
$emp.Salary:=41000

$status:=$emp.save(dk auto merge)   // fusionne automatiquement lorsque les attributs modifiés ne sont pas les mêmes

If (Not($status.success))
	Case of
		: ($status.status=dk status stamp has changed)
			ALERT("Conflit : l'employé a été modifié par un autre utilisateur.")
		: ($status.status=dk status entity does not exist anymore)
			ALERT("L'employé a été supprimé.")
		Else
			ALERT($status.statusText)
	End case
End if
```

Pour actualiser une entité obsolète, utilisez `$emp.reload()`.

### Verrouillage pessimiste

Pour réserver explicitement une entité, utilisez les fonctions `lock()` et `unlock()` :

```4d
var $emp : cs.EmployeeEntity
var $lock; $status : Object

$emp:= ds.Employee.query("LastName = :1"; "Parker").first()
$lock:=$emp.lock()

If ($lock.success)
	$emp.FirstName:="Arthur Jr"
	$status:=$emp.save()
	$emp.unlock()
Else
	ALERT("Employé déjà utilisé par "+String($lock.lockInfo.user_name)+" ("+String($lock.lockInfo.host_name)+")")
End if
```

Si la machine 1 a verrouillé l'entité, la machine 2 reçoit `success = False`, l'état `dk status locked` et des informations sur le propriétaire du verrou dans `lockInfo`. L'entité peut toutefois être lue.

Les listes ne sont pas automatiquement actualisées sur les autres machines : cliquez sur **Search** (`Form.search()`) pour recharger les valeurs à jour depuis le serveur.

:::info

Pour plus d'informations, consultez la section [Verrouillage d'entités](../ORDA/entities#entity-locking).

:::

### Quitter le serveur

Tant que les deux clients sont encore connectés, sélectionnez **Quitter** sur le serveur (menu **Fichier** sous Windows, menu **4D Server** sous macOS). Dans la boîte de dialogue d'arrêt, cliquez sur **OK**. Les deux clients sont informés presque instantanément que le serveur est sur le point de s'arrêter et disposent de suffisamment de temps pour terminer et valider toute saisie de données en cours. Vous pouvez également choisir **Attendre que tous les clients aient quitté** (avec un message, si vous le souhaitez) ou **Déconnecter les clients et quitter**.

## Conclusion

Dans ce tutoriel, vous avez :

- créé un **projet** serveur directement à partir de 4D Server et vous y êtes connecté avec 4D ;
- défini une **dataclass** `Employee` et ses classes de modèle de données (`DataClass`, `EntitySelection`, `Entity`) ;
- créé, interrogé et modifié des données avec **ORDA** (`ds`, `new()`, `save()`, `query()`, `orderBy()`...) ;
- créé des **formulaires** à partir d'une entity selection ou d'une entité et d'une **classe de formulaire**, accessibles via une barre de menu personnalisée ;
- observé le **verrouillage optimiste** (stamp, `dk auto merge`), le **verrouillage pessimiste** (`lock()`, `unlock()`) ;
- quitté le serveur proprement.


