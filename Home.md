# Porjet WildFly - JavaEE - Hibernate - Rest : Manuel d'exploitation

Petit wiki de référence pour ne rien oublier, le but de ce projet créer une application basé sur des containers dockers : 
- Container WildFly : backend API rest / Hibernate
- Container MariaDB : la base de donnée
- dans un futur proportionnel en temps aux misères que je rencontrerais un frontend en Angular 5 (si ça ce trouve d'ici là on en sera au 8 ...)

0. [Docker MariaDB](#mariadbdocker)
1. [Docker Wildfly](#wildflydocker)
2. [Api REST](#apirest)

## <a name="mariadbdocker">Docker MariaDB</a>

```docker run --name mariadb-container -v /opt/mariadb:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=rootpassword -d mariadb-utf8:latest```

Rien de sorcier ici on créé un container que l'on nommera ```mariadb-container``` on ajoute un volume afin de ne pas perdre le contenu de la base quand on éteins le container ```/opt/mariadb:/var/lib/mysql``` il faut paramétrer un mot de passe root ```MYSQL_ROOT_PASSWORD=rootpassword``` et ensuite indiquer le nom de l'image sur laquelle on se base ```mariadb-utf8:latest```

Une fois le container en route il faut créer une base dbschema vu que le container wildfly tentera de s'y connecter par la suite.

## <a name="wildflydocker">Docker Wildfly</a>

Nous allons créer une image docker personnalisée qui correspondra à nos besoins afin de nous baser dessus pour faire notre container. Pour cela nous avons besoins : 
- un fichier Dockerfile : wildfly/
- un fichier entrypoint afin de créer notre propre script d'entrypoint : wildfly/bin/ ce fichier sert à créer des variables qui récupère les informations de la base de donnée indiqué dans le Dockerfile cela évite de les répéter
- un fichier script ainsi que le fichier cli de config pour paramétrer la connexion à la BDD dans wildfly
- le jar driver pour la connexion à la base MariaDB ainsi que le fichier module.xml comprenant la comprenant l'import des module pour gérer le javax et le drivers mariaDB : modules/system/layers/base/org/mariadb/driver/main/
ainsi que des divers fichiers/scripts nécessaires à cette personnalisation, tout se trouve dans le répertoire wildfly.

Via la commande ```docker build --tag=wildfly-image .``` nous créons notre image puis nous créons le container via ```docker run --name wildfly-cont -it wildfly-image```

Pour récupérer l'ip du container : ```docker inspect -f '{{ .NetworkSettings.IPAddress }}' nomducontainer```

## <a name="apirest">Api REST</a>