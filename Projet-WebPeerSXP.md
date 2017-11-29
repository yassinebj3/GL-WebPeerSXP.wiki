# Projet WebPeerSXP
# Table des matières :
- Introduction
- Listes des projets testés (Installations)
- Principe de kademlia
- Projet kad-webrtc
- Projet WebPeerSXP
- Architecture 
- Manuel d’utilisation
- Guide du code
- Points techniques
- Tests et robustesse
- Evolutions
- Amélioration de l’interface graphique
- Explication de l’exemple 2
- Todolist
- Conseils

# Introduction : 
Après une études des multiples projets WebRTC nous avons choisi l’application javascript “WebRTC kademlia”, pour la simple et bonne raison que c’est le projet le plus avancé, le plus simple à utiliser et qui comporte le moins de bugs par rapport aux autres. Ce logiciel va permettre de simuler des connexion pair à pair WebRTC en local. Ce projet a été implémenté par [omphalos](https://github.com/omphalos) il est possible de le contacter par la page du lien du projet.

https://github.com/kadtools/kad-webrtc 


# Listes des projets testés : 
* https://github.com/kadtools/kad-webrtc 
* https://github.com/louismullie/kademlia-webrtc
* https://github.com/timsuchanek/webrtc-kademlia
* https://github.com/diasdavid/webrtc-explorer
* https://github.com/tsujio/webrtc-chord

Après l’installation et le test des projets, nous avons constaté que « Kad-webrtc » et « Webrtc-explorer » sont les plus stables.

### Projet « kad-webrtc » : 
L’installation du projet se fait via la commande :
```sh
npm install 
/* En cas d'erreurs */ 
npm install hat && npm install kad && npm install simple-peer
```
Pour exécuter les exemples tapez : 
```sh
npm run build-examples 
```
Afin de manipuler les exemples, il faut lancer un serveur qui se trouve au chemin suivant :
examples/shared 
Exécuter la commande : 
```sh
node server.js 
```
Le serveur sera lancé sur le port 8080 (Si vous avez déjà un autre serveur exécuté sur le port 8080 , vous devez le fermer ou bien changer le port du server.js) . 
Tapez l’URL de l’exemple, ouvrez plusieurs onglets et essayez de connecter les clients entre eux.
Vous pouvez regarder la console pour bien comprendre le fonctionnement de kad-webrtc. 

### Projet « WebRTC-explorer » : 
Vous pouvez regarder ce Tutoriel afin de savoir comment installer « WebRTC-explorer » 
* https://www.youtube.com/watch?v=kjwIjoENCRE
Nous avons essayé à plusieurs reprises d’installer la dernière version de « WebRTC-explorer » et la tester en utilisant browserify , serveur node.js et en utilisant le serveur Sig-server.
* https://github.com/diasdavid/webrtc-explorer-signalling-server
Alors nous avons essayé d’installer la version qui correspond au tutoriel mentionné ci-dessus.
* https://github.com/diasdavid/webrtc-explorer/releases/tag/v1.1.1
Afin de tester cette version de WebRTC-explorer, il faut installer d'abord : 

* https://github.com/diasdavid/webrtc-explorer-signalling-server

Exécuter le serveur en utilisant la commande :
```sh
npm start 
```
En cas d’erreurs liées à l’absence de quelques modules, exécutez les commandes suivantes :
```sh
npm install hapi 
npm install socket.io
npm install config 
npm install dht-id 
```
Après le lancement de serveur, installez la version v.1.1.1 de webRTC-explorer : 
```sh
npm install --global
```
Lancez le serveur :
```sh
node examples/try-it-out/server.js
```
En cas d’erreurs, installez :
```sh
npm install hapi
npm install moonboots_hapi
```
Vous pouvez voir le comportement en ouvrant plusieurs onglets et en ouvrant la console. Vous remarquez aussi l’ajout des nœuds dans la console du serveur sig-server.
Afin de mieux comprendre le fonctionnement de DHT Chort , vous pouvez visualiser les pairs en installant le projet « WebRTC-explorer-visualizer » 
* https://github.com/diasdavid/webrtc-explorer-visualizer

En cas de problème d’exécution, installez les modules manquants :
```sh
npm install node-sass
npm install dht-id 
/* Remarque : Il nécessite la version « hapi 8.8.1 » */ 
npm install hapi@8.8.1
npm install domready
npm install xhr
npm install config
npm install jade
```
### Projet webrtc-chord : 
Après l’installation de webrtc-chord, nous avons constaté la présence d'un problème dans le module « connectionpool »
```sh
> webrtc-chord@1.0.0 build C:\Wiki\webrtc-chord-master
> browserify --standalone Chord . | uglifyjs > dist/webrtc-chord.js
```

```sh
Error: module "connectionpool" not found from "\\webrtc-chord-master\\src\\NodeFactory.js"
    at notFound (\webrtc-chord-master\node_modules\browserify\index.js:812:15)
    at \webrtc-chord-master\node_modules\browserify\index.js:762:23
    at \webrtc-chord-master\node_modules\browser-resolve\index.js:265:24
    at \webrtc-chord-master\node_modules\browser-resolve\node_modules\resolve\lib\async.js:55:18
    at load (\webrtc-chord-master\node_modules\browser-resolve\node_modules\resolve\lib\async.js:69:43)
    at onex (\webrtc-chord-master\node_modules\browser-resolve\node_modules\resolve\lib\async.js:92:31)
    at \webrtc-chord-master\node_modules\browser-resolve\node_modules\resolve\lib\async.js:22:47
    at FSReqWrap.oncomplete (fs.js:123:15)
(node:12876) DeprecationWarning: util.print is deprecated. Use console.log instead.
```
### Projet « kademlia-webrtc » : 
Problème d’installation dû à l’absence de fichier « package.json »

### Projet « webrtc-kademlia » 
Après l’installation et l’exécution d’un serveur PeerJS suivant les démarches décrites dans le projet.
* https://github.com/timsuchanek/peerjs-server.git

Nous avons installé le projet webrtc-kademlia : 
```sh
npm install --global
```
Exécutez 
```sh
npm start
```
Après l’installation des modules manquants en cas d’erreurs : 
```sh
npm install serve-static
npm install finalhandler
```
Suite à l’ouverture de l’adresse « localhost:8000 » pour voir le démo.  La page affiche « Cannot Get » et absence d’informations dans la console.
Nous avons essayé aussi de lancer le projet avec le serveur « Apache » de « WampServer ».
Nous avons eu un affichage de la page « index.html » mais le navigateur ne récupère pas les informations nécessaires afin d’établir la connexion entre deux pairs.

### Projet Open Peer :  
* https://github.com/hookflash/obsolete.opjs 
 
nous avons essayé d’installer Open Peer , en exécutant les commandes décrites ci-dessous: 
```sh
npm install --global 
/* Nous avons exécuté dans le répertoire /dev la commande ci-dessous */
node server.js
/* Nous avons installé les modules manquants : */ 
npm install express
npm install hbs
npm install glob
npm install fs-extra
npm install marked
npm install waitfor
npm install request
```
à l'exécution du serveur, plusieurs liens de CDN ne marchent plus. nous avons donc essayé de trouver des nouvelles versions comme pour :  

* https://cdnjs.cloudflare.com/ajax/libs/require.js/2.3.5/require.min.js 

Malheureusement plusieurs modules ne sont plus à jour :
- webrtc-shim
- rolodex 

# Principe de Kademlia : 
Kademlia (kad) est un réseau de recouvrement créé pour décentraliser les autres réseaux
d'échange de fichiers Peer-to-Peer. Le protocole précise la structure du réseau Kademlia, les
communications entre les noeuds et l'échange d'information. Les noeuds communiquent grâce au
protocole UDP.

Nous vous conseillons de lire en détails le fonctionnement de kademlia : 
* [Kademlia](https://github.com/yassinebj3/GL-WebPeerSXP/blob/master/KADEMLIA.pdf)

# Projet kad-webrtc : 
kad-webrtc est un projet qui implémente des tables de hachages distribuées (DHT) en utilisant l'algorithme kademlia en se basant sur WebRTC qui assure une connexion peer2peer entre deux navigateurs.
le projet offre la possibilité de comprendre le mécanisme des DHT et manipuler des objets dans un réseaux P2P . 
Ainsi le projet kad-webrtc est le noyau de notre projet webPeerSXP

# Projet WebPeerSXP :

WebPeerSXP est un projet qui implémente une DHT en utilisant l'algorithme kademlia et qui se base sur WebRTC qui assure une connexion peer2peer entre deux navigateurs. le projet offre la possibilité comprendre le mécanisme des DHT et manipuler des objets dans un réseaux P2P. Ce projet présente essentiellement des explications sur le projet kad-webrtc et implémente quelques exemples afin d'améliorer un peu le fonctionnement de kad-webrtc .

WebPeerSXP a pour objectif d'intégrer WebRTC dans le projet [SXP](https://github.com/pja35/SXP).

# Architecture : 
le pair à pair est modèle de réseau informatique qui peut avoir une architecture centralisée ou bien 
décentralisée . Dans notre projet , nous avons utilisé une architecture distribuée où chaque nœud du réseaux se comporte comme un client et serveur à la fois. Dans notre cas il y’a absence total des structures partagés et centralisés (base de données , serveur , nœud central) . 

[[https://github.com/yassinebj3/GL-WebPeerSXP/blob/master/photos/Architecture.PNG|alt=octocat]]

Le projet kad-utilise le framework node.js qui utilise javascript dans un serveur HTTP et qui permet de manipuler plusieurs modules. 


# Manuel d’utilisation : 
Avant de faire les tests, nous verrons le fonctionnement du projet.
Pour lancer le projet, il suffit de démarrer le serveur qui se trouve dans le dossier kad-webrtc-master/examples/shared/. en utilisant la commande utiliser la commande .
```shr
node server.js. 
```
Puis il suffit d’ouvrir dans un browser l’index de l'exemple : 

* (kad-webrtc-master/examples/webrtc-browser-interactive/example1.html).
* (kad-webrtc-master/examples/webrtc-browser-interactive/example2.html).
* (kad-webrtc-master/examples/webrtc-browser-interactive/basic.html).

Nous tombons alors sur l’interface suivante :

[[https://github.com/yassinebj3/GL-WebPeerSXP/blob/master/photos/kad1.PNG|alt=octocat]]

### Comment cela fonctionne t-il?

- “This Node” permet de créer un nœud dont l’id sera le nom entré par l'utilisateur 
- “Connect to node” permet de faire un lien entre le nœud que l’on a créé préalablement et un autre nœud.
- “Get” permet de définir si un élément est récupérable.
- “Put” permet la création d’un objet (clé,valeur) qui sera stocké dans un nœud voisin du réseau . La clé servira à récupérer la valeur de l'objet.

Dans un premier temps, nous utiliserons le démo pour créer trois nœuds et faire l'interconnexion entre eux comme décrit dans les figures ci-dessous : 

[[https://github.com/yassinebj3/GL-WebPeerSXP/blob/master/photos/kad2.PNG|alt=octocat]]

### 1. Première étape:
Créer les trois nœuds en ouvrant trois onglets de navigateur. Il est possible d'inspecter la page pour voir la console afin de savoir les messages indiquant les erreurs ou bien la création des noeuds. 
### 2. Deuxième étape:
Effectuer la connexion des nœuds du premier et second navigateurs . Une petite fenêtre apparaîtra avec comme message dans le cas de connexion : 

[[https://github.com/yassinebj3/GL-WebPeerSXP/blob/master/photos/kad3.PNG|alt=octocat]]

Ce premier test a pour but de voir si un objet stocké dans un noeud 1 est visible par un noeud 3 en passant par un noeud 2.
Afin de vérifier que la connexion entre les Noeuds a bien été établie, Nous avons stocké dans le Noeud 2 un couple (1,Pomme) grâce à la commande Put:

[[https://github.com/yassinebj3/GL-WebPeerSXP/blob/master/photos/kad4.PNG|alt=octocat]]

La commande ‘put’ est faite dans l'onglet de navigateur qui correspond à Node 2. Un message indiquant le succès de l'enregistrement est affiché. 

[[https://github.com/yassinebj3/GL-WebPeerSXP/blob/master/photos/kad5.PNG|alt=octocat]]

Nous essayons d’y accéder en utilisant la commande GET:

[[https://github.com/yassinebj3/GL-WebPeerSXP/blob/master/photos/kad6.PNG|alt=octocat]]

Dans les onglets de navigateurs contenant les Noeuds 1 et 3. On devrait alors tomber sur une fenêtre:

[[https://github.com/yassinebj3/GL-WebPeerSXP/blob/master/photos/kad7.PNG|alt=octocat]]

Il existe donc bien une connexion (Noeud 1, Noeud 2) et (Noeud 2, Noeud 3).

De la même manière que précédemment , nous avons stocké des “abricots” dans noeud 1 avec la clé “2” et des “mandarines” dans noeud 3 avec la clé “c”. nous stockons avec “Put” et nous récupèrons les éléments avec "Get".

Il est bien sur possible de créer plusieurs noeuds et connexions mais il faut faire attention à ne pas surcharger le serveur.

# Guide du code : 

il faut télécharger le projet [WebPeerSXP](https://github.com/yassinebj3/GL-WebPeerSXP) ou bien [kad-webrtc](https://github.com/kadtools/kad-webrtc) . Ce qui nous intéresse est dans le fichier “examples”.
nous commencons par la page "index.html" principale que se trouve dans le dossier “webrtc-browser-interactive”, si nous consultons le fichier “index.html”, nous trouverons du code "html" basique interprétant la page principal, rien d’extraordinaire pour le moment.
Une fois sur la page, nous entrons nos propres ID et nous appuyons sur “Launch Node”. cet événement appellera une fonction implémentée dans le script “index.browser.js”:
```sh
document.querySelector('#node').addEventListener('submit', function (e) {...}):
```
Cela en gros attribuera un identifiant avec lequel la connexion se fera au serveur. 

### Quelques instructions qui expliquent le fonctionnement : 

```sh
var element = document.querySelector('#node input[name=id]');
var id_string = element.value;
```
Cette instruction récupère l'élément dont l’ID est “node” qui contient un “input” dont le “name=id” dans le fichier “index.html”, qui par la suite sera stockée dans la variable “id_string”.
L’identifiant est attribué en fonction du ‘input’ crypté en SHA1. 

```sh
webSocket.on('open', function() {...}):
```

cette fonction permet de créer notre nœud , puis de se connecter avec notre ID.

Ensuite nous insérons l'identifiant d’un autre pair afin de se connecter à lui et nous appuyions sur “connect”. Cette action invoque une fonction : 

```sh
document.querySelector('#connect').addEventListener('submit', function (e) {..};
```
Elle récupère ce qui a été écrit dans le “input”:

```sh
var element = document.querySelector('#connect input[name=id]');
var id_string = element.value;
```
Une fonction se charge de se connecter au pair désiré avec “node.connect” avec “id_string” .

Pour rechercher une clé dans le réseau, nous insérons la clé désirée et nous appuyions sur le bouton, cette action déclenche une fonction qui récupère la clé : 

```sh
document.querySelector('#get').addEventListener('submit', function (e) {..}
```

Cette fonction permettra de faire une recherche de ce qui a été écrit.
Récupérer le “input” comme précédemment, en changeant seulement l’identifiant de l'élément:

```sh
var element = document.querySelector('#get input[name=key]');
var key_string = element.value;
```
La fonction “node.get” se charge de faire une recherche de la clé dans les nœuds connectés avec un nœud initial . Chaque voisin consulte son DHT et oriente la recherche vers un autre nœud dans le cas de l'absence de l'objet dans la Table. 
Si aucun des pairs n’a pas trouvé la clé recherchée, un message d’erreur sera envoyé pour dire que cette clé n’existe pas Sinon dans le cas idéal , le nœud indique la présence de l'objet dans la DHT.

```sh
document.querySelector('#put').addEventListener('submit', function (e) {..}
```
Afin d'ajouter du contenu, nous devons insérer la clé et sa valeur, une fois que nous appuiyons sur “PUT”, la fonction cité en dessus sera déclenchée, elle prend les paramètres suivants :

```sh
var element;
element = document.querySelector('#put input[name=key]');
var key_string = element.value;
element = document.querySelector('#put input[name=value]');
var value_string = element.value;”
```

Les variables “key_string” et “value_string” prennent respectivement la clé et la valeur insérées . La fonction “node.put” s'en chargera de sauvegarder ses informations.

Maintenant dans le répertoire “shared” contenant le serveur qui permet la création de notre réseaux , nous ouvrons le "server.js" pour régler les paramètres d’authentification via un identifiant, de recherche, et d’établissement de connexion, d’écoute sur un certain port.

Le script commence par l'instruction “'use strict';” qui facilite l'écriture de JavaScript "sécurisé".

"Server.js"  déclare des variables et fait l'appel des fonctions “ http, path,fs, EventEmitter, signaller, WebSocketServer, port, server, ws ” qui serviront pour la création d’un port d’écoute et l’établissement de la connexion entre 2 pairs.

```sh
var http = require('http');
```
* cette instruction permet de créer un serveur HTTP afin d’écouter sur le port du serveur et renvoyer une réponse au client.

```sh
var path = require('path'); 
```
* Cette instruction initialise les chemins de fichiers.

```sh
var fs = require('fs');
```
* Ce bout de code permettra d'appeler le module fs qui assure la modification , l'écriture et la lecture des fichiers 

```sh
var EventEmitter = require('events').EventEmitter;
```
* cette instruction permet de créer et de visualiser chaque événement, qui se traduit par les actions effectuées

```sh
var signaller = new EventEmitter();

```
* l'instanciation de l’objet “EventEmitter”.

```sh
var WebSocketServer = require('ws').Server;
```
* La création d'une instance de websocket.

```sh
var server = require('http').createServer().listen(port); 
```
* La variable contiendra le serveur HTTP avec le numéro de port “port” (une variable contenant le numero de port 8080 ou 8082…).

```sh
ws.on('connection', function(connection) { … } );
```

le serveur envoi à travers la connexion WebSocket un message “connection” et un émetteur d’événement par une fonction “function”, qui elle même procède à certain traitements. 

```sh
server.on('request', function(req, res) {..});

```

# Tests et robustesse : 

### Stockage d’élément sur une même clé:
nous mettons en évidence, la possibilité d'écraser les éléments stockés, à tout moment avec n’importe quel utilisateur.
Pour cela nous repartons sur l’exemple simple suivant:

[[https://github.com/yassinebj3/GL-WebPeerSXP/blob/master/photos/kad8.PNG|alt=octocat]]

Nous nous demandons le comportement du système lorsque nous stockons un élément à partir du noeud 1 et nous stockant un élément à partir du noeud 2 avec la même clé.

Sur le nœud 1, nous stockons (1,”patates”), puis nous stockons un deuxième objet (1,”tomates”). Du point de vue de tous les utilisateurs, seul le dernier élément entré est visible. Ce qui veut dire que nous ne pouvons plus accéder à des “patates” sur noeud 1.

Mais le problème ne s’arrête pas là, si nous stockons (1,”salade”) dans le noeud 3, dans ce cas “tomates” sera remplacé par “salade” et sera accessible par noeud 3.

Imaginons que les éléments stockées sont des fichiers à télécharger, dans ce cas cela voudrait dire que pendant que quelqu’un télécharge un fichier, nous peuvons l’arrêter en remplaçant ce fichier par un autre avec la même clé.

### Connecter un noeud à lui même :
Pour tester si le programme est intelligent, nous avons connecté un noeud à lui même. Ce qui est inutile puisque nous avons directement accès à ce qui est sur notre machine.

[[https://github.com/yassinebj3/GL-WebPeerSXP/blob/master/photos/kad9.PNG|alt=octocat]]

Il est effectivement possible de créer une connexion sur un même utilisateur. Le problème c’est que le programme fait le chemin de connexion qui existe entre tous à partir de notre noeud et définis si ce chemin existe déjà. 
Maintenant si nous imaginons qu’il existe des milliers d’utilisateurs, cela voudra dire que si nous essayons de connecter un nouveau PC, il faudra reconstruire la quasi totalité de la structure et non pas seulement lui dire “Ton voisin c’est Nœud X ”.

De plus refaire la connexion entre deux nœuds est inutile. Et bien avec ce programme c’est aussi possible, ce qui veut dire que nous revérifions tous les chemins possible entre deux Nœuds qui sont déjà connectés ensemble.

### Stockage d’un même élément mais avec une clé différente:
Nous reprenons pour la nième fois le premier exemple vu. nous stockons dans Noeud 1 un élément (1,”kebab”) et dans Noeud 3 (4,”kebab”). Cela marche bien et ne pose pas vraiment de problème, il y aura juste deux moyens d’arriver à une même solution. Ce qui n’est pas vraiment gênant.

### Essayer de récupérer un élément inexistant :
Pour cela on va rentrer dans la fonction Get une valeur de clé inexistante.

[[https://github.com/yassinebj3/GL-WebPeerSXP/blob/master/photos/kad10.PNG|alt=octocat]]

Ce cas de figure est pris en compte par le système. Si une clé n’est pas utilisée par aucun des utilisateurs sur lesquels nous somme connectés , une erreur est retournée.

### Insérer des valeurs sans clé :
Il est possible de stocker des éléments sans clé. Dans ce cas la clé de l’élément est compté comme “NULL” et pour le récupérer il ne faudra rien mettre dans partie “Get” de notre page html ou bien faire des contrôles de saisis . 

### Créer deux noeuds du même nom:
Il est possible de créer deux noeuds ayant le même nom mais il ne pourront jamais être connectées ensemble. Lorsque nous créons un noeud “Test” en double et que nous essayons de le connecter à un Nœud déjà existant 

[[https://github.com/yassinebj3/GL-WebPeerSXP/blob/master/photos/kad11.PNG|alt=octocat]]

Impossible de faire la connexion avec le noeud “Test”. Il est possible de rajouter des chose dans “Test” mais il ne seront plus visible sur le réseau créé par les noeuds.
Le problème est si nous créons un noeud qui existe déjà nous risquons de couper toute les connexion à ce noeud. 
Pour cela nous ferrons un deuxième noeud “Test2” qui sera reliée aux Noeuds 1,2. Puis nous lancerons un deuxième noeud “Test2” puis nous testerons si la connexion entre le premier “Test2” et les trois noeuds est altérée.
Dans un premier temps notre connexion ressemble à la figure ci-dessous : 

[[https://github.com/yassinebj3/GL-WebPeerSXP/blob/master/photos/kad12.PNG|alt=octocat]]

Nous stockons l’élément (test,courge) dans le noeud “Test2”. “courge” est accessible à partir de tous les nœuds. 

Maintenant nous rajoutons un deuxième nœud avec comme nom “Test2”:

[[https://github.com/yassinebj3/GL-WebPeerSXP/blob/master/photos/kad13.PNG|alt=octocat]]

Nous avons parasité la connexion avec “Test2”. Il est toujours possible de connecter d’autre noeud à “Noeud 1” ou “Noeud 2” mais pas à “Test2”. De plus tous les éléments rajouté dans le “Test2” ne serons plus visibles. Seuls les éléments déjà stockés au préalable seront accessible. Il sera préférable de limiter les nom données aux nœuds.

### Rafraîchissement ou fermeture d’une page:

Le but est de mettre en évidence les principaux problèmes liées aux rafraîchissement d'une page ou à la fermeture du navigateur.

[[https://github.com/yassinebj3/GL-WebPeerSXP/blob/master/photos/kad19.PNG|alt=octocat]]

Après avoir créé l’ensemble des nœuds , nous réalisons les étapes décrites ci-dessous : 

* Création d’un lien (Node1,Node2)
* Création d’un lien (Node2,Node3)

- placer une valeur “Tomate” à partir de Node1
- Rafraîchir la page sur laquelle Node1 tourne

- Création de Node4 sur la page rafraîchis. Il est maintenant possible de connecter Node4, mais Node1 n’est plus visible par ses congénère. Cependant Node1 n’a pas été supprimé, il est toujours possible d’accéder à “Tomates”.
 
- Node5  ne peut plus se connecter à Node1, le seul qui en soit capable est Node4 . Cependant Node5 est tout à fait capable de se connecter à un autre noeud et d’accéder au éléments de Node1.

nous avons déduit que à la fermeture ou bien le rafraîchissement de la page , le noeud ne sera pas détruit. Il faudra donc vérifier que l'utilisateur garde son navigateur ouvert, sinon il faudra supprimer le noeud.


# Test de robustesse:

### Le projet marche en ligne?
L’application ne peut pas marcher en ligne puisque elle n’utilise pas de serveur "TURN" qui réalisera le lien entre deux utilisateurs. Cependant elle permet de faire une simulation de gestion P2P.

### Le projet marche dans un réseau local ? 
l'application marche parfaitement dans un réseau local. Nous avons testé le fonctionnement du projet sur deux machines distinctes de réseau. Nous avons réussi à faire les manipulation à travers un pare-feu et sans pare-feu. 
Il suffit de lancer un serveur HTTP sur une machine dans le réseau et accéder à cette machine via son adresse IP locale en précisant le port. 

### Marche avec n’importe quel browser?
Nous avons vérifié si le programme peut tourner sur les différents types de navigateurs . La connexion WebRTC se fait directement entre navigateurs, il est important de savoir sur quel browser il est possible de créer une connexion.

| Browser | Connexion |
| ------ | ------ |
|Firefox| Oui|
|Chrome| Oui |
| IE |Non |

Nous ne pouvons pas utiliser le projet sur le navigateur Internet Explorer. Il est possible de continuer les tests sur d’autres browsers. #### Attention la version de certain navigateur peut empêcher une connexion WebRTC.

### Communication entre browsers différents:

La communication entre les browsers est faisable. Il y a la possibilité de connecter des Noeuds créé sur Chrome à d’autre lancer sur Firefox. Le réseau ainsi fait marche normalement aucun changement n’est notable.

# Evolutions :
 
Pour permettre au projet de devenir un peu plus fiable et robuste , 2 améliorations doivent être envisageables : 
- Réglage du problème de Nom des clients
- La recherche multicritère
Dans un premier, il serait préférable de régler le fait que deux clients peuvent avoir le même nom.
Après faire une recherche sur plusieurs critères c’est à dire qu'une personne qui vend des ingrédients a (un nom , une adresse etc… ). il serait possible qu’un client trouve ce qu’il souhaite à partir d’une adresse. 

[[https://github.com/yassinebj3/GL-WebPeerSXP/blob/master/photos/kad14.PNG|alt=octocat]]

Dans l'exemple , nous avons stocké un objet “Studio” à “Marseille”, la recherche par clé se fera par plusieurs critères, le lieu et le type de logement. Il y aura plusieurs manières d’implémenter le principe de multicritères .

# Amélioration de la GUI :
Sur le manuel d’utilisation expliqué plus haut, nous avons vu une page html avec une interface graphique basique, nous avons alors décidé de rendre cette dernière plus agréable à voir et plus chaleureuse.
Pour cela, nous avons utilisé "bootstrap" sur toute nos pages pour améliorer le côté “front-end”, un template qui regroupe les différents liens et un “footer” qui donne des information sur notre équipe. Oui nous avons ajouté d’autres pages au projet qui sont représentés par:
- Une description du projet qui contient le fonctionnement général du projet.
- Un test de robustesse qui montre les limites du projets et tout ce qui ne va pas.
- Un mode d’emploi pour expliquer les différentes étapes à suivre.

Ces changements ont pour but d’orienter et de mieux expliquer le projet à la génération suivante qui s’occupera de ce dernier, et donc apporter une facilité à résoudre quelques problèmes.
Nous verrons dans ce qui suit quelques captures d’écrans qui montre le résultat obtenu.

# Explication de l’exemple 2
La table de hachage permet de stocker des valeurs à des clés uniques générées à partir d’une chaîne de caractère via l’algorithme de Hachage SHA1 . Cette unicité de clé, restreint l’utilisateur à effectuer une recherche multicritère dans une architecture distribuée et minimise la probabilité de trouver exactement le même mot cherché (marseille != marseilles).
Dans un site d’annonce, vous avez le choix de choisir les méthodes de recherche, soit en utilisant la recherche rapide, soit en parcourant les annonces d’un thème choisi et récupérer les annonces intéressantes. À partir de cette idée et le paradigme de plage d’adresse en réseau qui permet d’identifier à un emplacement exact le domaine d’adresses, nous avons définit des intervalles de numéros pour chaque catégorie de tels sorte l’utilisateur connait le domaine de recherche. En fait, la restriction en des sous-domaines et l’abstraction à des niveaux encore plus bas, affine le résultat et augmente la précision sur l’objet cherché.
Ainsi dans cette implémentation, nous avons réglé le problème d’écrasement des clés en stockant les annonces qui utiliseront le même numéro.
### Publication d’une annonce :
Notre système stocke des clés aléatoires qui appartiennent à l’intervalle des numéros correspondants au thème et au sous-thème choisis :
#### Exemples : Education [1..20] à Livres [1..10] && Universités [11..20]

### Recherche d’une annonce : 
L’utilisateur doit obligatoirement choisir le thème et le sous thème de recherche qui restreindront l’intervalle de recherche. Dans le cas où il y en a plusieurs annonces par clés , elles seront toutes affichées.
### Explication du code : 
lorsque l’utilisateur choisit une catégorie parmi la liste  , un script active une deuxième liste de sous-catégorie dépendante de la catégorie choisie :

```sh 
<script>
               $(function () {
                   $("#sous_categorie1").chained("#categorie");
               });
  </script>
```
lors de la publication , il récupère l’index de liste et lance une fonction random() pour chaque catégorie et sous-catégorie : 

```sh 
document.querySelector('#put').addEventListener('submit', function (e) {
  // Prevent page refresh
  e.preventDefault();
  var element3="";
  var element;
  var element2;
  if (document.getElementById("categorie").selectedIndex == "0") {
    if (document.getElementById("sous_categorie1").selectedIndex == "0"){
  var key_string = "E"+Math.floor((Math.random() * 10) + 1);}
    else {var key_string = "E"+Math.floor((Math.random() * 10) + 11);}
}
```
Lors de la recherche et selon les catégories et les sous-catégories choisies, nous limitons la possibilité à l’utilisateur d'entrer des numéros qui n’appartiennent pas à l’intervalle définis.

```sh 
  $('#sous_categorie').change(function () {
    if (this.value == "1") {
        $('#cherche').prop({
            'min': 1,
            'max': 10
        });
    }
    if (this.value == "2") {
        $('#cherche').prop({
            'min': 11,
            'max': 20
        });
    }
```
Afin d’éviter l’écrasement des valeurs qui auront le même clés , nous avons invoqué la fonction get qui permet de chercher la valeur de la clé . lorsque il trouve la valeur , il récupère cette ancienne valeur et l’ajoute à la nouvelle saisis et qui sera stocké suite à l’appel de put
```
 node.get(key_string, function(err, value) {
    if(err) {
       node.put(key_string, value_string, function(err) {
      if(err) {
      $('#putdiv').html('<br><label><font color="red">Annonce non publiée</font></label>'); 
      return;
    }
    $('#putdiv').html('<br><label><font color="green">Annonce publiée</font></label>'); 
  });
      return;
    }
     value_string= value_string+"---"+value;
     node.put(key_string, value_string, function(err) {
    if(err) {
    $('#putdiv').html('<br><label><font color="red">Annonce non publiée</font></label>');
      return;
    }
    $('#putdiv').html('<br><label><font color="green">Annonce publiée</font></label>'); 
  });
    
  });
```
### Avantages :
- Augmenter la probabilité de trouver une annonce dans le réseau
- Structurer la table de hachage à des intervalles qui correspondent à des thèmes
- Avoir des connaissances sur le domaine et le sous domaine de recherche
### Inconvénient :
- Limite la recherche par valeurs et l’accès par valeur
### Améliorations possibles : 
- Ajouter plusieurs niveaux d’abstractions
- Recherche par Tags


# Manuel d’utilisation de l’exemple 2 : 
1- Lancer un nœud et  connecter deux nœuds entre eux
[[https://github.com/yassinebj3/GL-WebPeerSXP/blob/master/photos/kad15.PNG|alt=octocat]]
2- Publier une annonce en choisissant une catégorie et une sous-catégorie
[[https://github.com/yassinebj3/GL-WebPeerSXP/blob/master/photos/kad16.PNG|alt=octocat]]
3-Chercher les annonces selon la catégorie et sous-catégorie choisis
[[https://github.com/yassinebj3/GL-WebPeerSXP/blob/master/photos/kad17.PNG|alt=octocat]]

NB : Nous avons utilisé des petits intervalles dans le but de tester le fonctionnement , vous pouvez modifier les intervalles dans les fonctions random() : 

```sh
document.querySelector('#put').addEventListener('submit', function (e) {
  // Prevent page refresh
  e.preventDefault();
  var element3="";
  var element;
  var element2;
  if (document.getElementById("categorie").selectedIndex == "0") {
    if (document.getElementById("sous_categorie1").selectedIndex == "0"){
  var key_string = "E"+Math.floor((Math.random() * 10) + 1);}
    else {var key_string = "E"+Math.floor((Math.random() * 10) + 11);}
}
 if (document.getElementById("categorie").selectedIndex == "1") {
   if (document.getElementById("sous_categorie1").selectedIndex == "0"){
  var key_string = "S"+Math.floor((Math.random() * 10) + 21);}
    else {var key_string = "S"+Math.floor((Math.random() * 10) + 31);}
}
 if (document.getElementById("categorie").selectedIndex == "2") {
   if (document.getElementById("sous_categorie1").selectedIndex == "0"){
  var key_string = "L"+Math.floor((Math.random() * 10) + 41);}
    else {var key_string = "L"+Math.floor((Math.random() * 10) + 51);}
}

 if (document.getElementById("categorie").selectedIndex == "3") {
  if (document.getElementById("sous_categorie1").selectedIndex == "0"){
  var key_string = "L"+Math.floor((Math.random() * 10) + 61);}
    else {var key_string = "L"+Math.floor((Math.random() * 10) + 71);}
}
)};
```
### TODO List : 
- S'assurer de l'unicité des noeuds 
- trouver un mécanisme d'invitation pour se connecter au réseaux
- Essaye de corriger le maximum d'erreurs 
- trouver un mécanisme efficace pour la recherche multicritère 
- Intégration du projet dans SXP 

### Conseils : 
- Avant d'entrer dans les détails de l'implémentation , comprenez bien le mécanisme de   WebRTC / Peer2Peer / DHT / Kademlia / Chord
- faire une recherche sur les nouveaux projets qui ne figurent pas dans la liste 
- tester le projet kad-webrtc 
- bien comprendre les erreurs et les analyser 
- faire des tests boites noires 
- bien lire notre documentation et l'affiné :) 
- Commencer par concevoir des solutions qui minimisent les erreurs. 






