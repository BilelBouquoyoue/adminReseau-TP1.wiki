# Administration des réseaux - TP1

## Les différentes étapes de mise en place

### Installation de ESXi

1. Ouvrir VMWare 
2. Créer une nouvelle machine virtuelle
3. Utilisez l'image ISO appropriée (à télécharger [ici](https://customerconnect.vmware.com/en/evalcenter?p=free-esxi7)).

3.1 Un problème peut survenir, parlant de virtualize, si c'est le cas, sur VMWare allez sur votre machine, et éditez ces paramètres.

3.2 Allez dans processeur, et décocher la première case. 

![image](https://user-images.githubusercontent.com/56070747/195057184-5e6579d9-c5fa-4ac7-b5c3-a348b091b70e.png)


4. Donnez un nom à la machine virtuelle et une taille pour ESXi. (Mettez 142GB si ce n'est pas déjà mis par défaut).
5. Terminez en appuyant sur 'finish', la machine devrait se lancer et lancer l'installateur ESXi.
6. Confirmez l'installation.
7. Choisissez le disque dédié à l'installation (celui de 142GB mentionné ci-dessus).
8. Choisissez la langue du clavier (French pour de l'Azerty).
9. Définissez un mot de passe pour le root (Lettre, chiffre et symbole).
10. Confirmez l'installation et relancer la machine virtuelle.
11. Une page s'affiche avec une adresse IP.
![image](https://user-images.githubusercontent.com/56070747/194966478-56252c79-e704-4741-b561-7c4022bc1a06.png)

### Création des machines virtuelles

1. Entrez l'adresse IP, mentionnée à l'étape ci-dessus, dans votre navigateur.
2. Connectez vous via les identifiants (root et MDP choisi précédemment).
3. Rendez-vous dans l'onglet 'Machines virtuelles' et cliquez sur 'Créer/Enregistrer une machine virtuelle'.
4. Choisissez un nom, un OS et le stockage.
5. Ici, nouveau problème peut apparaitre (Taille du disque spécifiée supérieure à la quantité disponible dans la banque de données).

![image](https://user-images.githubusercontent.com/56070747/195046704-dd2f4f38-d97c-4fb8-9667-5c8eada7a166.png)

6. Si le problème est présent, réinstaller complétement ESXi mais au démarrage, appuyez sur shift+O afin d'entrer dans les boot options.
7. Complétez la ligne de commande afin qu'elle ressemble à ceci `runweasel cdromboot systemMediaSize=min`.
8. Vous pouvez maintenant recréer la machine virtuelle.
9. Créez en une deuxième qui servira de serveur (la première étant le client).

### Installation des machines virtuelles

1. Démarrez la VM et réalisez la procédure d'installation de CENTOS7.
2. Ensuite, choisissez un mot de passe pour l'administrateur et créez un utilisateur.

![image](https://user-images.githubusercontent.com/56070747/195051776-4945ea6a-d1df-45ec-b258-c5a2cf605f1e.png)


3. Installez un navigateur web sur la machine client afin de tester la connexion avec le serveur web ([Lynx](https://installati.one/centos/7/lynx/) fera l'affaire : `sudo yum -y install lynx`)
4. Sur la machine serveur, installer un serveur web (`sudo yum install httpd`), ensuite lancez le avec (`systemctl start httpd`).
5. Entrez dans la commande de vos machines virtuelles, `sudo nmtui`
6. Modifier -> changez l'adresse ipv4 afin qu'elle corresponde au vlan.

### Configuration du switch 

1. Retournez sur VMWare ESXi et allez dans 'Mise en réseau'.

![image](https://user-images.githubusercontent.com/56070747/195055455-2c532043-98ea-41ce-9362-393415012bdd.png)


2. Ajoutez un groupe de ports.
3. Nommez le et donnez lui un ID.
4. Allez dans les paramètres des machines virtuelles.
5. Changer leur adaptateur réseau 1 par le vlan qui leur correspond.

![image](https://user-images.githubusercontent.com/56070747/195055720-f291883f-ad92-4bb5-b145-24ac941660bb.png)

### Le routage

1. Créez une nouvelle machine virtuelle en suivant les mêmes étapes que pour les précédentes.
2. Allez dans les paramètres de cette machine virtuelle et ajoutez lui deux nouveaux adaptateurs réseaux (les deux vlans).
3. Activez le routage en allant dans le fichier **sysctl.conf**.
4. Modifiez la ligne correspondante par `net.ipv4.ip_forward = 1` (ajoutez là si elle n'est pas déjà présente).
5. Entrez dans la console `sysctl -p /etc/sysctl.conf`
6. Ensuite, entrez `service network restart`.






