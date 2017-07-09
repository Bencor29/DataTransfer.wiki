
# **Wiki DataTransfert - FR**

## Créer une instance

### Théorie

Le constructeur de la classe est sous le forme:
`new DataTransfert(InetAddress, Integer, TransfertType);`

* `InetAddress` représente l'adresse du serveur (null si on instancie un serveur)
* `Integer` représente le port de connexion
* `TransfertType` représente le type du `DataTransfert` (CLIENT ou SERVER)

### Exemples

    DataTransfert client = new DataTransfert(InetAddress.getByName("subdomain.yourdomain.com"), 29150, TransfertType.CLIENT);
    DataTransfert server = new DataTransfert(null, 29150, TransfertType.SERVER);

## Récupérer les nouvelles connexion

### Théorie

Il vous faudra créer une classe `extends` de `ConnectionEventListener`, vous devrez ensuite créer la méthode `public void onConnection(ConnectionEvent event)`. L'objet `ConnectionEvent` est composé des méthodes suivantes :

* `deny()` Pour refuser la connexion.
* `accept()` Pour accepter la connexion (Déjà accepté par défaut).
* `setAccepted(Boolean)` Pour accepter ou refuser avec un `Boolean`.
* `isAccepted()` Pour savoir si la connexion est accepté.
* `getSocket()` Pour récupérer le Socket du client.
* `getAddress()` Pour récupérer l'adresse du client sous forme de `String`.

### Exemples

    public class EventListener extends ConnectionEventListener {
        
        public static boolean allowConnections = true;
        
        public static void setAllowConnections(boolean allow) {
            allowConnections = allow;
        }

        public EventListener() {
            addListener(this);     // On dit à DataTransfert que cette classe écoute les nouvelles connexions
        }
        
        public void onConnection(ConnectionEvent event) {
            if(!allowConnections)
                event.deny();
        }
    }

## Envoyer des données

### Théorie

La méthode `sendString(String str);` de l'objet `DataTransfert` est applicable aux clients et aux serveurs.

### Exemples

    client.sendString("Je peux me connecter ?");
    server.sendString("Oui, aller viens !");

Ici, un problème survient, la méthode `sendString(String);` sur un serveur envoie l'information à tous les clients connectés! Il faudra donc, pouvoir répondre uniquement à un client, pour cela il faut d'abord lire les données reçues.

## Lire des données reçues

### Théorie

Pour cela, il vous faudra créer une classe implémenté de `TransfertListener`. Vous devez utiliser la méthode `public void receive(ReceivedString received)`. L'objet `ReceivedString` est composé des méthodes suivante :

* `getString()` pour récupérer les données
* `getSocket()` pour vous aider à identifier le client pour les serveurs
* `reply(String)` pour répondre directement

### Exemples


    public class Listener implements TransfertListener {
    
        public static ArrayList<Socket> logeds = new ArrayList<Socket>();
    
        @Override
        public void received(ReceivedString received) {
            String str = received.getString();
            if(str.equals("yourPassword")) {
                received.reply("Mot de passe correct!");
                logeds.add(received.getSocket());
            } else received.reply("Mot de passe incorrect!");
        }
    }

Ici, quand on reçoit une chaine de caractère, on vérifie si c'est "yourPassword" et puis on répond en fonction de si c'est le cas ou non.

## Fermer les connections

### Théorie

Pour les clients il faut utiliser la méthode `closeConnection()` de l'objet `DataTransfert` et pour les serveurs `closeConnections()` du même objet.

### Exemples

Pour les client

    dataTransfert.closeConnection();

Pour les serveurs

    dataTransfert.closeConnections();

### Pour toute question, précision ou bugs à signaler, contacter-moi via l'onglet issues:
### https://github.com/Bencor29/DataTransfert/issues