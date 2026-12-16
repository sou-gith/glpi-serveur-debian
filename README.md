# Installation d'un serveur GLPI sur Debian
 
**Source :** tutoriel IT-Connect « Installation pas-à-pas de GLPI sur Debian »
**Contexte :** VM Debian 13 sous virt-manager (KVM), hôte Linux (Zorin OS), réseau NAT libvirt (virbr0)
 
**Objectif :** installer et sécuriser un serveur GLPI (gestion de parc et de tickets) sur une VM Debian, accessible depuis l'hôte par son IP (192.168.122.x).
 
| Paramètre | Valeur |
|---|---|
| Base de données | glpi_tssr |
| Utilisateur SQL | glpi_adm |
| Site Apache | glpi-tssr |
| Version de PHP | 8.4 (Debian 13) |
 
---
 
## Étape 1 — Réseau de la VM
 
La VM utilise le réseau NAT par défaut de libvirt (pont virtuel virbr0, plage 192.168.122.0/24). Elle reçoit une IP par DHCP et reste joignable depuis l'hôte.
 
Vérifier sur l'hôte que le réseau par défaut est actif :
 
```
sudo virsh net-list --all
```
 
Vérifier dans la VM qu'elle a bien une IP en 192.168.122.x :
 
```
ip a
```
 
> Pour rendre GLPI accessible aux autres postes du réseau local, il faudrait un vrai pont (br0 relié à la carte physique de l'hôte) à la place du NAT.
 
## Étape 2 — Mise à jour du système
 
```
sudo apt update && sudo apt upgrade -y
```
 
(Facultatif) Supprimer l'interface graphique, inutile sur un serveur :
 
```
sudo apt purge task-gnome-desktop gnome-shell
sudo apt autoremove
```
 
## Étape 3 — Installer Apache2, PHP-FPM et MariaDB
 
```
sudo apt install apache2 php-fpm mariadb-server -y
```
 
Extensions PHP nécessaires à GLPI :
 
```
sudo apt install php-{curl,gd,intl,mysql,zip,bcmath,mbstring,xml,bz2,ldap} -y
```
 
## Étape 4 — Base de données
 
Sécuriser MariaDB (mot de passe root, suppression des comptes anonymes...) :
 
```
sudo mariadb-secure-installation
```
 
Se connecter à MariaDB :
 
```
sudo mariadb -u root -p
```
 
Créer la base et un utilisateur qui n'a des droits que sur elle :
 
```sql
CREATE DATABASE glpi_tssr;
GRANT ALL PRIVILEGES ON glpi_tssr.* TO 'glpi_adm'@'localhost' IDENTIFIED BY 'MotDePasseRobuste';
FLUSH PRIVILEGES;
EXIT;
```
 
## Étape 5 — Télécharger GLPI
 
Vérifier d'abord la dernière version sur https://github.com/glpi-project/glpi/releases (11.0.4 utilisée pendant le TP, des versions plus récentes corrigent des failles).
 
```
cd /tmp
wget https://github.com/glpi-project/glpi/releases/download/11.0.4/glpi-11.0.4.tgz
sudo tar -xzvf glpi-11.0.4.tgz -C /var/www/
```
 
## Étape 6 — Droits et répertoires
 
Donner les fichiers à www-data (l'utilisateur d'Apache) :
 
```
sudo chown -R www-data:www-data /var/www/glpi
```
 
Sortir les dossiers sensibles de la racine web (recommandation de l'éditeur).
 
Configuration :
 
```
sudo mkdir /etc/glpi
sudo chown www-data /etc/glpi/
sudo mv /var/www/glpi/config /etc/glpi
```
 
Fichiers :
 
```
sudo mkdir /var/lib/glpi
sudo chown www-data /var/lib/glpi/
sudo mv /var/www/glpi/files /var/lib/glpi
```
 
Logs :
 
```
sudo mkdir /var/log/glpi
sudo chown www-data /var/log/glpi
```
 
Indiquer à GLPI où est la configuration :
 
```
sudo nano /var/www/glpi/inc/downstream.php
```
 
```php
<?php
define('GLPI_CONFIG_DIR', '/etc/glpi/');
if (file_exists(GLPI_CONFIG_DIR . '/local_define.php')) {
    require_once GLPI_CONFIG_DIR . '/local_define.php';
}
```
 
Indiquer où sont les fichiers et les logs :
 
```
sudo nano /etc/glpi/local_define.php
```
 
```php
<?php
define('GLPI_VAR_DIR', '/var/lib/glpi/files');
define('GLPI_LOG_DIR', '/var/log/glpi');
```
 
## Étape 7 — Configurer Apache2 et PHP-FPM
 
Créer le VirtualHost :
 
```
sudo nano /etc/apache2/sites-available/glpi-tssr.conf
```
 
```apache
<VirtualHost *:80>
    ServerName glpi-tssr
    DocumentRoot /var/www/glpi/public
 
    <Directory /var/www/glpi/public>
        Require all granted
        RewriteEngine On
 
        RewriteCond %{HTTP:Authorization} ^(.+)$
        RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]
 
        RewriteCond %{REQUEST_FILENAME} !-f
        RewriteRule ^(.*)$ index.php [QSA,L]
    </Directory>
 
    <FilesMatch \.php$>
        SetHandler "proxy:unix:/run/php/php8.4-fpm.sock|fcgi://localhost/"
    </FilesMatch>
</VirtualHost>
```
 
Activer le site et les modules, désactiver le site par défaut :
 
```
sudo a2ensite glpi-tssr.conf
sudo a2dissite 000-default.conf
sudo a2enmod rewrite proxy_fcgi setenvif
sudo a2enconf php8.4-fpm
```
 
Sécuriser les cookies de session (sinon GLPI affiche un avertissement) :
 
```
sudo nano /etc/php/8.4/fpm/php.ini
```
 
Modifier la ligne suivante :
 
```
session.cookie_httponly = on
```
 
Redémarrer les services :
 
```
sudo systemctl restart php8.4-fpm
sudo systemctl restart apache2
```
 
## Étape 8 — Installation depuis le navigateur
 
Depuis l'hôte, ouvrir `http://IP-de-la-VM/` (ou `http://glpi-tssr/` si le nom est déclaré dans le fichier hosts).
 
1. Choisir la langue, cliquer sur Installer.
2. Vérifier que tous les prérequis sont validés.
3. Renseigner la connexion à la base :
   - Serveur SQL : localhost
   - Utilisateur : glpi_adm
   - Mot de passe : celui de l'étape 4
4. Sélectionner la base glpi_tssr et terminer l'assistant.
 
Compte administrateur par défaut : **glpi / glpi**
 
## Étape 9 — Sécuriser après l'installation
 
- Changer le mot de passe des 4 comptes par défaut : glpi, tech, normal, post-only (ou désactiver ceux qui ne servent pas).
- Supprimer le fichier d'installation :
 
```
sudo rm /var/www/glpi/install/install.php
```
 
## Fichiers de configuration
 
Le dossier `config/` contient les fichiers utilisés pendant le TP :
 
- `glpi-tssr.conf` : VirtualHost Apache de GLPI
- `interfaces` : configuration réseau de la VM (DHCP sur ens3)
- `php-reglages.txt` : php.ini de PHP-FPM (ligne modifiée : `session.cookie_httponly = on`)
