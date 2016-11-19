
# **Wiki DataTransfert - FR**

## Créer une instance

### Théorie

Le constructeur de la classe est sous le forme:
`new DataTransfert(InetAddress, Integer, TransfertType);`

* InetAddress représente l'adresse du serveur (null si on instancie un serveur)
* Integer représente le port de connexion
* TransfertType représente le type du DataTransfert (CLIENT ou SERVER)

### Exemples :

    DataTransfert client = new DataTransfert(InetAddress.getByName("subdomain.youdomain.com"), 29150, TransfertType.CLIENT);
    DataTransfert server = new DataTransfert(null, 29150, TransfertType.CLIENT);

## Envoyer des données

### Théorie

La fonction `sendString(String str);` de l'objet DataTransfert est applicable aux clients **ET** aux serveurs.

### Exemples :

    client.sendString("Je peux me connecter ?");
    server.sendString("Oui, aller viens !");

Ici, un problème survient, la fonction `sendString` sur un serveur envoie l'information à tous les clients connectés! Il faudra donc, pouvoir répondre uniquement à un client, pour cela il faut d'abord lire les données reçues.

## Lire des données reçues

### Théorie

Pour cela, il vous faudra créer une classe implémenté de TransfertListener. Vous devez utiliser la fonction `public void receive(ReceivedString received)`. Cet objet est composé des fonctions suivante :

* `getString()` pour récupérer les données
* `getSocket()` pour vous aider à identifier le client pour les serveurs
* `reply(String)` pour répondre directement

### Exemples :

On imagine que nous sommes dans la fonction `receive(ReceivedString received)` dans un objet implémenté de TransfertListener.

    String str = received.getString();
    if(str.equals("yourPassword")) {
        received.reply("Mot de passe correct!");
        logeds.add(received.getSocket());
    } else received.reply("Mot de passe incorrect!");

Ici, quand on reçoit une chaine de caractère, on vérifie si c'est "yourPassword" et puis on répond en fonction de si c'est le cas ou non.