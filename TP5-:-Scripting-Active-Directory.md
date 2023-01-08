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
Test
```
## Désactivation des comptes utilisateurs
La structure du fichier est  : Username
```
Test
```
## Déblocage d'un compte utilisateur
La structure du fichier est  : Username
```
Test
```
## Modification des infos de comptes utilisateurs
La structure du fichier est  : Username;NewFirstName;NewLastName;NewUsername
```
Test
```
# 4. Automatisation