# Graphe 1 - Nombre de messages envoyés à SQS
![Graphe](https://github.com/jerep6/hands-on-aws/blob/master/images/logmatic-graph1.png)

Indices  
**Recherche :** label:hands-on-group1 "Send to SQS OK"
**Type :** StatCard  
**Field :** count.sum  

[Solution](https://github.com/jerep6/hands-on-aws/blob/master/images/logmatic-graph1-solution.png)

# Graphe 2 - Champs en erreur avec les POI concernées
![Graphe](https://github.com/jerep6/hands-on-aws/blob/master/images/logmatic-graph2.png)

Indices  
**Recherche :** label:hands-on-group1 "not valid"  
**Type :** Table  
**Field :** Error - fields & Message ID   

[Solution](https://github.com/jerep6/hands-on-aws/blob/master/images/logmatic-graph2-solution.png)


# Graphe 3 - Temps de traitement des fonctions
![Graphe](https://github.com/jerep6/hands-on-aws/blob/master/images/logmatic-graph3.png)

Indices  
**Recherche :** label:hands-on-group1 -custom.etape:lambda-end  
**Type :** Marimekko  
**Field :** etape  
**Metric :** DurationFct  

[Solution](https://github.com/jerep6/hands-on-aws/blob/master/images/logmatic-graph3-solution.png)


# Graphe 4 - Groupes ayant le temps de traitement le plus élevé
![Graphe](https://github.com/jerep6/hands-on-aws/blob/master/images/logmatic-graph4.png)

Indices  
**Recherche :** "Lambda execution time"  
**Type :** Leaderboard  
**Metric :** DurationFct (avg) 

[Solution](https://github.com/jerep6/hands-on-aws/blob/master/images/logmatic-graph4-solution.png)
