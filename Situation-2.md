# Deuxième situation

## Constatation du problème

Comme pour la première je commence avec les deux pings de www.google.com et www.woodytoys.lab

![image](https://github.com/user-attachments/assets/e1cb4fa0-8201-49b2-887a-164ec07d137c)

Celui pour www.google.com fonctionne bien.

![image](https://github.com/user-attachments/assets/830cfcdb-35d3-45b6-9e60-42e6243dae14)

En revanche celui pour www.woodytoys.lab n'a lui pas fonctionné.
On a l'erreur "Name or service not known"

## Symptômes


Je fais directement une **Capture Wireshark** en commencant par une requête ICMP par un ping du resolver => SOA.
Celle-ci fonctionne. 

![image](https://github.com/user-attachments/assets/3c045085-50b0-43ad-843b-5c1504271718)

En revanche quand je teste un dig accompagné de @ qui permet de spécifier l'adresse du serveur vers lequel on veut faire le requête. 

J'ai ce résultat qui est très intéressant : 

![image](https://github.com/user-attachments/assets/fa673730-f497-49be-ac41-3e1488f7e3c7)

Il nous dit qu'aucun serveur n'a pu être atteint. Je vais donc voir dans ma capture Wireshark. Et on peut voir que c'est le port qui ne permet de faire la requête (port 53).

![image](https://github.com/user-attachments/assets/c5a155c3-cc3f-4ab7-b53b-74935d09a3bb)


Je vais donc aller faire un netstat -nltpu dans le resolver pour vérifier les différentes connexions réseaux et ports ouverts.

![image](https://github.com/user-attachments/assets/46e80e26-74dc-4e3f-a794-16d48ec06d30)

Ici, à première vu tout est ok. Il écoute sur des ports TCP comme UDP.
Je fais la même chose mais sur le SOA cette fois-ci.

![image](https://github.com/user-attachments/assets/e8d43dcd-7b31-4064-8fd0-54bd3a9ed70f)

Et voilà où est le problème. Il est aussi en écoute sur les bon ports mais par sur le port 53 de 192.168.0.3. Ce qui empêche la requête dig de fonctionner.


Je vais aller regarder dans le fichier de configuration du SOA. 

![image](https://github.com/user-attachments/assets/92255213-4977-4a5e-b075-05ad8623329f)

Et ici, il n'écoute bien que sur 127.0.0.1 qui est son adresse de bouclage.

Et aussi petite vérification du fichier de configuration mais du resolver cette fois-ci.

![image](https://github.com/user-attachments/assets/6b1ec66d-d283-49c0-92ec-d91aaf50a488)

Et il manque ici le "forward only;" dans les deux zone directe et inverse.


## Explication du bug

Le bug vient donc du fait que le SOA n'écoute pas sur l'adresse 192.168.0.3 alors que c'est là que le resolver lui envoie la requête.

Et donc également l'oubli du "forward only;" pour les deux zones directe et inverse de woodytoys.lab

## Réparation du problème

On va donc d'abord aller régler le problème d'écoute du SOA en changeant la valeur de "listen-on" en 127.0.0.1 => any.

![image](https://github.com/user-attachments/assets/0f193b39-4948-4d4f-85a8-daabe4aff07d)

Ensuite on s'occuper d'ajouter les "forward only;" dans les deux zones.

![image](https://github.com/user-attachments/assets/5f31c921-9b67-4790-bec5-82d316bf7c5e)


## Preuve de fonctionnement

Tout d'abord je vais vérifier le SOA en faisant un "netstat" pour vérifier si il écoute bien l'adresse 192.168.0.3. Et c'est bien le cas.

![image](https://github.com/user-attachments/assets/dff27cee-fb9d-4235-af24-73aa89de6e0a)

Et donc maintenant depuis la machine directeur je réessaye de faire un dig en direct et en inverse.

![image](https://github.com/user-attachments/assets/6ec0bed2-a9cf-42ca-891b-3f61fdfb1dcd)

![image](https://github.com/user-attachments/assets/0d89e3e6-5dff-49ee-8dd5-fba9d63b63c2)

Ils fonctionnent bien tout les deux. 
