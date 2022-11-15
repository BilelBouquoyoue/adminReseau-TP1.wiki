# Les étapes
## 1. Désactiver HA et DRS sur le cluster
![image](https://user-images.githubusercontent.com/64019350/201877614-047a30e2-1e6f-443a-bfbf-f560780b6b51.png)  
On appuie sur le bouton ```modifier``` dans principes de base du cluster pour accéder à  
![image](https://user-images.githubusercontent.com/64019350/201877924-26278381-2ef1-40c5-ac28-2caa6f025a43.png)  
et on vérifie que les technologhies HA et DRS sont désactivées.

## 2. Connexion à TrueNAS
https://truenas.ephec-ti.labo/  
Avec nos identifiants, nous nous connectons à TrueNAS  
![image](https://user-images.githubusercontent.com/64019350/201878686-ca7ba668-5315-4571-8381-4fff0a247045.png)  

## 3. Création de notre volume
Dans la barre de navigation, on va dans  
![image](https://user-images.githubusercontent.com/64019350/201879409-3dbeecc5-ce63-4d45-90de-38bf0f3379d6.png)  
puis on ajoute un Zvol dans SAN Students  
![image](https://user-images.githubusercontent.com/64019350/201879672-5c569b62-1928-4443-b4b6-7d89e3dd1e35.png)  
On suit la convention de nommage et on assigne 250 GiB de stockage  
![image](https://user-images.githubusercontent.com/64019350/201880144-a8efcd6a-ca16-4f0f-b257-790253c1566b.png)

## 4. Paramètres d'authentification CHAP
On se dirige dans l'onglet ci-dessous:  
![image](https://user-images.githubusercontent.com/64019350/201880683-f17896a1-5994-4e7f-8c20-60ca90e3c00c.png)  
Direction : "Authorized Access" et on appuie sur "ADD"  
![image](https://user-images.githubusercontent.com/64019350/201881037-7278a53d-2125-403e-aeb8-988f8409f575.png)  
On suit les conventions de nommage et on submit (sans modifier les champs "peer user")  
![image](https://user-images.githubusercontent.com/64019350/201882188-7ca61141-2bce-4a82-a24d-3dfcf31bd86e.png)  

## 5. Liaison paramètres d'authentification avec les objets communs
Rendez-vous dans Sharing -> Block Shares -> Targets et on appuie sur "ADD"  
![image](https://user-images.githubusercontent.com/64019350/201882642-ea7d8cbf-0608-4f13-88d6-f4758f21780e.png)  
On remplit les champs en suivant les conventions et en utilisant le group number créé précédemment  
![image](https://user-images.githubusercontent.com/64019350/201883046-0a7740c9-e2d7-4ba7-b5d4-9779f0dd909f.png)

## 6. Ajouter le volume à partager
On se dirige dans l'onglet Extents, toujours à l'intérieur de Sharing -> Block Shares
![image](https://user-images.githubusercontent.com/64019350/201883710-4d40b7fb-e6cf-4f86-937a-cc071c5c9726.png)  




