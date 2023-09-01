## # **Page pour décrire les fichiers de Symfony:**

* assest: stockage des fichiers de styles et de scripts
* bin: commandes de symfony 
* config: configuration des packages
* src: logique de l'application avec les Controllers
* var: cache et logs
* vendor: librairies de composer

**Les commandes utiles:**
* `php bin/console list 
   pour afficher les commandes`
* `symfony console doctrine:database:create `
  pour créer une base de données
* `symfony console doctrine:schema:update --force`
  pour mettre à jour les modifications
* `symfony console make:entity`
  pour créer une entité = table qui va être créer avec ces paramètres
  exemple : table user avec les paramètres age, nom, prenom etc ... 
* `symfony console make:form`
  création d'un formulaire comme un formualaire de connexion
* `symfony console make:controller`
  création d'un controller = partie intérmédiaire entre la vue et le model
* `symfony console make:crud`
  actions create, read, update, delete
* `symfony console make:fixtures ProductsFixtures`
   pour créer des fausses données pour les Produits
* `php bin/console doctrine:fixtures:load --purge-exclusions=user `
  pour charger les fausse  data. Exclut la table user de la purge de données