# 1. Prérequis
Une architecture ESXi fonctionnelle est nécessaire. Il faut donc un cluster de 2 hôtes ESXi sur lequel il est possible de déployer des serveurs virtuels ayant une connectivité internet.  
Une machine Linux (Ubuntu/CentOS/Debian) doit également être présente dans le cluster pour pouvoir y installer SNMP et LibreNMS.

# 2. SNMP
## Installation
Dans la console de votre machine Linux, entrez ces commandes:
- `sudo apt update` 
- `sudo apt install snmp`  

(vous devrez peut-être utiliser yum au lieu de apt selon votre distribution Linux).

## Utilisation
Afin d'obtenir des informations sur un OID (Object Identifier), nous aurons besoin des commandes ``snmpwalk`` et ``snmpget``.  
snmpget permet de récupérer la valeur d’un OID feuille alors que snmpwalk permet de récupérer toutes les valeurs d’un OID « noeud ».  
Avec snmpget, vous récupérez une et une seule valeur : la valeur de l’OID demandé. Si cet OID n’est pas une feuille, vous n’aurez pas de réponse.

Dans le cadre du laboratoire, nous analyserons l'hôte **10.0.0.201** qui emploie la version 2c de SNMP avec le community string 'public'. Pour ce faire, nous allons utiliser la commande suivante:  
`snmpwalk -v 2c -c public 10.0.0.201`
<details><summary>Capture d'écran</summary>

![image](https://user-images.githubusercontent.com/64019350/211407036-8a80eab2-a84c-4197-905c-f25081a36af8.png)  
</details>

Normalement la console devrait afficher un grand nombre de lignes car il s'agit d'un noeud OID. Pour obtenir un résultat plus pertinent, nous allons chercher l'OID sysDescr grâce à la commande snmptranslate:  
`snmptranslate -On SNMPv2-MIB::sysDescr`

![image](https://user-images.githubusercontent.com/64019350/211409210-b6996416-a299-4564-aa3d-2a0202d16bf7.png)  
la console renvoie l'OID qui nous intéresse et avec lequel nous allons pouvoir interagir.  
`snmpwalk -v 2c -c public 10.0.0.201 .1.3.6.1.2.1.1.1`
<details><summary>Capture d'écran</summary>

![image](https://user-images.githubusercontent.com/64019350/211410567-0e38d490-b41a-4745-b4d2-fcfa7695d831.png)  
La console nous affiche la description de l'hôte (Cisco)
</details>

Pour obtenir d'autres informations telles que la personne de contact et l'emplacement 
<details><summary>Captures d'écran</summary>

![image](https://user-images.githubusercontent.com/64019350/211413445-120f0cdd-87a5-4b61-bc78-16889eff1fca.png)
![image](https://user-images.githubusercontent.com/64019350/211413454-edcaa0d2-37b8-43df-95df-f671d2d8e5ea.png)  
Ici nous utilisons snmpget donc il faut rajouter ".0" à la fin de la demande sys
</details>

# 3. LibreNMS
## Installation de Docker
Nous aurons besoin d'entrer de multiples commandes:
- `sudo apt install apt-transport-https ca-certificates curl software-properties-common` pour installer les paquets prérequis
- `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -` pour ajouter la clé GPG officielle de Docker.  
La clé GPG est une version libre de PGP, un outil qui permet de chiffrer/déchiffrer mais aussi de signer « à peu près tout et n’importe quoi ».
- `sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"` Nous ajoutons le dépot de Docker
- `sudo apt install docker-ce` nous installons la dernière version du paquet Docker CE
- `sudo docker -v` pour vérifier qu'il est bien installé  
![image](https://user-images.githubusercontent.com/64019350/211418582-f0fc4a5c-8b50-46e1-b321-d5f493981146.png)

- `sudo systemctl status docker` pour regarder s'il est bien exécuté

## Installation de Docker Compose
- Nous allons installer docker compose en version 1.26.0 (la dernière à ce jour est la 2.15.1) dans le dossier '/usr/local/bin/docker-compose'´ 
``sudo curl -L "https://github.com/docker/compose/releases/download/1.26.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose``  
- Pour donner les permissions d'exécutions nous devons écrire `sudo chmod +x /usr/local/bin/docker-compose`
- `docker-compose --version` pour vérifier l'installation  
![image](https://user-images.githubusercontent.com/64019350/211420999-69302287-5293-45da-aff5-1c69b3e02304.png)

## Installation de LibreNMS
Nous allons suivre la documentation officielle de LibreNMS pour installer le docker contenant son image.  
Tout d'abord nous allons créer un dossier dans notre répertoire home, nous y déplacer et décompresser l'archive
- `sudo mkdir librenms`
- `cd librenms`
- `wget https://github.com/librenms/docker/archive/refs/heads/master.zip`
- `unzip master.zip`  
Si la décompression ne marche pas, installez ce paquet:  `sudo apt install unzip` et réessayez
- `cd docker-master/examples/compose`

Nous voilà dans le dossier de docker, nous devons changer le mot de passe par défaut MySQL dans le fichier d'environnement: `sudo nano .env`  
Une fois cela fait, nous pouvons démarrer docker compose:  `docker-compose up -d` et nous rendre à l'adresse ip de notre machine avec le port 8000.

Il faudra créer un compte et nous arriverons sur cette page:  
![image](https://user-images.githubusercontent.com/64019350/211426693-dc887df9-5271-4fe8-bce2-a5799429487d.png)

### Pour ajouter un appareil à surveiller:  
<details><summary>Captures d'écran</summary>

![image](https://user-images.githubusercontent.com/64019350/211426751-fc8426e9-b7b2-4cc0-a9fb-5dad77d230f9.png)  
L'ip que nous désirons surveiller est **10.0.0.201**  
![image](https://user-images.githubusercontent.com/64019350/211426936-e4d61c10-06a9-49d7-841d-769faf86b6e9.png)  
</details>

### Pour vérifier que l'appareil a été ajouté:
<details><summary>Captures d'écran</summary>

On se dirige dans 'Devices' -> All Devices  
![image](https://user-images.githubusercontent.com/64019350/211427718-07274303-e247-4a56-a32f-7410ab30c8d6.png)  
Nous pouvons alors voir notre appareil  
![image](https://user-images.githubusercontent.com/64019350/211427837-19214215-53e1-4daf-8e50-d6af1bbe4022.png)  
Pour de plus amples informations :   
![image](https://user-images.githubusercontent.com/64019350/211427873-59e196bc-24f9-4e28-85f6-98de9a2499a5.png)  
![image](https://user-images.githubusercontent.com/64019350/211427887-cc25114e-c648-4d67-abc9-14f145d4fcd0.png)
</details>

### Pour créer une alerte: 
<details><summary>Captures d'écran</summary>

Rendez-vous dans l'onglet 'Alerts' et 'Alert Rules'  
![image](https://user-images.githubusercontent.com/64019350/211428010-97f4285e-4ade-410a-9146-34d99b075cb1.png)  
On appuie sur le bouton d'ajout en vert puis nous arrivons sur cet écran  
![image](https://user-images.githubusercontent.com/64019350/211428121-962bbf06-526d-4ceb-bbe7-0e8b08452a83.png)
Et nous le remplissons avec nos informations  
![image](https://user-images.githubusercontent.com/64019350/211428174-81f276a3-8697-4746-914f-51c41e085823.png)
</details>

# Sources
- https://blog.cedrictemple.net/239-faire-des-requetes-snmp-en-ligne-de-commande-sous-linux/#:~:text=En%20fait%20c'est%20simple,n'aurez%20pas%20de%20r%C3%A9ponse. 
- https://www.pcwdld.com/snmpwalk-examples-commands
- https://library.netapp.com/ecmdocs/ECMP1368834/html/GUID-113EA449-1EBA-46F2-B954-76A9F36C3FD8.html
- https://sh-tsang.medium.com/installation-of-docker-3b18d9e70bea
-https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-ubuntu-20-04
- https://docs.librenms.org/Installation/Docker/
- https://github.com/librenms/docker