# 1. Prérequis
- Le Domain Controller doit avoir été mis en place au préalable.
- Un poste représentant l'administrateur On peut soit prendre le
CentOS déployé pour tester le vMotion dans votre cluster ESXi, soit le Windows
utilisé pour tester l'Active Directory.
- Les machines doivent être capable de communiquer entre elles.
# 2. Choix des technologies 
Dans le cadre du TP il faut choisir l'une des technologies suivantes : 
- Python 
- PowerShell
# 3. Scripts 
Sur base d'un CSV voici les scripts réalisés : 
## Création des comptes utilisateurs
La structure du fichier est  : Firstname;Name;Username;Password
```
# Permet d'importer le module de l'active directory
Import-Module ActiveDirectory

# Données du fichiers CSV stockées dans la variable users, le fichier CSV sera un paramètre dans la commande PowerShell
$users = Import-CSV -Path $args[0] -Delimiter ";"

Foreach($Utilisateur in $users){
    $UtilisateurUsername = $Utilisateur.Username
    $UtilisateurFirstname = $Utilisateur.Firstname
    $UtilisateurName = $Utilisateur.Name
    $UtilisateurPassword = $Utilisateur.Password

   # Vérification existence de l'Utilisateur 
   if (Get-ADUser -Filter {SamAccountName -eq $UtilisateurUsername})
   {
      # User existe
      Write-Warning "L'identifiant $UtilisateurUsername existe deja dans l'AD"
   }
   else
   {
     # User n'existe pas
             New-ADUser -Name "$UtilisateurName $UtilisateurFirstname" `
                    -DisplayName "$UtilisateurName $UtilisateurFirstname" `
                    -GivenName $UtilisateurFirstname `
                    -Surname $UtilisateurName `
                    -SamAccountName $UtilisateurUsername `
                    -Path "OU=utilisateurs,DC=l1-4,DC=lab" `
                    -AccountPassword(ConvertTo-SecureString $UtilisateurPassword -AsPlainText -Force) `
                    -ChangePasswordAtLogon $false `
                    -PasswordNeverExpires $true `
                    -Enabled $true 

        Write-Output "Creation de l'utilisateur : $UtilisateurUsername ($UtilisateurName $UtilisateurFirstname)"
   }
}
```
## Désactivation des comptes utilisateurs
La structure du fichier est  : Username
```
# Permet d'importer le module de l'active directory
Import-Module ActiveDirectory

# Données du fichiers CSV stockées dans la variable users, le fichier CSV sera un paramètre dans la commande PowerShell
$users = Import-CSV -Path $args[0] -Delimiter ";"

Foreach($Utilisateur in $users){
    $UtilisateurUsername = $Utilisateur.Username

   # Vérification existence de l'Utilisateur 
   if (Get-ADUser -Filter {SamAccountName -eq $UtilisateurUsername} -SearchBase "OU=utilisateurs,DC=l1-4,DC=lab")
   {
       # User existe
       Disable-ADAccount $UtilisateurUsername
       Write-Output "L'utilisateur $UtilisateurUsername a ete desactive"
   }
   else
   {
        # User n'existe pas
        Write-Warning "L'utilisateur $UtilisateurUsername n'existe pas"
   }
}
```
## Déblocage d'un compte utilisateur
La structure du fichier est  : Username
```
# Permet d'importer le module de l'active directory
Import-Module ActiveDirectory

# Données du fichiers CSV stockées dans la variable users, le fichier CSV sera un paramètre dans la commande PowerShell
$users= Import-Csv -Path $args[0] -Delimiter ";"

Foreach($user in $users){
    $UtilisateurUsername = $user.Username

    # Vérification existence de l'Utilisateur 
    if (Get-ADUser -Filter {SamAccountName -eq $UtilisateurUsername} -SearchBase "OU=utilisateurs,DC=l1-4,DC=lab")
    {
        # User existe
        Unlock-ADAccount $user.Username
        Write-Output "L'utilisateur $UtilisateurUsername a ete debloque"
    }
    else
    {
        # User n'existe pas
        Write-Warning "L'utilisateur $UtilisateurUsername n'existe pas"
    }
}
```
## Modification des infos de comptes utilisateurs
La structure du fichier est  : Username;NewFirstName;NewLastName;NewUsername
```
#Permet d'importer le module de l'active directory
Import-Module ActiveDirectory

# Données du fichiers CSV stockées dans la variable users, le fichier CSV sera un paramètre dans la commande PowerShell
$users = Import-Csv -Path $args[0] -Delimiter ";"

Foreach($user in $users) {
    $Username= $user.Username
    $NewFirstName= $user.NewFirstName
    $NewLastName= $user.NewLastName
    $NewUsername= $user.NewUsername

    if (Get-ADUser -Filter {SamAccountName -eq $Username}) {
        try {
            Set-ADUser -Identity (Get-ADUser -Filter {SamAccountName -eq $Username}) -GivenName $NewFirstName -Surname $NewLastName -SamAccountName $NewUsername
            Write-Host "$Username a bien ete modifie"
        }
        catch {
            Write-Host "Une erreur s'est produite lors de la modification de $Username"
        }
    }
    else {
        Write-Host "Il n'y a pas d'utilisateur $Username"
    }
}
```

Voici les commandes pour faire fonctionner les scripts : 
- Création des comptes utilisateurs : 
```
powershell C:\Users\Administrator\Documents\creation\creationUser.ps1 C:\Users\Administrator\Documents\creation\Utilisateurs.csv
```
- Désactivation des comptes utilisateurs : 
```
powershell C:\Users\Administrator\Documents\desactivation\desactivation.ps1 C:\Users\Administrator\Documents\desactivation\Utilisateurs.csv
```
- Déblocage d'un compte utilisateur : 
```
powershell C:\Users\Administrator\Documents\deblocage\deblocage.ps1 C:\Users\Administrator\Documents\deblocage\Utilisateurs.csv
```
- Modification des infos de comptes utilisateurs : 
```
powershell C:\Users\Administrator\Documents\modification\desactivation.ps1 C:\Users\Administrator\Documents\modification\Utilisateurs.csv
```

# 4. Automatisation
Création d'une tâche automatisée sur votre serveur pour que le script de création des utilisateurs
tourne automatiquement toutes les heures. 
## 1. Ouvrez le planificateur de tâches via la recherche Windows
![image](https://user-images.githubusercontent.com/64420845/211415891-6a2ed32c-379e-4652-85b8-9de19b05c525.png)
## 2. Via l'onglet à droite l'image on voit Action --> Create Task

![image](https://user-images.githubusercontent.com/64420845/211416342-6dff90a8-cdbb-4b07-99f1-586e860d07c1.png)

## 3. On arrive dans l'onglet de création d'une tâche
![image](https://user-images.githubusercontent.com/64420845/211416634-48b06a32-0fae-4094-917f-238956a04f6e.png)

## 4. Bien cocher "Repeat task "1 hour" et "Indefinely"
![image](https://user-images.githubusercontent.com/64420845/211416993-f15e5b59-0173-49d2-89ad-cbbeb14d5eb3.png)

## 5. New action "Start a program", add arguments "chemin vers la commande comme expliqué plus haut"
![image](https://user-images.githubusercontent.com/64420845/211417401-88481295-d03c-485e-9086-5686b6e59c72.png)

## 6. Ici on voit que les tâches ont bien été crées 
![image](https://user-images.githubusercontent.com/64420845/211417881-89ccbbf4-d4f3-4b0f-93ae-914b437a0bd4.png)

# Procédure Exemple 
Etape 1 : Je rajoute une ligne selon ma structure de fichier dans le fichier CSV ->Dossier/Utilisateurs (Attention à ne pas oublier les ;)  
Etape 2 : Je me dirige dans mon cmd  
Etape 3 : Je lance une des commandes citées plus hauts (pas besoin de changer de répertoire, vu qu'on donne le chemin complet)
Etape 4 : On peut voir le résultat  
