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

Création d'une vm windows server (Pour la création de VM voir [ici](https://github.com/BilelBouquoyoue/adminReseau-TP1/wiki/TP2:-ESXi----vCenter#2-cr%C3%A9er-une-nouvelle-machine-virtuelle))  
Avec comme paramètres : 
- 2 coeurs 
- 2 Go RAM
- 60 Go Disque
Ne pas oublier de récupérer l'iso dans la datastore (fichier SERVER_EVAL_x64FRE_en-us.iso)
    
![image](https://user-images.githubusercontent.com/64420845/204498686-aeea6951-0220-45ce-bc7c-2a2f72cf3012.png)


### 8. Installation de VMware Tools
#### 1. Après avoir créer la VM, en lançant on tombe sur cette fenêtre. On séléctionne SATA 0 : 
  
![image](https://user-images.githubusercontent.com/64420845/204503942-2968e92e-c74f-4222-8bcc-7f7346a24a3b.png)

#### 2. Configurer le fuseau horaire : 
  
![image](https://user-images.githubusercontent.com/64420845/204505810-2c315e49-91f8-4398-8042-33b5ca19d890.png)

#### 3. On séléctionne la version "Standard Deskstop Experience" : 
  
![image](https://user-images.githubusercontent.com/64420845/204506355-65096de1-0b15-489d-b2f7-7b12c0252471.png)

#### 4. Pour le type d'installation, on doit obligatoirement choisir la version custom (l'autre version n'est pas disponible)


