## # **Page pour décrire les fichiers de Symfony:**

* assest: stockage des fichiers de styles et de scripts
* bin: commandes de symfony 
* config: configuration des packages
* src: logique de l'application avec les Controllers
* var: cache et logs
* vendor: librairies de composer

**Les commandes utiles:**
`* php bin/console list pour afficher les commandes`
`* symfony console doctrine:database:create`
`* symfony console doctrine:schema:update --force`
`* symfony console make:entity`
`* symfony console make:form`
`* symfony console make:controller`
`* symfony console make:crud`
`* symfony console make:fixtures ProductsFixtures`
`* php bin/console doctrine:fixtures:load --purge-exclusions=user `
  `pour charger les fausse  data. Exclut la table user de la purge de données`