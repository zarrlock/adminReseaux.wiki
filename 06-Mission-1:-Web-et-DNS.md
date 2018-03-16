<h2>Au cours de cette mission 1, il nous est demandé de concevoir une infrastructure Web et DNS.</h2>
<br><a href="https://fr.wikipedia.org/wiki/Site_web">Qu'est-ce qu'une infrastrucure Web?</a>*
<br>Une infrastructure Web se compose d'éléments hardware (server web, base de données) et software (Navigateurs internet | "web browser" (en anglais), comme par exemple les plus connus: Chrome, Firefox, Safari et Edge). 
<br>Ces navigateurs permettent d'accepter et d'envoyer des requêtes HTTP avec du contenu (qui sont des pages web, càd des fichiers html et des éléments annexes (images, musiques, vidéos, fichiers de mise en page CSS, scripts javascript, certificats ...).
<br>
<br><img src="https://upload.wikimedia.org/wikipedia/commons/8/88/Server-side_websites_programming_languages.PNG" alt="repartition des langages de programmations utilisés sur les serveurs Web" height="160">
<br>Graphique représentant la répartition des langages de programmations utilisés sur les serveurs Web le 28 avril 2016.
<br>*<code>Source <a href="https://fr.wikipedia.org/wiki/Site_web">wikipedia</a></code>
<br>
<br>1. Pour la création d'une image web
<br>Voir web/Dockerfile
<br><code>docker build -t user/web:latest .</code>
<br>2. Pour démarrer une image web
<br>Voir web/run.sh 
<br><code>Remarque: Attention à l'écrasement des données de volumes dans le container.</code>
<br><code>docker cp web:/etc/apache2 ./etc</code>
<br><code>docker cp web/etc/ssl ./ssl</code>
<br>
<br>
<br>
<br>
<br>
