Lodash : https://lodash.com/docs/  
AWS SDK : http://docs.aws.amazon.com/AWSJavaScriptSDK/latest/  


**Log du temps d'exécution des fonctions**
````
const timerFct = new StopWatch();
logger.debug(`Log message`, _.assign({etape: "nom_etape", durationFct: timerFct.elapseTime()}, logMetadata));
````
