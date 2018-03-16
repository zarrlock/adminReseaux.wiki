<h2>Au cours de cette mission 1, il nous est demandé de concevoir une infrastructure Web et DNS.</h2>
<br><a href="https://fr.wikipedia.org/wiki/Site_web">Qu'est-ce qu'une infrastrucure Web?</a>*
<br>Une infrastructure Web se compose d'éléments hardware (server web, base de données) et software (Navigateurs internet | "web browser" (en anglais), comme par exemple les plus connus: Chrome, Firefox, Safari et Edge). 
<br>Ces navigateurs permettent d'accepter et d'envoyer des requêtes HTTP avec du contenu (qui sont des pages web, càd des fichiers html et des éléments annexes (images, musiques, vidéos, fichiers de mise en page CSS, scripts javascript, certificats ...).
<br>
<br><img src="https://upload.wikimedia.org/wikipedia/commons/8/88/Server-side_websites_programming_languages.PNG" alt="repartition des langages de programmations utilisés sur les serveurs Web" height="160">
<br>Graphique représentant la répartition des langages de programmations utilisés sur les serveurs Web le 28 avril 2016.
<br>*<code>Source <a href="https://fr.wikipedia.org/wiki/Site_web">wikipedia</a></code>
<br>
<br>Dans le cadre de ce projet, notre choix s'est porté sur Apache en tant que server Web car il est très utilisé dans le monde des servers pour sa robustesse et sa large communauté derrière.
<br>1. Pour la création d'une image web:
<br>Voir dans le repertoire: <code>web/Dockerfile</code>
<br><code>docker build -t user/web:latest .</code>
<br>2. Pour démarrer une image web:
<br>Voir le fichier: <code>web/run.sh</code> 
<br><code>Remarque: Attention à l'écrasement des données de volumes dans le container.</code>
<br><code>docker cp web:/etc/apache2 ./etc</code>
<br><code>docker cp web/etc/ssl ./ssl</code>
<br>
<br>
<br><a href="https://fr.wikipedia.org/wiki/Domain_Name_System">Qu'est-ce qu'une infrastrucure DNS?</a>*
<br>
<br>Pour le server DNS, nous utilisons Bind.
<br>1. Pour démarrer une image DNS:
<br>Voir le fichier:  <code>bind/run.sh</code>
<br>Accéder à https://remote-server-ip:10000/ , onglet serveur BIND
<br>Créer une zone user.ephec-ti.be avec master NS en ns.user.ephec-ti.be
<br>Créer un A record en www.user.ephec-ti.be vers xxx.xx.xxx.xxx (adresse ip)
<br>Créer 2 CNAME de b2b & intranet vers www
<br>Appliquer la configuration
<br>En option: Modifier le fichier <code>/etc/hosts</code> en attendant le glue record
<br>
<br>
<br>Mettre à jour le server Apache
<br>Voir le fichier: <code>web/run.sh </code>
<br>Détruire image
<br>Supprimer port mapping (sera dans le reverse proxy nginx qui servira de cache pour les éléments les plus souvent requis)
<br>Créer 3 virtual hosts dans <code>etc/sites-availables</code>
<br><code>docker exec web a2ensite www</code>
<br><code>docker exec web a2ensite b2b</code>
<br><code>docker exec web a2ensite intranet</code>
<br><code>docker exec web a2ensite service apache2 reload</code>
<br>Modification du fichier <code>etc/ports/conf</code> avec <code>listen 80</code> qui devient <code>listen 8080</code>
