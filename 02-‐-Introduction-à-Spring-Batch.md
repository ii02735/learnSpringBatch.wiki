**Spring Batch est :**

- Un framework open-source léger pour concevoir **des applications batch en Java**

- Il a été conçu à partir du Framework Spring, et donc fonctionne à partir de la **JVM**

![image](https://github.com/ii02735/learnSpringBatch/assets/33719388/0d49da27-1e87-4a11-ba74-7f4b1e777e30)

- Il permet de faciliter l'écriture d'applications Batch

- Il fournit des solutions à des problèmes que l'on peut rencontrer en écrivant des applications batch à la main

**Spring Batch n'est PAS :** un framework de **planification**

## Fonctionnalités de Spring Batch

- Gestionnaire **d'état** : ce qui permet de récupérer l'état d'un **Job**

- Gestion **des erreurs**, si un Job a échoué dans son exécution : 

  - *Skip* : passer le Job qui n'a pas fonctionné
  - *Restart* : redémarrer l'endroit du job qui a échoué
  - *Retry* : redémarrer tout le Job en précisant le nombre de fois

- **Sacabilité** : Spring Batch fournit plusieurs options pour faire de la scalabilité, que ce soit dans une seule ou multiple JVMs.

- **Lecteurs et auteurs (*Readers and Writers*)** :

  - Spring Batch fournit déjà des Readers et Writers pour intéragir avec des jeux de données populaires : 
    
    - *FlatFileItemReader*, *FlatFileItemWriter* : pour les fichiers CSV
    - *JdbcCursorItemReader*, *JdbcBatchItemWriter* : pour les bases de données relationnelles
    - *JsonItemReader*, *JsonFileItemWriter* : pour les fichiers JSON
    - *KafkaItemReader*, *KafkaItemWriter* : pour Kafka

Chaque Reader implémente l'interface *ItemReader*, et chaque Writer implémente l'interface *ItemWriter*

![image](https://github.com/ii02735/learnSpringBatch/assets/33719388/f8aba472-31f7-42a4-90de-eb2202fe4626)

Il existe une **3ème intereface**, **ItemProcessor** : qui va contenir la **logique de traitement**.

- **Gestion des transactions**, utile lorsqu'on écrit dans **des bases de données relationnelles (= ACID)**

Exemple :  

On bénéficie d'un très gros **fichier XML**, et l'on souhaite le traiter pour ensuite y écrire dans une base de données.
Plutôt que de le traiter en une **seule fois**, on peut demander de faire un traitement par **lot / chunk** pour veiller à la **cohérence des données à l'insertion dans la base**.

Si quelque chose se passe mal dans **l'écriture d'un chunk**, il n'est pas **commit**, car il s'agit d'une **transaction**.

## Concepts basiques de Spring Batch

### Job

- Un Job représente **le flux entier** de ce qui sera exécuté dans le processus de batch

- Un Job peut être composé d'une ou plusieures **étapes** qui seront exécutés dans l'ordre

![image](https://github.com/ii02735/learnSpringBatch/assets/33719388/745c95ef-7a59-4e60-b3a8-4f0087ae782d)

### Étape

- Une étape est une **unité de travail**

- Il représente une phase **indépendante** dans un job batch, mais peut être **lié logiquement** avec d'autres étapes.

![image](https://github.com/ii02735/learnSpringBatch/assets/33719388/95866373-74fa-4d06-955b-790ec4e4fd49)

#### Tasklet

Une Tasklet est un **type d'étape** qui permet d'exécuter une **seule tâche** seulement.

Une tâche de type Tasklet doit implémenter l'interface `Tasklet` (pour la méthode d'exécution `execute()`)

**Des exemples de cas d'utilisation** :

- Pour exécuter une **simple instruction** en base de données (insertion, mise à jour, suppression)
- Envoyer un e-mail
- Préparer des ressources
- Effectuer un nettoyage...

L'exemple de job ci-dessus (*générer un rapport de vente*), pourrait avoir des *Tasklets* comme type d'étapes : 

- La collecte de données est une Tasklet
- La génération de rapport est une autre Tasklet
- Et enfin, l'envoi d'e-mail est une autre Tasklet