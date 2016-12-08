# Récupérer le projet
````
git clone https://github.com/jerep6/hands-on-aws.git
````

Dans le fichier **common/config.js**, changez la variable *TP_GROUP_NAME* en fonction du nom de votre groupe.  
Cela servira à :
- nommer vos stack cloudformation
- retrouver vos logs


## Upload du fichier sur S3
Un fichier contenant une liste de 23 POI est disponible dans le repository. Le but sera de le lire avec une lambda. Pour cela nous allons le déposer sur S3 dans le bucket **michelin-hands-on**.
 - Créer un "dossier" pour votre groupe. En réalité, S3 ne dispose pas de notion de dossier. C'est juste une représentation visuelle des éléments du path.
 - Uploader le fichier dans le bucket


## Création de la file de message SQS
La Lambda aura pour but d'envoyer les POI dans SQS. 1 message SQS = 1 POI.  
Nous allons créer une file par groupe de travail à l'aide de la console.
![Création SQS](https://github.com/jerep6/hands-on-aws/blob/master/images/sqs-create.png)

**Visibility timeout :** Délai pendant lequel le message ne sera plus visible des autres consommateurs.
http://docs.aws.amazon.com/fr_fr/AWSSimpleQueueService/latest/SQSDeveloperGuide/AboutVT.html  
**Delivery Delay :** Une fois mis dans la file de messages, délai avant lequel le message sera visible  
http://docs.aws.amazon.com/fr_fr/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-delay-queues.html  
**Receive Message Wait Time :** Temps d'attente maximum durant lequel le consommateur attend avant de recevoir une réponse vide.



Graphes logmatic à tracer
Nbre d'exécution par groupe
Temps de traitement par groupe