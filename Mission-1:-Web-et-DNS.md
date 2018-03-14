Objectifs à atteindre:

<br>Mission 0: 00) Analyse du projet | organisation | répartition des activités => sur Trello Done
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
<br>* 1.1.2)Tous les VPS ont un accès par clé pour vvandens
<br>* 1.1.3) Tous les VPS refusent l’accès SSH en root
<br>* 1.1.4)Fail2Ban est installé
<br>* 1.1.5) Seuls les ports correspondant aux services demandés sont ouverts (nmap)
<br>* 1.1.6)Un ﬁrewall est mis en place et est correctement sécurisé
<br>* 1.1.7)L’architecture est sécurisée (DMZ)
<br>* 1.1.8)BONUS : Le script d’audit DockerBench a été utilisé pour vériﬁer la sécurité du Container et cette dernière est ajustée en fonction
<br>
<br>
<br>
<br>
<br>GitHub