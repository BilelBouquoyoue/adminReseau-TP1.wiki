# 1. Pré-requis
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


# 2. Installation d’un Domain Controller sur Windows Server
#### 1. Après avoir créer la VM, en lançant on tombe sur cette fenêtre. On séléctionne SATA 0 : 
  
![image](https://user-images.githubusercontent.com/64420845/204503942-2968e92e-c74f-4222-8bcc-7f7346a24a3b.png)

#### 2. Configurer le fuseau horaire : 
  
![image](https://user-images.githubusercontent.com/64420845/204505810-2c315e49-91f8-4398-8042-33b5ca19d890.png)

#### 3. On séléctionne la version "Standard Deskstop Experience" : 
  
![image](https://user-images.githubusercontent.com/64420845/204506355-65096de1-0b15-489d-b2f7-7b12c0252471.png)

#### 4. Pour le type d'installation, on doit obligatoirement choisir la version custom (l'autre version n'est pas disponible)
#### La machine redémarrera toute seule après l'installation, ensuite on configure un mot de passe personnalisé.

#### 5. Configuration de l'adresse IP statique du serveur
  
![image](https://user-images.githubusercontent.com/64420845/204513859-53497bdf-06a5-40c0-9937-1c0d35d917ca.png)

#### 6. Configuration des rôles et des features (La page sera ouverte par défaut au lancement)

![image](https://user-images.githubusercontent.com/64420845/204514264-c9f2df8e-844f-496b-9a32-01a5402b6100.png)

Il faudra ajouter les features suivant :
- Active Directory Domain Service
- DNS
- DHCP
- DFS Namespaces
- DFS Replication 

![image](https://user-images.githubusercontent.com/64420845/204516636-c93fdac0-33d7-4857-bf88-921af626be77.png)


#### 7. Promouvoir le serveur en tant que "Domain controller" : 
  
![image](https://user-images.githubusercontent.com/64420845/204520129-2ac98464-617c-477e-bd88-46c65ab6f7eb.png)

#### Ajoutez une nouvelle forest : 
![image](https://user-images.githubusercontent.com/64420845/204521767-1d4cd979-2a00-4219-b8ca-63ede6ec6b1d.png)

#### Il faudra créer un mot de passe et ensuite laisser les paramètres par défaut 

#### Vous pouvez tester la commande dcdiag et dcdiag /test:DNS pour vérifier l'installation

![image](https://user-images.githubusercontent.com/64420845/204523852-5a8c7641-3f63-4a83-8815-789134887806.png)

# 3. Gestion de l’AD avec la console ADUC

### 1. Création des Organizational Units

#### On va dans Server Manager -> Tools -> Active Directory Users and Computer
#### Dans la barre de navigation on trouve un bouton "Create a Organizational Unit" :
  
![image](https://user-images.githubusercontent.com/64420845/204524940-0a26ccaf-5026-48cb-8598-1b31c1534995.png)

#### On va donc créer 3 Organizational Units : 
#### - utilisateurs
#### - groupes 
#### - ordinateurs

### 2. Création d'un utilisateur (via la barre de navigation)

![image](https://user-images.githubusercontent.com/64420845/204525894-ebd62742-caca-40e6-b88d-fc42b2384897.png)

### 3. Création d'un groupe (via la barre de navigation)

![image](https://user-images.githubusercontent.com/64420845/204526752-d82de902-fdea-48b1-91de-60c24527470f.png)

### 4. Ensuite il faut ajouter l'utilisateur dans le groupe étudiants

![image](https://user-images.githubusercontent.com/64420845/204527567-76dc5aa3-b985-46c9-85ee-9e8abad02fea.png)

### 3. On crée une machine virtuelle Windows (poste client) (Pour la création de VM voir [ici](https://github.com/BilelBouquoyoue/adminReseau-TP1/wiki/TP2:-ESXi----vCenter#2-cr%C3%A9er-une-nouvelle-machine-virtuelle))  

![image](https://user-images.githubusercontent.com/64420845/204529435-dd44e807-3148-4d56-bc63-63811936777a.png)

### 4. On reconfigure l'AD comme serveur DNS 

![image](https://user-images.githubusercontent.com/64420845/204534075-07abb82e-7965-4d7e-b5fd-6ce3c2ad2482.png)

### 5. Déplacer dans l'OU "ordinateurs"

### 6. Vérifiez que vous savez vous connecter sur ce poste client avec votre compte d’administrateur de domaine






