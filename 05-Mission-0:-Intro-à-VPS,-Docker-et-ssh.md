Cette mission 0 sert à se familiariser avec des environnements réseaux (tels que les VPS), à comprendre les bases du fonctionnement de l'outil Docker et à mettre en place une sécurité ssh.


<br>
<br>
<br><a href="https://fr.wikipedia.org/wiki/Serveur_d%C3%A9di%C3%A9_virtuel">Qu'est-ce qu'un VPS?</a>*
<br>VPS signifie "Virtual Private Server" (en anglais) ou "Serveur dédié virtuel" et consiste en une division en plusieurs serveurs virtuels indépendants (avec chacuns des caractéristiques d'un serveur dédié).
<br>
<br>Avec ces mots clés dans Google: <blockquote>"que faire lorsqu'on recoit son VPS ovh"</blockquote>
on arrive sur cette vidéo (datant de 2014) qui explique les possibilités d'un VPS:
<a target="_blank" href="https://www.youtube.com/watch?v=3sZOPZaW55k">Tout savoir sur les VPS OVH en moins de 4 minutes</a>
<br>
<br><blockquote>Pour ce projet, l'école nous a fourni des VPS de chez OVH. |
Lien vers leur site officiel : <a href="https://www.ovh.com/fr/vps">OVH</a></blockquote>
<br><blockquote>Remarque: Sur ces VPS, un conteneur docker tourne dans lequel est installé une distribution Ubuntu Server 64bits en 14.04 (par défaut) ou directement en 16.04 (disponible dans les options de réinstallation du VPS dans "Select your operating system").
<br><img src="https://docs.ovh.com/cz/cs/vps/zaciname-s-vps/images/reinstall_menu.png" height="180" alt="ovh choix de l os">
<br>| Lien vers la documentation française d': <a href="https://doc.ubuntu-fr.org/virtualisation">Ubuntu virtualisation</a></blockquote>
<br>
<br><blockquote>
<br>Pour des questions de sécurité, le premier réflexe à avoir sur son docker est de vérifier la version d'Ubuntu en tapant:
<br><code>cat /etc/issue</code> 
<br>Ensuite pour connaître la version de son kernel Linux, taper: 
<br><code>cat /proc/version</code> 
<br>Finalement, réaliser les mise à jour Ubuntu, en faisant les commandes:
<br><code>sudo apt-get update</code>
<br><code>sudo apt-get upgrade</code>
<br>En effet, régulièrement des failles importantes peuvent apparaître, comme par exemple, la toute récente faille Spectre et Meltdown qui touche la couche hardware des serveurs et ordinateurs | Lien vers la documentation française d': <a href="https://wiki.ubuntu.com/SecurityTeam/KnowledgeBase/SpectreAndMeltdown">Ubuntu Security</a></blockquote>
<br>
<br><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/4/4e/Docker_%28container_engine%29_logo.svg/610px-Docker_%28container_engine%29_logo.svg.png" alt="Logo de Docker (source Wikipedia)" height="85">
<br><a href="https://fr.wikipedia.org/wiki/Docker_(logiciel)">Qu'est ce que Docker?</a>*
<br>Docker est un système de virtualisation par conteneur. Chaque conteneur est indépendant l'un de l'autre, comme un bac à sable ("sandbox") avec ses propres processus, sa propre arborescence, sa propre interface réseau. Ce système est réputé pour être peu gourmand en mémoire, pour avoir de bonnes performances et permettre une élasticité (seuls les services nécessaire tournent).
<br><img src="https://www.docker.com/sites/default/files/Container%402x.png" alt="Docker Conteneur" height="200"> 
<br><blockquote>Lien vers le site officiel de: <a href="https://www.docker.com">Docker</a></blockquote>
<br><blockquote>Remarque: Durant cette mission 0, nous utilisions la version "<a href="https://docs.docker.com/install/#platform-support-matrix">Docker Community Edition</a>" (disponible sur Mac, Linux et Windows) et "<a href="https://labs.play-with-docker.com">Play with Docker</a>" pour s'entraîner.</blockquote>
<br>
<br><a href="https://fr.wikipedia.org/wiki/Secure_Shell">Qu'est-ce que le ssh?</a>*
<br>Le ssh est un protocole de communication sécurisé nécessitant un échange de clés (privées et publiques) de chiffrement en début d'une connexion. Ensuite, les segments TCP sont authentifiés et chiffrés.
<br>
<br><blockquote>Pour créer sa paire de clés RSA:
<br><code>ssh-keygen -t rsa -b 4096 -f ./id_rsa</code>
<br>-b = bits | 4096 = le niveau de chiffrement | [ -f output_keyfile ]
<br>Le terminal demandera une passphrase, ensuite il va générer une clé "key fingerprint" et une clé aléatoire sous forme d'image ascii.
<br>
<br>L'étape d'après est de copier sa clé publique sur le server à atteindre dans le repertoire suivant: <code>.ssh/authorized_keys</code>
<br>Remarque: Ce répertoire est caché.
<br>La clé publique peut être copiée/collée manuellement (Attention, dans certains cas, le copier/coller rencontre des conflits au niveau du respect des standards de police de charactères, tels qu'utf-8, ascii, ...).
<br>Pour ne pas avoir de soucis, il vaut mieux passer par le terminal: 
<br><code>ssh-copy-id [userkey]_rsa user@remote-server-ip</code> 
<br>[userkey]_rsa = sa clé publique que l'on veut mettre sur un server distant | @remote-server-ip = l'adresse ip du server distant
<br>
<br>Une fois que tout est ok et que vous avez testé de vous connecter à votre server distant, il reste une étape à configurer:
<br>Sécuriser son accès au server en désactivant l'accès en mode root dans le fichier suivant (sur le server bien-entendu):
<br><code>/etc/ssh/sshd_config</code>
<br>Dedans, avec un éditeur de texte, comme par exemple Vi,Vim, aller à la ligne
<br><code>PermitRootLogin yes</code>
<br>et la modifier en <code>PermitRootLogin no</code>
<br>Sauver et quitter le fichier sshd_config.
<br>Redémarrer le service ssh pour qu'il prenne en compte, les nouveaux réglages:
<br>Sous ubuntu: <code>service ssh restart</code>
<br><code>sudo restart ssh</code>
<br><blockquote>Résumé: pour stopper/démarrer/redémarrer/ou connaître le status de la commande ssh
<br><blockquote><br><code>sudo stop ssh</code>
<br><code>sudo start ssh</code> 
<br><code>sudo restart ssh</code>
<br><code>sudo status ssh</code>
<br>Sous ubuntu:
<br><code>sudo service ssh restart</code>
<br><code>sudo service ssh status</code>
</blockquote>
<br>
<br><blockquote>*En complément du cours d'"Administration système et réseaux II" de Mme Virginie Van Den Schrieck, nous vous redirigeons vers le site de wikipédia. | <a href="https://fr.wikipedia.org/wiki/Serveur_d%C3%A9di%C3%A9_virtuel">VPS</a> | <a href="https://fr.wikipedia.org/wiki/Docker_(logiciel)">Docker</a> | <a href="https://fr.wikipedia.org/wiki/Secure_Shell">ssh</a></blockquote>

