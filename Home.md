
apt-get update
apt-get upgrade

Modifier le port ssh
vi /etc/ssh/sshd_config
# Port 22
/etc/init.d/ssh restart


Modif mdp root
passwd root

Creer un super user
adduser username
usermod -aG sudo username



sudo apt-get install unzip
sudo chown rhum:root -R /opt

Désactiver l’accès au serveur via l’utilisateur root
vi /etc/ssh/sshd_config
# Authentication: 
LoginGraceTime 120
PermitRootLogin yes 
StrictModes yes
Remplacez le yes par no pour la ligne PermitRootLogin.
/etc/init.d/ssh restart


INSTALLER ET CONFIGURER FAIL2BAN


Installation de GIT
git config --global user.name "testuser"
git config --global user.email "testuser@example.com"
git config --list
