# Troisième situation

## Constatation du problème

Comme pour les deux précédentes situations je comme par un ping vers www.google.com et www.woodytoys.lab.

![image](https://github.com/user-attachments/assets/10c9901f-2a53-4fe4-aa35-b1f0b404ebf5)

Pour www.google.com => OK.

![image](https://github.com/user-attachments/assets/0b1824dd-e8b2-4dc6-bbb8-3b1f795069dc)

En revanche pour le www.woodytoys.lab on a la même erreur que dans la situation précédente.

## Symptômes

Je vais vérifier les fichiers de configuration du resolver et du SOA.

Je check dans le resolver : 

![image](https://github.com/user-attachments/assets/a75dc25e-b041-4acb-979c-40d7b2f0d085)

Ici il manque la configuration direct et inverse des zones.

Et dans le SOA c'est ok.

![image](https://github.com/user-attachments/assets/edf4ea6f-7b95-4be5-a031-ed82e57769f3)

Et également je fais un "netstat -nltpu" dans le resolver et le SOA.

![image](https://github.com/user-attachments/assets/acf7acae-7483-4beb-ab32-12b9e891a96e)

Ok pour le resolver.

![image](https://github.com/user-attachments/assets/ddee8c0e-eebf-4339-9ef6-87e3e7ca4cf6)

Ok pour le SOA.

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
