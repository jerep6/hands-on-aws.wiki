#Code
## Récupérer le projet
````
git clone https://github.com/jerep6/hands-on-aws.git
````

Dans le fichier **common/config.js**, changez la variable *TP_GROUP_NAME* en fonction du nom de votre groupe.  
Cela servira à :
- nommer vos stack cloudformation
- retrouver vos logs

## Documentation
Lodash : https://lodash.com/docs/  
AWS SDK : http://docs.aws.amazon.com/AWSJavaScriptSDK/latest/  


**Log du temps d'exécution des fonctions**
````
const timerFct = new StopWatch();
logger.debug(`Log message`, _.assign({etape: "nom_etape", durationFct: timerFct.elapseTime()}, logMetadata));
````

#Déploiment automatique avec cloudformation
Le template cloudformation **deploy/handson-lambda.template.json** contient la description de la stack de votre groupe.
 - une lambda
 - une file SQS   
http://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-lambda-function.html  
http://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-properties-sqs-queues.html

Avant de lancer le script, configurer les éléments suivants :
 * le rôle
 * la mémoire
 * le runtime
 * le timeout

Le script **deploy-lambda.js** se charge de créer et d'uploader le zip de la lambda, puis de renseigner les paramètres de la stack et enfin de lancer la création de cette stack avec le SDK AWS.

**Pour déployer automatiquement**
````
cd deploy
npm i
node deploy-lambda.js
````

#Tester sur AWS
Configurer l'événement avec les données de votre groupe
![event lambda](https://github.com/jerep6/hands-on-aws/blob/master/images/aws-lambda-event.png)