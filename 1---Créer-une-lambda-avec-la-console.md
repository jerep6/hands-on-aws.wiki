# Connexion à la console AWS
https://affiliate-poc.signin.aws.amazon.com/console  
Identifiants : donnés le jour J

/!\ Positionnez-vous sur la région Frankfurt (en haut à droite)
![Région Frankfurt](https://github.com/jerep6/hands-on-aws/blob/master/images/aws-console-frankfurt.png)

# Création de la lambda
Cliquer sur les liens adéquats pour créer une lambda.  
![Console AWS](https://github.com/jerep6/hands-on-aws/blob/master/images/aws-console.png)

## Étape Select blueprint
Choisissez *hello-world* (version Node.js)

## Étape Configure triggers
Ne mettez aucun trigger. Cliquez simplement sur "Next"

## Étape Configure function

**Name :** Nom de la function.  
**Runtime :** Langage de la lambda  
**Lambda function code :** https://docs.aws.amazon.com/fr_fr/lambda/latest/dg/nodejs-prog-model-handler.html  
Editez le code dans le navigateur.  
**Handler :** Fonction déclenchée par AWS. Correspond au nom de "exports.handler". La valeur "Index" étant par défault le nom du fichier JS généré par l'éditeur en ligne  
**Lambda function handler and role** : Choisissez le rôle *hands-on*


## A tester
 - Créer un événement personnalisé et afficher sa valeur.
 - Afficher les informations du paramètre *context*
 - setTimeout supérieur au timeout de la Lambda
 - Aller voir les logs générés par votre Lambda. Monitoring > View logs in CloudWatch
