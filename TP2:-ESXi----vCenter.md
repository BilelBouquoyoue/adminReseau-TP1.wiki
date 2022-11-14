# Les étapes : 
## 1. Via OpenVPN rendez-vous sur vcenter de l'ephec et connectez vous via les identifiants qui vont ont été donnés (le lien: https://vcenter.ephec-ti.lab/)
## 2. Créer une nouvelle machine virtuelle

![image](https://user-images.githubusercontent.com/56070747/197658004-de033fd8-ce70-40cd-a912-3a12f117ce89.png)

## 3. Choisissez un stockage (vsanDatastore) et une ressource unique

![image](https://user-images.githubusercontent.com/56070747/197658017-3fbe168c-6b32-49da-b0ae-4d61bccc81b5.png)

## 4. En tant qu'OS prenez VMware ESXi 7.0

![image](https://user-images.githubusercontent.com/56070747/197658028-82f2c4cf-b48c-4503-9d68-51b455904a40.png)

## 5. Vous devez ensuite choisir l'ISO et le matériel de la VM
## 6. Paramétrez les adresses Ip, mask, dns et le hostname à l'aide de la console Vcenter
![image](https://user-images.githubusercontent.com/64420845/201707345-1fd131d4-e9e9-4d5e-a05b-bd2a8d2c80f8.png)

## 7. Ajouter un nouveau cluster dans le datacenter et activez la haute disponibilité et DRS
![image](https://user-images.githubusercontent.com/64420845/201707206-db77094d-096c-4d09-873c-0f492dcecde2.png)

## 8. Ajouter les ESX en tant que hôtes dans le cluster
![image](https://user-images.githubusercontent.com/64420845/201706943-df061d83-85a8-4ccb-9488-70e5268648d4.png)

# Question : 
## Quelle est la différence entre le clone de machines et les templates dans vcenter? Pourquoi les templates n'ont pas été utilisé dans ce cas ?  

## Qu'est ce que les fonctionnalités DRS et HA que vous avez activé. Ces deux fonctions dépendent de vMotion, de quoi s'agit il?  

