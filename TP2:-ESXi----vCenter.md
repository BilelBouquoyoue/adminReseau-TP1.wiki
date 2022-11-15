# Les étapes : 
## 1. Via OpenVPN rendez-vous sur vcenter de l'ephec et connectez vous via les identifiants qui vont ont été donnés (le lien: https://vcenter.ephec-ti.lab/)
## 2. Créer une nouvelle machine virtuelle

![image](https://user-images.githubusercontent.com/56070747/197658004-de033fd8-ce70-40cd-a912-3a12f117ce89.png)

## 3. Choisissez un stockage (vsanDatastore) et une ressource unique

![image](https://user-images.githubusercontent.com/56070747/197658017-3fbe168c-6b32-49da-b0ae-4d61bccc81b5.png)

## 4. En tant qu'OS prenez VMware ESXi 7.0

![image](https://user-images.githubusercontent.com/56070747/197658028-82f2c4cf-b48c-4503-9d68-51b455904a40.png)

## 5. Vous devez ensuite choisir l'ISO et le matériel de la VM
### Le matériel :  
![image](https://user-images.githubusercontent.com/64019350/201868866-65e4204e-c88f-4ee5-a785-700642bfa022.png)
### L'ISO se trouve dans le dossier vsanDatastore puis s'ensuit l'image que voici : 
![image](https://user-images.githubusercontent.com/64019350/201869030-248afe78-8f97-4126-8443-471b22857743.png)

## 6. Paramétrez les adresses Ip, mask, dns et le hostname à l'aide de la console Vcenter
Une fois la machine installée, nous la démarrons pour accéder à la console  
![image](https://user-images.githubusercontent.com/64019350/201869485-d4457797-f78f-4be2-be81-270b48e97c93.png)
![image](https://user-images.githubusercontent.com/64019350/201869608-9cb7edf5-d1ed-4b20-8a58-9ca8b18a626b.png)  
Nous arrivons sur cet écran :  
![image](https://user-images.githubusercontent.com/64019350/201869996-2a395e2e-eaa0-4e1d-b7e3-ef29e116bbf2.png)  
Direction ```Configure Management Network```  pour rentrer les adresses fournies par la feuille d'adressage de tp.
![image](https://user-images.githubusercontent.com/64420845/201707345-1fd131d4-e9e9-4d5e-a05b-bd2a8d2c80f8.png)

## 7. Ajouter un nouveau cluster dans le datacenter et activez la haute disponibilité et DRS
![image](https://user-images.githubusercontent.com/64420845/201707206-db77094d-096c-4d09-873c-0f492dcecde2.png)

## 8. Ajouter les ESX en tant que hôtes dans le cluster
![image](https://user-images.githubusercontent.com/64420845/201706943-df061d83-85a8-4ccb-9488-70e5268648d4.png)

# Question : 
## Quelle est la différence entre le clone de machines et les templates dans vcenter? Pourquoi les templates n'ont pas été utilisé dans ce cas ?  

## Qu'est ce que les fonctionnalités DRS et HA que vous avez activé. Ces deux fonctions dépendent de vMotion, de quoi s'agit il?  

