# Lab 1 de securite mobile - Setup Mobexler + Genymotion

## Prerequis
- 16 GB RAM
- VirtualBox installe
- Genymotion installe

## Etapes realisees

### 1. Telechargement de Mobexler
- Lien : https://drive.google.com/file/d/1rd8g3bmK_XMTtb6PlcfIwjyoJ-mEhAk5/view
- Fichier : Mobexler.ova

### 2. Import dans VirtualBox
- Fichier -> Importer un appareil virtuel
- Selectionner Mobexler.ova

### 3. Premier demarrage
- Login : mobexler
- Mot de passe : mobexler
<img width="1600" height="806" alt="image" src="https://github.com/user-attachments/assets/4421b8f6-3db6-472e-b578-127ecb26cd2a" />


### 4. Verification reseau NAT
Commande : ip a
Interface enp0s17 avec IP 10.0.2.15/24
<img width="1600" height="820" alt="image" src="https://github.com/user-attachments/assets/0751b9c0-40c4-445d-8dac-e65b0b89e219" />


Test ping :
ping -c 2 8.8.8.8
Resultat : 0% packet loss
<img width="1600" height="810" alt="image" src="https://github.com/user-attachments/assets/d4c409b5-27d2-4811-98fe-0789f5b40dcf" />


### 5. Configuration Host-Only
Dans VirtualBox (VM eteinte) :
- Configuration de Mobexler
- Carte 2 : Activer, mode "Acces par reseau prive hote" (Host-Only)
- Nom : VirtualBox Host-Only Ethernet Adapter (192.168.56.2)
<img width="1600" height="847" alt="image" src="https://github.com/user-attachments/assets/dbb88128-bc5d-456a-a04d-25c630d5105c" />


Demarrage de Mobexler puis verification : 
ip a -> 192.168.56.103 presente
<img width="1600" height="847" alt="image" src="https://github.com/user-attachments/assets/7ee8d4b2-bc8e-4274-bcd6-99c7d5275d80" />


### 6. Configuration Genymotion
- Demarrer emulateur Android
- IP de l'emulateur : 192.168.56.102:5555
<img width="1570" height="1016" alt="image" src="https://github.com/user-attachments/assets/ce2ea505-4a26-41f5-8ff5-69f62a81537b" />


### 7. Connexion ADB
Dans Mobexler :
adb connect 192.168.56.102:5555
adb devices
<img width="1600" height="858" alt="image" src="https://github.com/user-attachments/assets/d145f950-f468-4d59-ac90-802dcbd785a5" />

Resultat attendu :
192.168.56.102:5555 device

### 8. Snapshots cree
- CLEAN_BASELINE_TP1 : apres import et verification reseau
<img width="1600" height="844" alt="image" src="https://github.com/user-attachments/assets/ef4e8185-fc8b-489f-a334-e077a796337f" />

- LAB_READY_ADB_OK : apres configuration ADB fonctionnel
<img width="1600" height="848" alt="image" src="https://github.com/user-attachments/assets/69b97e7c-3089-45e2-8a76-b5feecb7b5a7" />


## Architecture reseau finale
- Mobexler NAT : 10.0.2.15 (acces Internet)
- Mobexler Host-Only : 192.168.56.103
- Genymotion : 192.168.56.102
- Hote Windows : 192.168.56.2

## Commandes utiles pour le lab
Verifier les interfaces : ip a
Tester la connexion avec cible : ping 192.168.56.102
Verifier ADB : adb devices
Redemarrer serveur ADB : adb kill-server && adb start-server
Se connecter a l'emulateur : adb connect 192.168.56.102:5555

## Retour a un etat propre
- Dans VirtualBox -> Machine -> Instantanes
- Selectionner LAB_READY_ADB_OK
- Restaurer

## Auteur
**H-oubane**

