#Déploiment automatique avec cloudformation
Le template cloudformation **deploy/handson-lambda.template.json** contient la description de la stack de votre groupe.
 - une lambda
 - une file SQS   
http://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-lambda-function.html
http://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-properties-sqs-queues.html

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