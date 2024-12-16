### Vandermeulen Arnaud 2TM1 13/12/2024
### Hertmans Mathéo 2TL1

# Cas 1 :

## Identification du problème coté client :

- nous effectuons un "links http://www.woodytoys.lab" qui nous renvoie la page d'acceuil du site web (www) (fig 1.1). Le retour est donc normal et nous pouvons donc confirmer la connexion avec le serveur web.
- Ensuite nous effectuons un "links http://blog.woodytoys.lab". Celui-ci nous renvoie encore la page d'acceuil du Web (www) (fig 1.1), ce qui est anormal puisque la page d'acceuil du blog devrait s'afficher à la place.

![1 links www](https://github.com/user-attachments/assets/40ec4ac0-8b52-4726-8579-12a817926061) fig 1.1

## Collecte des symptômes :

- Pour bien vérifier le bon fonctionnement de l'environnement, nous faisons un "dig blog.woodytoys.lab" (fig 1.2) qui renvoient bien un RR CNAME du blog au www.woodytoys.lab et un RR A qui pointe bien le www à l'IP 192.168.0.4
- Vu qu'uniquement la page web www s'affiche pour le client même quand on fait une requête pour le blog de woodytoys, nous allons effectuer la commande "netstat -nltp" (fig 1.3) sur le serveur WEB afin de voir sur quelle interface et port le serveur écoute.
La commande nous dit qu'Apache2 écoute sur toutes les adresses ip mais sur 2 ports, le 80 ET le 8000.
- Pour vérifier si le blog est potentiellement configuré sur le port 8000, nous faisons un "links http://blog.woodytoys.lab:8000" depuis la machine de la direction (fig 1.4). Ce qui nous renvoie bien la page du blog.
- Pour aller encore plus loin, nous essayons un "links http://www.woodytoys.lab:8000" qui nous renvoie de la même manière, la page du blog(fig 1.4) au lieu du www.
- Maintenant nous faisons un "apache2ctl -S" (fig 1.5) sur le serveur Web, ce qui pourrait nous montrer de manière résumée, la config du serveur. Et nous voyons donc que le Vhost www est configuré sur le port 80 mais que le blog est lui configuré pour écouter sur le port 8000.

![2 dig blog](https://github.com/user-attachments/assets/3c118561-ef08-4716-b45d-f1437b7bc2b0) fig 1.2

![3 netstat -nltp](https://github.com/user-attachments/assets/64bf8158-d339-4876-9071-048b4370ffd7) fig 1.3

![4 links blog8000](https://github.com/user-attachments/assets/5e4bdb9f-302a-4612-a1fa-b5f4b5ebc302) fig 1.4

![5 ctl -S](https://github.com/user-attachments/assets/de26dab9-5a1f-401b-b104-704ff8fea4c5) fig 1.5

## Description du problème
- Le serveur est

## Proposition de solution