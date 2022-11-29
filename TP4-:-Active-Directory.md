# Pré-requis
### 1. Rendez-vous sur Vsphere et allez sur votre VM
### 2. Cliquer sur Action et modifier les paramètres adaptateur réseau afin d'avoir EsxStudents
![image](https://user-images.githubusercontent.com/56070747/204442845-6888f9f4-3583-4cd7-af26-a4ec41459b06.png)

### 3. Modifier les paramètres du réseau des ESX en mettant comme VLAN 101
![image](https://user-images.githubusercontent.com/56070747/204442726-2c02499f-bea3-46da-a401-b1ab56aa178c.png)

### 4. Rendez-vous à l'IP de l'ESXi  ![image](https://user-images.githubusercontent.com/56070747/204442629-e48556bf-c942-4260-9947-fc79f8c4c5e2.png)

### 5. Dans mise en réseau changer le vlan de VM NETWORK en 103 
![image](https://user-images.githubusercontent.com/64420845/204497363-6ddccdd9-4a21-4f17-896a-9b16007f8063.png)


### 6. Cocher les 3 paramètres de sécurité 
![image](https://user-images.githubusercontent.com/64420845/204496820-f5855a3f-ed77-47df-bc9a-1f295774ddcf.png)

### Résultat 
![image](https://user-images.githubusercontent.com/64420845/204497844-3a6532eb-509c-4a6b-b9d9-015e8c1d484c.png)

### 7. Installation d’un Domain Controller sur Windows Server

Création d'une vm windows server (Pour revoir les étapes ici)
![image](https://user-images.githubusercontent.com/64420845/204498686-aeea6951-0220-45ce-bc7c-2a2f72cf3012.png)


# Installation de VMware Tools
