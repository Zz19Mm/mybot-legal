Politique de confidentialité — MyBot

Date d'entrée en vigueur : 20/12/2026 — dernière mise à jour : 20/12/2026

Cette politique explique, pour la version actuelle de MyBot, quelles données le bot collecte via l'API Discord, où elles sont conservées, combien de temps, avec qui elles peuvent être partagées, et comment chaque utilisateur peut les voir exporter, modifier ou supprimer.

MyBot est exploité par son équipe (ci-après « l'Équipe »). Le bot est hébergé par un prestataire d'hébergement (bot-hosting.cloud) qui ne reçoit que les fichiers nécessaires à son fonctionnement, pour le compte de l'Équipe. MyBot n'est pas un produit Discord, et Discord n'est pas responsable de l'exploitation du bot.

Conformément aux Conditions d'utilisation des développeurs de Discord et à sa Politique développeur : MyBot utilise les données uniquement pour fournir les fonctionnalités décrites ici, ne les vend ni ne les partage avec des courtiers de données, des réseaux publicitaires ou des services de monétisation, ne les utilise pas pour du profilage publicitaire, de la discrimination, des décisions d'éligibilité (emploi, logement, assurance…), ni pour entraîner des modèles d'intelligence artificielle. Les textes des messages ne sont conservés dans les fichiers du bot que dans le seul cas des sauvegardes Premium « Messages des salons » (voir §2), avec une durée de vie limitée.

1. Principes

- Minimisation : chaque système ne conserve que les données nécessaires à la fonctionnalité activée par les administrateurs du serveur. Les systèmes sont activés ou désactivés par serveur via /config.
- API officielle uniquement : MyBot fonctionne comme une application Discord (« bot ») avec son propre token, lu depuis une variable d'environnement de l'hébergeur, jamais écrit dans un fichier du projet. Aucun compte utilisateur, aucun token d'utilisateur, aucun endpoint non officiel.
- Pas de revente, pas de publicité : aucune donnée n'est vendue, cédée à des fins publicitaires, ni revendue sous quelque forme que ce soit.

2. Données collectées, système par système

Les identifiants traités sont, selon les systèmes : ID utilisateur, ID serveur, ID de salon, ID de message (référence technique), ID de rôle. Les pseudos et avatars affichés proviennent de Discord au moment des événements ; ils ne sont copiés de façon permanente que lorsque c'est indiqué ci-dessous.

Système	Données conservées dans les fichiers du bot
Niveaux / XP	XP par membre et par serveur, seuils atteints, configuration des paliers (si activé par le serveur). Le contenu des messages n'est pas lu pour l'XP : seuls l'auteur, l'horodatage et le délai anti-spam sont utilisés.
Invitations	Compteurs et traces « qui a invité qui » (codes et identifiants), sans lien cliquable conservé.
Prise de service	Temps de service cumulé, statut en service / hors service, pseudo affiché au moment de la prise de service.
Absences	Demandes d'absence : dates, motif et précisions saisis par la personne, statut, décision et motif de refus éventuel.
Avis / évaluations du staff	Notes et commentaires laissés sur des membres éligibles, auteur (ou « Anonyme »). Pour les avis anonymes, seule une empreinte SHA-256 de l'identifiant de l'auteur est conservée, uniquement pour permettre à l'auteur d'exporter ou de supprimer ses propres avis via /confidentialite — elle n'est jamais affichée.
Tickets	Métadonnées (créateur, assignation, priorité, statut, dates, salon). Le contenu des conversations n'est pas copié dans un fichier : à la fermeture, une transcription (1000 premiers messages du salon, pièces jointes sous forme de liens Discord) est envoyée uniquement dans le salon de logs configuré par le serveur, puis le salon de ticket est supprimé. Les images de bannières des panneaux de tickets, fournies par les administrateurs, sont conservées dans ticket_images/ tant que le système est configuré.
Événements / giveaways / sondages	Listes de participants, votes de sondages (anonymes ou non selon le réglage), résultats et gagnants des tirages.
Suggestions	Texte des suggestions, votes, et images jointes re-publiées dans le salon de suggestions du serveur.
Règlement	Liste des membres ayant accepté chaque système de règlement.
Autorôles / rôles de vérification / tagrôles	Configuration des rôles à attribuer. Le tag d'un membre (tag de clan Discord) est lu au moment de l'événement, via l'API officielle ; il n'est pas stocké.
Vérification (captcha)	Aucune donnée durable : le code et la session sont en mémoire, éphémères, avec expiration et nombre d'essais limité.
Arrivée / départ	Configuration des salons et messages ; les images de bienvenue sont générées à la volée, en mémoire.
Statistiques / statistiques globales	Compteurs agrégés par serveur (membres en ligne/hors ligne au moment du calcul si le système est activé, arrivées, départs, activité). Aucun historique de statut individuel n'est conservé.
Ping vocal	Identifiants de salons et de rôles configurés ; alertes ponctuelles dans le salon choisi.
Salon vocal permanent (/join)	Identifiant du salon vocal créé par serveur.
Sécurité / anti-raid	Score et niveau du serveur, incidents (type, sévérité, auteur/responsable/résolveur par identifiant, faits courts), historique d'actions du bot (200 entrées maximum), exemptions et listes blanches configurées. La détection anti-doublons conserve, en mémoire uniquement et 600 secondes maximum, une empreinte MD5 du contenu des messages — jamais le texte. Les alertes sont transmises au salon d'assistance restreint de l'Équipe (voir §5).
Journal technique (smartlog)	Journal interne d'erreurs et d'actions du bot : catégorie, serveur, acteur (identifiant), action, résultat, détail tronqué. 300 entrées maximum, rotation automatique. Il ne contient pas de contenu de message systématique ; un détail peut exceptionnellement reprendre un texte saisi par l'Équipe ou un administrateur (ex. raison de sanction).
Sauvegardes de structure (/backup)	Copie de la structure du serveur (rôles et permissions, catégories, salons, overwrites) et des sous-configurations du bot, créée par un administrateur. Durée de vie maximale : 90 jours, suppression automatique ensuite.
Sauvegardes « Messages des salons » (Premium)	Seul cas où le texte des messages est conservé dans un fichier : au maximum les 80 derniers messages de 40 salons textuels, avec pseudo affiché, avatar (URL), horodatage, identifiant d'auteur et liens de pièces jointes (les fichiers ne sont pas téléchargés). Option désactivée par défaut, activée par les administrateurs du serveur. Supprimée au plus tard après 90 jours, à la suppression d'une sauvegarde, à la demande d'un membre (voir §7) et quand le bot quitte le serveur.
Sauvegardes de données du bot	Copies horodatées des fichiers JSON de configuration du bot (jamais le token, jamais backups.json), avec empreintes SHA-256, conservées au maximum 10 par serveur (rotation).
Premium	Statut Premium Personne (identifiant, accordé par, date) et Premium Serveur (serveur, actif, accordé par, date), compteurs d'activité détaillés par jour (7 jours maximum).
Permissions MyBot	Droits accordés dans le bot par serveur (owners MyBot du serveur, accès équipe temporaire, administrateurs, membres, groupes internes).
Blacklist de l'Équipe (globale)	Pour chaque personne blacklistée par l'Équipe : raison, URLs de preuves éventuelles, identifiant du décideur, date. Voir l'exception du §7.
Historique transverse de l'Équipe	Historique des actions transverses de l'Équipe (blacklist, modération transverse, accès…) par utilisateur et par serveur.
Surveillance permanente	Liste des identifiants placés sous surveillance par le staff d'un serveur (bouton « Surveiller » du log-mybot), avec journalisation des messages et arrivées dans le salon log-mybot de ce serveur (voir §3).
Alertes blacklist	Trace des alertes publiées dans les log-mybot (pour ne pas les répéter pendant une même présence), pseudos et avatars affichés dans l'embed d'alerte au moment de l'événement.
Roblox (/roblox_id)	Le pseudo saisi est interrogé auprès de l'API publique Roblox au moment de la commande. Rien n'est conservé par le bot.

3. Contenus affichés dans les salons Discord du serveur

Plusieurs systèmes publient des informations dans les salons Discord du serveur lui-même, configurés par ses administrateurs. Ces publications sont des messages Discord ordinaires du serveur :

- Journaux de modération et journal MyBot (log-mybot) : le salon log-mybot est créé à l'ajout du bot sur un serveur ; selon les réglages du serveur, il peut recevoir les actions du bot, les commandes utilisées, les messages supprimés ou modifiés (contenu récupéré avant suppression), les arrivées/départs, les modifications de pseudos, les états vocaux, etc.
- Surveillance permanente : pour une personne placée sous surveillance par le staff (voir Conditions d'utilisation §5), ses messages (extraits jusqu'à 600 caractères, au plus un tracé par 30 secondes, salons de tickets exclus) et ses arrivées sont tracés dans le log-mybot du serveur.
- Transcriptions de tickets : envoyées uniquement dans le salon de logs choisi par le serveur (voir tableau §2).
- Alertes et embeds publics : avis, absences, arrivées/départs, résultats de giveaways/sondages, panels de règlement, de tickets, de suggestions, de hiérarchie…

Les fichiers du bot sont purgés selon le §4 et le §7 ; en revanche, la suppression des données du bot ne réécrit pas les messages déjà publiés dans les salons du serveur. Pour les faire disparaître, demander à un administrateur du serveur de purger ou supprimer le salon concerné (ou de le supprimer). Les administrateurs choisissent la visibilité de ces salons : il leur appartient de ne pas y exposer d'informations sensibles inutilement.

Le contenu des messages est lu en mémoire pour les fonctions qui l'exigent (anti-spam/anti-liens, logs, commandes préfixe, surveillance d'une personne désignée, transcription de ticket à la fermeture, snapshot Premium) : hors les cas décrits ci-dessus, il n'est pas écrit dans les fichiers du bot.

4. Durées de conservation

- Règle générale : les données d'un serveur sont conservées tant que le bot est présent sur ce serveur et que le système concerné y est utilisé.
- Quand le bot est retiré d'un serveur (retrait par un administrateur, expulsion, ou départ après blacklist du serveur) : toutes les données de ce serveur sont supprimées automatiquement sous un délai raisonnable — fichiers de configuration, XP, sécurité, sauvegardes de structure et de messages, sauvegardes de données du bot créées pour ce serveur, images de panneaux, copies de fichiers corrompus nettoyées de la même façon, et données serveur conservées côté Équipe (historique de serveur, blacklist de serveur, invitations mémorisées). Seule exception : l'entrée de blacklist utilisateur globale de l'Équipe, si la personne y figure (voir §7).
- Durées limitées spécifiques : sauvegardes de serveur et leurs messages 90 jours maximum ; incidents de sécurité 7 jours ; compteurs d'activité Premium 7 jours ; journal technique 300 entrées ; historique de sécurité 200 entrées ; archives de tickets plafonnées par serveur ; sauvegardes de données du bot 10 par serveur (rotation).
- Salons Discord du serveur (logs, journal, transcriptions…) : conservés jusqu'à ce que les administrateurs du serveur les purgent ou suppriment les salons (voir §3).

5. Partage et destinataires

Les données ne sont partagées qu'avec :

- Discord, via l'API officielle, pour publier les messages, embeds et actions du bot dans les serveurs où il est invité ;
- l'hébergeur (bot-hosting.cloud), en tant que prestataire qui stocke les fichiers du bot sur son infrastructure, uniquement pour faire fonctionner le service ;
- le serveur lui-même, dans ses salons configurés (logs, transcriptions, alertes, embeds publics — voir §3) ;
- le salon d'assistance restreint de l'Équipe, pour les alertes anti-raid et les messages /sos : nom du serveur, identifiant du propriétaire, identifiants impliqués, faits courts de l'incident (ex. hôte ou code d'invitation bloqué), et pour un /sos le texte saisi par l'auteur, tronqué (300 caractères affichés). Un bilan quotidien agrégé (noms de serveurs et compteurs) peut aussi y être publié. Ce salon n'est visible que par les personnes disposant du rôle d'alerte et les administrateurs du serveur support ;
- Roblox, uniquement lorsque quelqu'un utilise /roblox_id : le pseudo saisi est envoyé à l'API publique Roblox pour obtenir l'identifiant correspondant. Rien n'est conservé côté bot.

Aucune donnée n'est vendue, cédée à des courtiers de données, à des réseaux publicitaires ou à des services de monétisation ; elle n'est utilisée ni pour du marketing ciblé, ni pour entraîner des modèles d'IA, ni hors des finalités décrites ici (sauf agrégats anonymisés impossibles à rattacher à une personne).

Lors d'une restauration de sauvegarde, les anciens messages sont repostés par un webhook créé pour l'occasion dans le salon cible, avec un avertissement explicite en tête de salon indiquant qu'il s'agit d'une reprise de sauvegarde, pseudos et avatars d'origine affichés, et mentions neutralisées. Le webhook est supprimé ensuite.

6. Sécurité

- Le token du bot vit dans une variable d'environnement de l'hébergeur ; il n'est jamais écrit dans les fichiers du projet ni copié dans les sauvegardes.
- Les écritures de fichiers sont atomiques (fichier temporaire + remplacement, avec synchronisation sur disque) : un crash ne corrompt pas les données, et un fichier illisible est mis de côté au lieu d'être écrasé silencieusement.
- Les données sont stockées dans l'espace serveur de l'hébergeur, accessible uniquement avec les identifiants de l'exploitant ; l'accès est limité aux personnes autorisées de l'Équipe. MyBot ne chiffre pas le contenu des fichiers applicatifs eux-mêmes : la protection repose sur le contrôle d'accès de l'hébergement et la confidentialité des identifiants d'accès, qui doivent être gardés secrets et renouvelés en cas de divulgation.
- Les sauvegardes de données du bot comportent des empreintes SHA-256 permettant de détecter toute altération.
- En cas d'accès non autorisé avéré à des données, l'Équipe en informera les utilisateurs concernés et Discord conformément aux Developer Terms, et remédiera à l'incident.

7. Tes droits : voir, exporter, supprimer

À tout moment, chaque utilisateur peut, dans le serveur via /confidentialite ou en message privé du bot (même fonction, accessible même après avoir quitté le serveur ou y avoir été sanctionné) :

1. Voir les catégories de données conservées le concernant ;
2. Exporter ses données : un fichier JSON lui est envoyé, visible uniquement par lui (réponse éphémère). En message privé, l'export agrège tous les serveurs où le bot est présent ;
3. Supprimer :
   - « dans ce serveur » : ses données sur le serveur courant, y compris ses messages présents dans les sauvegardes Premium (et le bloc entier d'un ancien snapshot non attribuable, pour ne pas affirmer un effacement impossible à garantir) ;
   - « partout » : ses données sur tous les serveurs où le bot est présent, y compris son statut Premium Personne. Cette action ne supprime que les données de la personne qui la demande.

La suppression est immédiate dans les fichiers du bot et irréversible. Les copies déjà publiées dans les salons Discord du serveur (logs, journal, transcriptions, surveillance) ne sont pas réécrites : voir le §3 pour les faire disparaître via un administrateur du serveur.

Exception étroite : l'entrée de blacklist active de l'Équipe (raison, preuves, décideur, date) est conservée tant que la personne est blacklistée, afin de ne pas permettre le contournement d'une sanction de sécurité. Elle est incluse dans l'export de la personne, et peut être contestée à tout moment auprès de l'Équipe (voir §9) — un retrait de blacklist (=unblacklist) supprime alors l'entrée. L'historique d'actions, lui, suit le droit à l'effacement ordinaire.

Pour toute autre demande (correction, question), contacter l'Équipe via le §9. Ni les absences, avis, tickets ni /sos ne doivent contenir d'informations sensibles (santé, finances, documents d'identité…) : les administrateurs des serveurs et l'Équipe choisissent des salons de logs à visibilité appropriée, mais la prudence commence par ce que chacun écrit.

8. Âge et contenus

MyBot est destiné aux utilisateurs Discord âgés d'au moins 13 ans (ou l'âge minimal requis dans leur pays). Les administrateurs de chaque serveur sont responsables de l'adéquation des salons où le bot est configuré avec leur audience, notamment les salons de logs visibles par certaines catégories de membres.

9. Contact, signalements et réclamations

- Serveur d'assistance MyBot : https://discord.gg/Ne64dNK48j — c'est le canal privilégié pour toute question, demande de suppression/correction, contestation d'une sanction ou d'une surveillance, et signalement d'un problème ou d'une violation en lien avec le bot, qui sera examiné et traité par l'Équipe.
- Dans un serveur utilisateur : /sos pour une urgence, les tickets du serveur pour le staff du serveur, /confidentialite pour tes données, et les boutons « Conditions d'utilisation » / « Politique de confidentialité » de /help pour ces documents.
- Aucune adresse e-mail publique n'est publiée : le serveur d'assistance fait office de point de contact unique et tracé.

10. Modifications

Cette politique peut évoluer. La version en vigueur est celle accessible depuis le bot (/help → boutons documents, et /confidentialite → « Documents »), datée en tête de document. Les modifications substantielles de collecte ou de conservation seront signalées avant leur entrée en vigueur par une mise à jour de cette date et, lorsque c'est possible, dans le salon d'assistance.
