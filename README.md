# DBT Hello World project
## Installation 
```sh
python3 -m venv venv
source venv/bin/activate
python -m pip install dbt-core dbt-postgres dbt-trino
alias dbt='./venv/bin/dbt' 
cd deploy
docker compose up -d
cat .env
```


## Test des connexions Trino
Les connexions Trino sont nommées des catalogs. Chaque fichier dans le dossier deploy/trino_catalogs monté dans Trino sous le répertoire /etc/trino/catalog est un catalogue.  Pour afficher les données du schéma public dans la base de données spike_postgres_data via le catalogue spike_source, lancer les commandes :

docker  exec -it dbt_trino trino

SELECT * FROM spike_source.public.addresses;


## Configurer le profile DBT pour utiliser Trino
Puisque DBT ne travaille qu'avec un seul profile à la fois, il faut configurer le profile cible dans lequel les données de transformation seront insérées.
Dans notre cas, avec les configs Trino, c'est le catalog spike_destination

## Models DBT
DBT ne s'occupe que de la transformation dans la chaine ELT . DBT ne se connecte qu'à une seule source de données à la fois. Ceci implique que les données à transformer 
doivent  déjà être présente. On peut définir plein de  profiles (chaines de connexion à des sources de données) dans me fichier $HOME/.dbt/profiles.yml ou dans le répertoire dans lequel la cli dbt est lancée mais un seul profile sera utilisé. Le profile utilisé est mentionné dans le fichier de configuration dbt_project.yml.
Un projet dbt se créé avec la command dbt init . Les autres commandes utiles sont :

- dbt debug : montre la version de dbt ainsi que les adapters (postgres, trino, snowflakes, etc) installés
- dbt test : lances les tests
- dbt run : exécute les modèles de transformations.

DBT fait les transformations via les instructuons sql et yaml du dossier models (par défaut).
Les données brutes à transformer sont les sources et sont définit dans des fichiers yaml dans le dossier models. 
Dans notre exempleavec Trino notre source de données a été décrite dans  models/raw_data_sources.yaml.
La transformation (juste un INSERT dans une autre base de données) est faite dans models/marts/data_address.sql .
NB :
- Les noms des fichiers sql de transformation deviennent les noms des tables ou des views dans la source de destinationa (notion de matérialisation)
- L'adaptateur Trino ne supporte pas les views

## Urls
Adminer :
- url :  http://localhost:48082/?pgsql=postgres&username=postgres&db=spike_postgres_data&ns=public
- mdp : postgres

Trino :
- url http://localhost:48080/ui
- user: admin


## Next Steps :
- Déployer le projet DBT via un DAG Airflow sur k8s en utilisant KubernetesExecutor : https://airflow.apache.org/docs/apache-airflow-providers-cncf-kubernetes/stable/kubernetes_executor.html
- Clarifier les Wokflows de dev du Data Analyst de la dev à la prod (livrable image docker du projet DBT, ainsi que le DAG pour orchertrer le pipeline)
- Clarifier la disponibilité des données Csuite v1 ainsi que leurs environnements (les paramètres  de connexions)

## Piste d'archi 1 :
![alt text](archi-dbt-airflow-k8s-piste-1.png "Architecture à tester")


## Documentation :
https://docs.getdbt.com/docs/core/pip-install#using-virtual-environments
https://trino.io/docs/current/installation/containers.html
https://www.databasyx.com/blogs/different-types-of-materialization-in-dbt
https://docs.getdbt.com/docs/build/materializations

