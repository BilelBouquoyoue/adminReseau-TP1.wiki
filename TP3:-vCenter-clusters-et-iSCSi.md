# Les étapes
## 1. Désactiver HA et DRS sur le cluster
![image](https://user-images.githubusercontent.com/64019350/201877614-047a30e2-1e6f-443a-bfbf-f560780b6b51.png)  
On appuie sur le bouton ```modifier``` dans principes de base du cluster pour accéder à  
![image](https://user-images.githubusercontent.com/64019350/201877924-26278381-2ef1-40c5-ac28-2caa6f025a43.png)  
et on vérifie que les technologhies HA et DRS sont désactivées.

## 2. Connexion à TrueNAS
Lien: https://truenas.ephec-ti.labo/  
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
Conventions de nommage (ext-14), sélection du device précédemment créé et choix du RPM à 10 000  
![image](https://user-images.githubusercontent.com/64019350/201884452-3a2db85a-7afa-4b6e-8c1a-17501b005944.png)

## 7. Liaison du volume et paramètres d'authentification
Toujours dans Sharing -> Block Shares, on va dans Associated Targets  
![image](https://user-images.githubusercontent.com/64019350/201884992-37992453-4729-4e88-a929-cf4019644719.png)  
On remplit les champs selon les targets et extents créés précédemment (LUN ID <#groupe>)  
![image](https://user-images.githubusercontent.com/64019350/201885335-99fef1b3-bf2b-48c6-8655-40cf4177d0de.png)  

## 8. Configurer les hôtes sur vCenter
Lien: https://vcenter.ephec-ti.lab/  
Choix de l'hôte à configurer (pas de priorité, ils devront tous l'être)  
![image](https://user-images.githubusercontent.com/64019350/201886487-d3741867-183d-40e0-b217-1e26062ec093.png)  
Dans le menu configurer, ajouter un adaptateur iSCSI comme ceci:  
![image](https://user-images.githubusercontent.com/64019350/201886790-0f66ef00-3784-43ae-87fa-83e3828e939c.png)  
On sélectionne notre adaptateur nouvellement créé et on descend dans la liste des propriétés jusqu'à "Authentification":  
![image](https://user-images.githubusercontent.com/64019350/201887374-44f6a5d0-6d1c-4289-98d6-ff8cd60bf7fc.png)  
Sélection de la méthode "CHAP unidirectionnel" et remplissage du username/password créés dans TrueNAS  
![image](https://user-images.githubusercontent.com/64019350/201892080-8bf695b1-bbc3-4578-8003-86b898780572.png)  
On change d'onglet -> "Découverte dynamique"  
![image](https://user-images.githubusercontent.com/64019350/201888174-f524a8d3-b589-4841-972c-32cd1454bfdc.png)  
et on ajoute le fqdn fourni dans la documentation  
![image](https://user-images.githubusercontent.com/64019350/201888697-deac2840-7d05-44f3-9aac-a5a77e7b6213.png)  
Pour actualiser la liste des périphériques, réanalysez le stockage   
![image](https://user-images.githubusercontent.com/64019350/201889144-89056741-8ade-48f8-83fc-2b2ab8d9d43e.png)  
Si c'est bon, vous obtiendrez ce résultat (le 2e LUN ayant votre ID de groupe créé dans TrueNAS)  
![image](https://user-images.githubusercontent.com/64019350/201891876-0d97a28f-1528-49fd-b750-0ca50fc86210.png)

Création d'une nouvelle banque de données  
![image](https://user-images.githubusercontent.com/64019350/201890178-a88e72a4-dbf6-4cee-8610-f0121a1899a3.png)
![image](https://user-images.githubusercontent.com/64019350/201890268-98a180cc-892a-446e-ad42-827a2a9878bb.png)  
Choix de notre premier hôte  
![image](https://user-images.githubusercontent.com/64019350/201892363-a5e0a796-0309-4531-91d2-024fa50dde83.png)  
Les autres options sont gardées par défaut.  
## Configuration du vMotion
Sur chacun des hôtes, rendez-vous dans "Configurer" -> "Adaptateurs VMkernel"  
![image](https://user-images.githubusercontent.com/64019350/201892643-4b4d6b12-5013-4b22-928f-b5935245b8d8.png)  
![image](https://user-images.githubusercontent.com/64019350/201893137-479f9905-682d-43b7-b605-864f93a11b69.png)  
On coche l'option "vMotion"  
![image](https://user-images.githubusercontent.com/64019350/201893183-2659d84d-74ac-4861-b252-5189d85ff7e2.png)

## Validation

La machine virtuelle est créée sur l'hôte 10.128.2.9 

![image](https://user-images.githubusercontent.com/64420845/210647992-1c90d661-9a6a-4b95-8e3d-c56105903320.png)

Utilisez les mêmes paramètres ci-dessous : (Pour la création de VM voir [ici](https://github.com/BilelBouquoyoue/adminReseau-TP1/wiki/TP2:-ESXi----vCenter#2-cr%C3%A9er-une-nouvelle-machine-virtuelle))

![image](https://user-images.githubusercontent.com/64420845/210648225-a9898abe-0661-42e8-88b3-e9e2a186bcfe.png)

Une fois que la machine a été créée et paramétrée, il faut migrer de l'hôte 10.128.2.9 vers 10.128.2.8 : 
On se fait clique droit sur la VM -> Migrer 

![image](https://user-images.githubusercontent.com/64420845/210648351-f56ca761-ea10-455b-b448-1294eef9f57e.png)

1. On sélectionne : Modifier uniquement la ressource de calcul 
2. On sélectionne : L'hôte vers lequel on veut migrer 
3. On garde les paramètres par défaut  

Après la migration, on peut voir que la VM a bien changé d'adresse IP :  
![image](https://user-images.githubusercontent.com/64420845/201909287-91c60616-423d-474c-b473-70a6a2b4a80a.png)

