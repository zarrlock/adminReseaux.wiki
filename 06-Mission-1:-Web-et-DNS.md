<h2>Au cours de cette mission 1, il nous est demandé de concevoir une infrastructure Web et DNS.</h2>
<br><a href="https://fr.wikipedia.org/wiki/Site_web">Qu'est-ce qu'une infrastrucure Web?</a>*
<br>Une infrastructure Web se compose d'éléments hardware (server web, base de données) et software (Navigateurs internet | "web browser" (en anglais), comme par exemple les plus connus: Chrome, Firefox, Safari et Edge). 
<br>Ces navigateurs permettent d'accepter et d'envoyer des requêtes HTTP avec du contenu (qui sont des pages web, càd des fichiers html et des éléments annexes (images, musiques, vidéos, fichiers de mise en page CSS, scripts javascript, certificats ...).
<br>
<br><img src="https://upload.wikimedia.org/wikipedia/commons/8/88/Server-side_websites_programming_languages.PNG" alt="repartition des langages de programmations utilisés sur les serveurs Web" height="160">
<br>Graphique représentant la répartition des langages de programmations utilisés sur les serveurs Web le 28 avril 2016.
<br>
<br>
<br>Dans le cadre de ce projet, notre choix s'est porté sur Apache en tant que server Web car il est très utilisé dans le monde des servers pour sa robustesse/fiabilité, sa large communauté (FAQ, aides, tutoriels ...), son côté Open source, ses possibilités de nombreuses fonctionnalités multi-plateformes (windows, Unix, Mac OS,...), pour son usage comme contenu sécurisé (en SSL, TLS), ses modules d'authentifications (mod_access, mod_auth, mod_digest), sa compatibilité avec plusieurs langages de programmations répandus (Python,Perl,Php,Tcl,...).
<br>
<br>1. Pour la création d'une image web:
<br>Voir dans le repertoire: <code>web/Dockerfile</code>
<br><code>docker build -t user/web:latest .</code>
<br>
<br>2. Pour démarrer une image web:
<br>Voir le fichier: <code>web/run.sh</code> 
<br><code>Remarque: Attention à l'écrasement des données de volumes dans le container.</code>
<br><code>docker cp web:/etc/apache2 ./etc</code>
<br><code>docker cp web/etc/ssl ./ssl</code>
<br>
<br>
<br><a href="https://fr.wikipedia.org/wiki/Domain_Name_System">Qu'est-ce qu'une infrastrucure DNS?</a>*
<br>Une infrastructure DNS établit la correspondance entre les adresses IP et les noms de domaines pleinement qualifiés (FQDN : Fully Qualified Domain Name). Grâce à ça, plus besoin de devoir se rappeller des adresses IP. Les machines sur lesquels s'exécutent le service DNS sont appellés serveurs de nom.
<br>
<br>
<br><blockquote>Pour ce projet, nous utilisons Bind (Berkley Internet Naming Daemon) comme server DNS (fourni avec Ubuntu).
<br>Ce programme est couramment utilisé sur une plateforme Linux. Il a l'avantage d'être Open Source, stable, supporte les multiprocesseurs, permet la gestion d'IPv6, possède une grosse communauté (aides, tutoriels, manuels, FAQ...).<br>
<br>Nous avons utilisé une image docker bind fournie sur la plateforme d'échange de liens sur le site de l'Ephec.
<br>
<br>1) Pour cela, on commence par utiliser la commande suivante:
<br><code>sudo docker pull sameersbn/bind</code>
<br>
<br>2) Ensuite, on tape ceci:
<br><code>docker run --name bind -d --restart=always --publish 53:53/tcp --publish 53:53/udp --publish 10000:10000/tcp -v /home/shantou/bind/:/data sameersbn/bind:latest</code>
<br>| Rmq: Le port 10000 pour permet une gestion et configuration via une interface Web.

<br>3) Pour entrer dans le docker de "bind", on écrit ceci:
<br><code> sudo docker -ti bind bash<code>

<br>4) Puis, on se déplace dans l'arborescence suivante:
<br><code> etc/bind</code> 
<br>pour modifier trois fichiers.

<br>5) Après, on installe un éditeur de texte "nano" (s'il n'est pas présent):
<br><code>sudo apt-get install nano</code>
<br>Rmq: celui permet une bonne prise en charge du copier/coller avec respect de norme UTF-8, ASCII.
<br>
<br>6) On crée un répertoire appellé "zones"
<br><code>mkdir zones</code>
<br>
<br>7) Ensuite, on crée un fichier "db.wt6.ephec-ti.be" qui va s'appeller:
<br><blockquote>
 <br><code>
 ;
 ; BIND reverse data file for broadcast zone  et qui contient 
 ;
 $TTL	604800
 @  	IN	SOA	localhost. root.localhost. (
		      1		; Serial
		 604800		; Refresh
		  86400		; Retry
		2419200		; Expire
		 604800 )	; Negative Cache TTL
 ;
 @  	IN	NS	localhost.</code></blockquote>

<br> 8) modifier en:
<blockquote>
 <br><code>
zone "wt6.ephec-ti.be"{ 
 type master; 
 file "/etc/bind/zones/db.wt6.ephec-ti.be"; 
}; </code></blockquote>
<br>
| Remarque: db = une convention
<br>
<br>9) Après, on modifie les options du fichier "named.conf.options"

<br>10) Modifier forwarders (retirer les lignes de commentaires) et mettre  8.8.8.8 et/ou 8.8.4.4  pour utiliser Google comme forwarders.
<br>
<br>11)Si requis, on relance le container "bind"
<br><code>/etc/init.d/bind9 reload</code>

<br>12)Si l'on veut voir des status sur les dockers qui tournent, on tape:
<br><code>docker ps -a</code>
<br>
<br>13) La commande pour voir les nameservers NS est:
<br><code>dig -t ephec-ti.be</code>
</blockquote>


<br>1. Pour démarrer une image DNS:
<br>Voir le fichier:  <code>bind/run.sh</code>
<br>Accéder à https://remote-server-ip:10000/ , onglet serveur BIND
<br>Créer une zone user.ephec-ti.be avec master NS en ns.user.ephec-ti.be
<br>Créer un A record en www.user.ephec-ti.be vers xxx.xx.xxx.xxx (adresse Ip du VPS).
<br>Créer deux CNAME de b2b & intranet vers www.
<br>Appliquer la configuration
<br>En option: Modifier le fichier <code>/etc/hosts</code> en attendant le glue record
<br>
<br>
<br>Mettre à jour le server "Apache".
<br>Voir le fichier: <code>web/run.sh </code>
<br>Détruire image
<br>Supprimer port mapping (sera dans le reverse proxy nginx qui servira de cache pour les éléments les plus souvent requis).
<br>Créer trois virtual hosts dans <code>etc/sites-availables</code>
<br><code>docker exec web a2ensite www</code>
<br><code>docker exec web a2ensite b2b</code>
<br><code>docker exec web a2ensite intranet</code>
<br><code>docker exec web a2ensite service apache2 reload</code>
<br>Modification du fichier <code>etc/ports/conf</code> avec <code>listen 80</code> qui devient <code>listen 8080</code>
<br>
<br>*<code>Source <a href="https://fr.wikipedia.org/wiki/Site_web">wikipedia</a></code>
