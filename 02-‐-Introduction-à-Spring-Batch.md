**Spring Batch est :**

- Un framework open-source léger pour concevoir **des applications Batch en Java**

- Il a été conçu à partir du Framework Spring, et donc fonctionne à partir de la **JVM**

![image](https://github.com/ii02735/learnSpringBatch/assets/33719388/0d49da27-1e87-4a11-ba74-7f4b1e777e30)

- Il permet de faciliter l'écriture d'applications Batch

- Il fournit des solutions à des problèmes que l'on peut rencontrer en écrivant des applications Batch à la main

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