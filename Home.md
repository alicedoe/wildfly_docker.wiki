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

## <a name="wildflydocker">Docker Wildfly</a>

## <a name="apirest">Api REST</a>