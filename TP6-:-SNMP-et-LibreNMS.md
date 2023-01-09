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
![image](https://user-images.githubusercontent.com/64019350/211407297-3070cf2a-18ba-403b-8cc2-62bfa54bdc2f.png)



# Sources
https://blog.cedrictemple.net/239-faire-des-requetes-snmp-en-ligne-de-commande-sous-linux/#:~:text=En%20fait%20c'est%20simple,n'aurez%20pas%20de%20r%C3%A9ponse.