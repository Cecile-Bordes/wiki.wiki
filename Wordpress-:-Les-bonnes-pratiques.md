# Wordpress : Les bonnes pratiques

MariaDB 10.3 download : [https://downloads.mariadb.org/mariadb/](https://downloads.mariadb.org/mariadb/)
WampServer avec MariaDB 10.3.23 ici : [https://www.wampserver.com/download.php](https://www.wampserver.com/download.php)

## Installer Wordpress en local : 

Installer wampserver avec la version MariaDB 10.3.23
Aller sur [http://localhost/phpmyadmin/](http://localhost/phpmyadmin/) et choisir le serveur MariaDB


[https://wikiclic.com/installer-wordpress-en-local/](https://wikiclic.com/installer-wordpress-en-local/)
[https://fr.wordpress.org/download/](https://fr.wordpress.org/download/)

wamp : clic droit outils>inverser SGBD par défaut MariaDB

[http://127.0.0.1](http://127.0.0.1)

Thème Gillion installé
Gillon > Import Démo > One Click Demo Install
Apparence > Import Demo Data > Magazine

### Plugin

1. js_composer ([#1 WordPress Page Builder Plugin - WPBakery Page Builder](https://wpbakery.com/checkout/))
2. slider revolution
3. One Click Demo Import : permet d’importer des styles de thèmes de Gillion)
4. WP SMUSHIT optimisation des images [https://wordpress.org/plugins/wp-smushit/](https://wordpress.org/plugins/wp-smushit/)
5. W3 Total Cache afin de minifier le code et de faire de la mise en cache https://wordpress.org/plugins/w3-total-cache/

Miniorange SAML [https://fr.wordpress.org/plugins/miniorange-saml-20-single-sign-on/](https://fr.wordpress.org/plugins/miniorange-saml-20-single-sign-on/)


### Extensions

* Google Tag Manager for Wordpress
* Wordfence Security

## Problème HTTPS

Si en local ou en preprod le site ne fonctionne pas à cause de l'https 
Sur chrome aller à cette adresse [chrome://net-internals/#hsts](chrome://net-internals/#hsts)
Tout en bas dans la partie Delete domain security policies renseigné le nom de domaine 

Cliquer sur le bouton delete

source : [https://stackoverflow.com/questions/25277457/google-chrome-redirecting-localhost-to-https](https://stackoverflow.com/questions/25277457/google-chrome-redirecting-localhost-to-https)

## Sécurité

Pour renforcer la sécurité du BO du site, deux plugins : 
* Wordfence pour éviter les logins en force brute, scan les malwares, ajout du login en 2FA, etc
* Hide my WP pour masquer certains éléments qui pourrait montrer la vulnérabilité du CMS comme la version et de modifier l'accès au BO, à présent pour se logger sur le BO il faut passer par .../XXX-login et l'url du BO est à présent .../XXX-admin .
Si jamais il se passe un problème lors du login, il est possible de désactiver la redirection avec l'url .../wp-login.php?hmw_disable=324626

## Partage sur les réseaux sociaux

[https://cards-dev.twitter.com/validator](https://cards-dev.twitter.com/validator)

[https://www.linkedin.com/post-inspector/](https://www.linkedin.com/post-inspector/)

 

## Optimisation des visuels

[https://kraken.io/web-interface](https://kraken.io/web-interface)

## Optimisation des css

minify css : [https://www.freeformatter.com/css-minifier.html](https://www.freeformatter.com/css-minifier.html)

les .min.css sont chargées dans le code source du site corpo.
Modifier les css sources qui sont dans les dossiers attribués puis reminifier le fichier qui sera lu directement. Exemple fait avec fcms.css et fcms.min.css

