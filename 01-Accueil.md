<h2>L'entreprise "Woody Toys"</h2>
<br>Ce Wiki représente une mise en pratique du cours d'<strong>"Administration système et réseaux II"</strong> de 2ème année TI de l'<a href="http://www.ephec.be/cours-du-jours/nos-formations/informatique-3">Ephec LLN</a>.
<br>Le défi est de déployer une infrastructure réseau tenant compte de l’infrastructure DNS, Web, mail, VoIp et du partage de fichiers, le tout sous <a href="https://www.docker.com">Docker</a>.
<br>
<br>Ce petit tour d'horizon vous est proposé par Shantou François et Xavier De Beck du groupe 6.
<br>
<br>
<br><code><b>Woody Toys est une entreprise (fictive) qui conçoit et vend des jouets artisanaux en bois.</b></code>
<br>
<br><blockquote><strong>Situation actuelle:</strong>
<ul>
<li>L'entreprise dispose d'un atelier de productions, d'un entrepôt de stockage et d'un bureau administratif.</li><br>
<li>L'implantation est équipée d'internet et dispose d'un ERP Web, seulement accessible depuis le réseau interne et permettant la gestion de la clientèle, des produits en stock et des commandes. La vente se fait en B2B uniquement.</li><br>
<li>L'entreprise possède actuellement un site Web statique qui lui sert de catalogue de produits.</li>
</ul></blockquote>
<br>
<br><blockquote><strong>Consignes/Cahier des charges:</strong>
<br>
<ul>
<li><b>L'entreprise Woody Toys souhaite renouveler son infrastructure réseau en la délocalisant chez un consultant informatique.</b></li> 
<br>
<li>L'entreprise veut conserver son <b>site internet</b> www.woodytoys.be qui sera <b>www.wt6.ephec-ti.be</b> dans ce cadre du projet. <br>Elle souhaite aussi un <b>site dynamique d'e-commerce B2B</b> qui sera <b>b2b.wt6.ephec-ti.be</b> et qui permettra aux revendeurs de pouvoir passer leurs commandes en relation avec une base de données.</li>
<br>
<li>Woody Toys veut un <b>ERP à usage interne</b> pour ses employés avec un accès à internet et qui portera l'adresse: <b>intranet.wt6.ephec-ti.be</b>.
</li>
</ul></blockquote>
<br>
<br><strong>Schéma réseau logique:</strong>
<br>Le schéma logique représente le réseau "réel" de l'entreprise.
<br>A venir.
<br>
<br><strong>Schéma réseau physique:</strong>
<br>Ce schéma physique représente l'implémentation du réseau "virtuel" déployé via des conteneurs Docker dans les VPS (fournis par l'école).
<br>A venir.