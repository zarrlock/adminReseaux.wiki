Au cours de cette mission 1, il nous est demandé de concevoir une infrastructure Web et DNS.



Objectifs à atteindre:

<br><code> [V] </code>Mission 0: 00) Analyse du projet | organisation | répartition des activités => sur Trello Done
<br>
<br>Mission 1: 01 Schéma logique
<br>* ... est correct, lisible, légendé, commenté => à faire
<br>* Le schéma logique représente l’infrastructure réseau au niveau IP telle qu’elle pourrait être déployée chez le client
<br>* Le schéma logique distingue bien les différents subnets utilisés et leur agencement
<br>
<br>Mission 1: 02 Schéma physique
<br>* ... est correct, lisible, légendé et commenté
<br>* Le schéma physique permet de comprendre l’agencement des containers sur les VPS
<br>* Le schéma physique reprend l’adressage IP réel (externe et interne à Docker)
<br>
<br>Mission 1: 03) VPS
<br>* 1.1.1) Tous les VPS ont l’authentiﬁcation par clé sur un utilisateur non privilégié
<br>* 1.1.2) Tous les VPS ont un accès par clé pour vvandens
<br>* 1.1.3) Tous les VPS refusent l’accès SSH en root
<br>* 1.1.4) Fail2Ban est installé
<br>* 1.1.5) Seuls les ports correspondant aux services demandés sont ouverts (nmap)
<br>* 1.1.6) Un ﬁrewall est mis en place et est correctement sécurisé
<br>* 1.1.7) L’architecture est sécurisée (DMZ)
<br>* 1.1.8) BONUS : Le script d’audit DockerBench a été utilisé pour vériﬁer la sécurité du Container et cette dernière est ajustée en fonction
<br>
<br>Mission 1: 04) DNS
<br>
<br>Mission 1: 05) WEB
<br>
<br>Mission 1: 06) Rapport pour le Client | (2 à 3 pages maximum)
<br>- La forme du rapport est correcte (orthographe/style)
<br>- Le rapport est rédigé dans un langage compréhensible par le client
<br>- Le cahier des charges est complet et bien rédigé
<br>- Une deuxième section traduit le CdC en langage informatique et quantiﬁe éventuellement les besoins
<br>- Les alternatives possibles sont listées et comparées pour chaque service (ex : webdav vs smb)
<br>- La solution choisie est présentée et argumentée pour chaque service
<br>- Un état des lieux de ce qui fonctionne ou non est donné + estimation du temps nécessaire pour ﬁnaliser
<br>- Le client est informé des possibilités d’ajustement du produit (ajout/retrait d’utilisateurs par ex.) et des nécessités en maintenance
<br>
<br>Mission 1: 07) Rapport Technique | pour notre professeur
<br>* 1.5.1) Schémas réseaux logique
<br>* 1.5.2) Schémas réseaux physique
<br>* 1.5.3) Problèmes techniques rencontrés (et leur solution en cas de succès)
<br>* 1.5.4) une note sur la sécurité mise en place (VPS)
<br>* 1.5.5) une note sur la sécurité des services implémentés
<br>* 1.5.6) Demo du  déploiement de la solution adoptée
<br>* 1.5.7) Reflexion sur le monitoring des services déployés (procédure éventuellement automatisée)
<br>
<br>Le groupe a un GitHub => Done
<br>
<br>Mission 1: 08) Github => Wiki (avec procédure d'installations + doc + liens + tutos ... + rapport client et tech)
<br>- Le wiki est bien structuré
<br>- Le wiki reprend les schémas réseaux et les rapports remis
<br>- Le wiki a une section pour chaque service
<br>- Pour chaque service, une page explique comment l’installer
<br>- Pour chaque service, une page explique comment le conﬁgurer
<br>- Pour chaque service, une page explique comment le maintenir
(ajout d’utilisateur, etc.)
<br>- Pour chaque service, une page explique comment s’assurer qu’il fonctionne (procédure de validation voire de monitoring) (repris du rapport technique)
<br>- Pour chaque service, une page indique où trouver de l’information de troubleshooting en cas de problème (logs, etc.)
<br>
<br>
<br>Mission 1: 09) Github => mettre les fichiers de config de deploiement | Dockerfile
<br>Fichiers de config neécessaire pour le déploiement du réseau sur un ou plusieurs VPS + commentaires (Dockerfile et fichiers de configs spécifiques aux services)
<br>- Le groupe a mis les conﬁgs de chaque service sur le compte GitHub
<br>- Les conﬁgs sont claires et commentées
<br>- Un commit sur un dockerﬁle résulte en un nouveau build de l’image correspondante sur le Docker Hub
<br>- Les étudiants utilisent des Dockerﬁle pour générer les images de leurs containers
<br>- Une modiﬁcation de la conﬁguration donne lieu à un nouveau build d’image
<br>- Les données sont accessibles facilement dans les containers (volumes), par ex. pour le contenu des sites web
<br>- Les étudiants ont une utilisation avancée de Docker (ex : Docker Swarm, Kubernetes, …)
<br>
<br>Mission 1: 10) Github => backup | nos images sur DockerHub
<br>Les conﬁgs sont claires et commentées
<br>Un commit sur un dockerﬁle résulte en un nouveau build de l’image correspondante sur le Docker Hub
<br>