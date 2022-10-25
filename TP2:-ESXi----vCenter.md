# Les étapes : 
1. Via OpenVPN rendez-vous sur vcenter de l'ephec et connectez vous via les identifiants qui vont ont été donnés (le lien: https://vcenter.ephec-ti.lab/)
2. Créer une nouvelle machine virtuelle
3. Choisissez un stockage (vsanDatastore) et une ressource unique
4. En tant qu'OS prenez VMware ESXi 7.0
5. Vous devez ensuite choisir l'ISO et le matériel de la VM
6. Paramétrez les adresses Ip, mask, dns et le hostname à l'aide de la console Vcenter
7. Ajouter un nouveau cluster dans le datacenter et activez la haute disponibilté et DRS
8. Ajouter les ESX