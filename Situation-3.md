# Troisième situation

## Constatation du problème

Comme pour les deux précédentes situations je comme par un ping vers www.google.com et www.woodytoys.lab.

![image](https://github.com/user-attachments/assets/10c9901f-2a53-4fe4-aa35-b1f0b404ebf5)

Pour www.google.com => OK.

![image](https://github.com/user-attachments/assets/0b1824dd-e8b2-4dc6-bbb8-3b1f795069dc)

En revanche pour le www.woodytoys.lab on a la même erreur que dans la situation précédente.

## Symptômes

* Commande dig

Je vais commencer par un dig de la machine direction vers le resolver.

![image](https://github.com/user-attachments/assets/7c8ac436-03e3-4bb3-8b37-a0763a588c1d)

Ici, on n'a aucune réponse. Au lieu de "Answer Section" on reçoit "Authority Section" qui spécifie qu'ici le redirection de la requête par le resolver n'a pas abouti car le nom de domaine mail.woodytoys.lab n'a pas pu être résolu le serveur dns racine.

Et un dig vers le soa.

![image](https://github.com/user-attachments/assets/3efd1fc9-8d63-408b-87c1-ab2db29f916f)

Tout est ok.

* Commande netstat

Je fais un "netstat -nltpu" dans le resolver et le SOA.

![image](https://github.com/user-attachments/assets/acf7acae-7483-4beb-ab32-12b9e891a96e)

Ok pour le resolver.

![image](https://github.com/user-attachments/assets/ddee8c0e-eebf-4339-9ef6-87e3e7ca4cf6)

Ok pour le SOA.

* Capture wireshark

Pour confirmer et visualiser autrement le problème je vais faire une **capture wireshark** entre le switch et le resolver. 

![image](https://github.com/user-attachments/assets/8dc643ed-2493-4dff-bea0-a7dc037dd031)

Ici on voit dans la réponse de la requête "Reply code : No such name" qui justifie le fait que la requête n'abouti jamais. C'est en fait que le resolver ne connait pas le nom de domaine (zone) demandé dans la requête dig que l'on fait. Ducoup on est redirigé vers l'extérieur du réseau.

## Explication du bug

Le problème est donc dans le fichier de configuration du resolver. Vu que les zones ne sont pas configurées les requêtes ne peuvent pas fonctionner.

## Réparation du problème

Il suffit de configurer correctement le fichier de configuration du resolver.

![image](https://github.com/user-attachments/assets/c6a7e314-5cd5-4a5c-8a92-f8d7735389f3)

## Preuve de fonctionnement

On va donc réessayer le ping vers www.woodytoys.lab

![image](https://github.com/user-attachments/assets/05bc25a8-b235-400e-9560-7da1544e8243)

Il fonctionne bien.

On va quand même vérifier en faisant un dig direct et inverse pour être sûr que tout fonctionne.

![image](https://github.com/user-attachments/assets/dda63c04-fee3-4d5d-ba80-0fd1e0530745)

![image](https://github.com/user-attachments/assets/6c9eabfc-56c7-40d2-bec1-7a546f615c07)

Ils sont tout les deux ok.
