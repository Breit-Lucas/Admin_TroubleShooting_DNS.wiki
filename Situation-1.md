# Première situtation

## Constatation du problème

Pour identifier le problème je vais d'abord faire un ping à www.google.com depuis la machine du directeur.

![image](https://github.com/user-attachments/assets/4bf072d9-84a6-4ba6-8675-7ce3bef05a12)

Ici la requête échoue.

![image](https://github.com/user-attachments/assets/302daf69-4e84-472c-8d3e-fbd53962bcf0)

De même pour un ping vers www.woodytoys.lab de puis la même machine.

## Symptômes 

* On check si la machine directeur, le resolveur et le SOA ont bien une adresse ip avec "ifconfig".

Machine directeur :

![image](https://github.com/user-attachments/assets/f2a4c105-8d00-42f1-aaa9-59d345966def)

Resolveur : 

![image](https://github.com/user-attachments/assets/6a179aa3-b46d-4398-bf42-1a49144d0d35)

Soa : 

![image](https://github.com/user-attachments/assets/d397ef53-02ba-4b9b-8bb1-ce2fc2b16793)

* Requêtes dig (suite à la correction)

Je vais commencer par faire un dig de la machine direction vers le resolver.

![image](https://github.com/user-attachments/assets/a268b16c-3aaf-4bcd-a7cb-a8fc485c1e50)

On a deux choses intéressantes ici, la première c'est qu'on a pas de réponse. La deuxième c'est que le message d'erreur dit "recursion requested but not available". Il y a donc un lien avec les requêtes récursives. 

Je vais aussi faire un dig vers le soa pour voir que tout est good de ce coté là.

![image](https://github.com/user-attachments/assets/a08b72af-e892-486d-93e6-74ba36d6575c)

Tout est ok.

Le problème est surement dans le fichier de configuration. Mais avant tout ça on peut encore un peu creuser en lançant une **trace wireshark**

* Trace wireshark

Je vais faire une capture wireshark entre le switch et le resolver.

![image](https://github.com/user-attachments/assets/0f8802e0-e137-4280-87b4-245984a0b77f)

Donc on a la confirmation que lors de la réponse de la requête dns envoyée, si on va dans l'onglet dns et ensuite dans les flags. Le flag concernant les requêtes récursives spécifie que la machine direction n'a pas le droit de faire des requêtes récursives.

* Trouver l'endroit du fichier named.conf et verifier son contenu

Il y a une erreur de configuration dans le fichier named.conf du resolver

![image](https://github.com/user-attachments/assets/1a07d315-9283-4eb1-9140-aa131d7809a1)

Le "allow-recursion" est mal configuré, on a 192.168.1.0/24 au lieu de 192.168.0.0/24

## Explication du bug

Le "allow-recursion" détermine les adresses ip autorisées à effectuer des requêtes.
Il autorise donc ici les adresses ip du mauvais réseau.

## Réparation du problème

Je change donc l'adresse ip de 192.168.1.0 ===> 192.168.0.0

![image](https://github.com/user-attachments/assets/75d24f0f-1074-4297-af83-003437926a6d)

## Preuve de fonctionnement

J'ai commencé par un ping www.google.com qui fonctionne maintenant.

![image](https://github.com/user-attachments/assets/86020dcb-1523-47bb-82c7-7a1fe987d590)

Egalement avec un ping www.woodytoys.lab

![image](https://github.com/user-attachments/assets/4613ffba-c8ee-435f-a252-15679eefbf8a)

Ils fonctionnent bien tout les deux.

