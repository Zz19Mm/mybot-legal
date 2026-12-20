Conditions d'utilisation — MyBot

Dernière mise à jour : 20/12/2026

Ces conditions encadrent l'utilisation de MyBot, application Discord d'administration et de modération de serveurs, exploitée par son équipe (ci-après « l'Équipe »). En ajoutant MyBot à un serveur Discord ou en l'utilisant, les administrateurs de ce serveur et ses membres acceptent ces conditions ainsi que la Politique de confidentialité.

MyBot fonctionne conformément aux Conditions d'utilisation de Discord, aux Conditions d'utilisation des développeurs (Developer Terms of Service) et à la Politique développeur (Developer Policy) de Discord. En cas de conflit entre ces documents et celles de Discord, celles de Discord prévalent.

1. Ce que fait MyBot

MyBot fournit aux serveurs Discord des outils configurables par leurs administrateurs via /config : règlement et vérification, tickets, niveaux et XP, rôles automatiques (autorôles, tagrôles, rôles de vérification), arrivée/départ, invitations et statistiques, événements, giveaways et sondages, suggestions, avis du staff, absences, prise de service, hiérarchie affichée, salons vocaux, journaux de modération et journal du bot (log-mybot), protections anti-raid / anti-spam / anti-nuke, sauvegardes et restauration de structure de serveur, et commandes personnalisées par serveur.

Les boutons d'alerte /securite et /sos donnent accès, pour les serveurs autorisés, au système de sécurité centralisé décrit au §5.

2. Commandes

Commandes slash / — notamment /help, /config, /confidentialite, /securite, /sos, /suggestion, /sauvegardes, /whitelist, /owner, /backup, /ban, /kick, /clear, /ping. Chaque commande est soumise à une garde globale de permissions : sans droit explicite sur le serveur, elle est refusée. Les boutons et menus des panneaux revérifient les droits à chaque interaction.

Commandes préfixe = — réservées à l'Équipe du bot, jamais aux membres d'un serveur utilisateur. Elles servent à l'exploitation et à la sécurité transverse du bot :

Commande	Usage
=help	Aide des commandes préfixe (Équipe uniquement)
=owner list / acces / role / premium / add premium	Administration des serveurs et du Premium
=servers / =leave <id>	Liste des serveurs du bot / départ du bot d'un serveur
=ban, =kick, =clear, =supprimer-role	Modération transverse (voir les règles du §4)
=information <@membre>, =history <@membre>	Consultation auteur, blacklist et sanction transverse
=blacklist / =unblacklist	Liste noire de l'Équipe (personnes signalées à tous les serveurs)

Les commandes préfixe ne laissent pas de message apparent dans le salon d'invocation (le message d'invocation est supprimé), mais toutes sont tracées dans le journal technique du bot et, quand cela s'applique, dans l'historique du serveur ou de l'utilisateur concerné.

3. Responsabilités

- Les administrateurs du serveur sont responsables de la configuration installée (y compris les salons de logs choisis et leur visibilité), des décisions de modération prises via les boutons et commandes du serveur, des lots et conditions des giveaways qu'ils organisent, et du respect des règles Discord par leurs membres dans les usages qu'ils activent. L'ajout du bot par les invitations du serveur vaut acceptation de ces conditions pour le serveur.
- L'Équipe est responsable du fonctionnement technique du bot, des commandes préfixe, de la blacklist globale et des interventions transverses décrites au §4 et §5.
- Les membres sont responsables de leurs contenus (messages, tickets, suggestions, absences, avis) et de ne pas les utiliser pour contourner une sanction, harceler, ou violer les règles Discord.

4. Modération transverse de l'Équipe et hiérarchie

Les commandes transverses de l'Équipe (=ban, =kick, =clear, =supprimer-role, historique transverse) existent pour lutter contre le contournement de sanctions (ban evasion) et les abus visant le bot lui-même ou ses serveurs utilisateurs. Leur usage est encadré techniquement :

1. Aucun avantage de rang : une personne ne peut jamais agir, via le bot, sur un rôle ou un membre placé aussi haut ou plus haut qu'elle-même dans la hiérarchie du serveur concerné — le bot le refuse, y compris à l'Équipe. Les actions sur le propriétaire d'un serveur ou sur le bot lui-même sont impossibles.
2. Pas d'accès administrateur par défaut : l'Équipe n'a aucun accès d'administration dans un serveur utilisateur sans autorisation. L'accès équipe temporaire (=owner acces) est accordé serveur par serveur, tracé, et expire à chaque démarrage du bot ; il doit être renouvelé pour être utilisé à nouveau. Les droits permanents d'« owner MyBot » d'un serveur ne peuvent être attribués que dans le cadre de /owner, par le propriétaire du serveur ou un owner MyBot déjà habilité sur ce serveur, et sont révocables par le propriétaire du serveur.
3. Rôle d'intervention anti-raid : pour faire face à un raid en cours, l'Équipe peut utiliser =owner role, qui attribue à l'owner du bot qui l'invoque un rôle d'administrateur dans le serveur concerné, placé sous le rôle du bot. Ce rôle est réservé aux owners du bot, est journalisé (journal technique et logs de l'Équipe), peut être retiré à tout moment par l'Équipe (=owner → retrait du rôle), et le rôle vide est nettoyé automatiquement. Le propriétaire du serveur peut retirer la permission « Gérer les rôles » du bot, ou retirer le bot du serveur, à tout moment pour y mettre fin.
4. Traçabilité et contestation : chaque action transverse est historisée (journal technique + historique serveur/utilisateur) et peut être contestée auprès de l'Équipe (§9).

5. Blacklist globale, alertes dans le log-mybot et surveillance

5.1 Blacklist de l'Équipe

L'Équipe maintient une liste noire globale des personnes dont le comportement justifie une vigilance particulière sur l'ensemble des serveurs utilisant MyBot (abus envers le bot, raids coordonnés, contournement de sanctions…), via =blacklist <personne> <raison>. La personne est prévenue par message privé du bot, avec le lien du serveur d'assistance où contester.

Il n'y a aucun kick automatique : ni à l'arrivée d'une personne blacklistée sur un serveur, ni au moment où elle est ajoutée à la blacklist, ni via une option activable. La mécanique est la suivante :

- à l'arrivée d'une personne blacklistée sur un serveur (ou lors de sa présence détectée au démarrage du bot, ou lorsqu'elle est blacklistée alors qu'elle est déjà présente), MyBot publie une alerte dans le salon log-mybot de ce serveur, en pingant le rôle Fondation configuré par le serveur, avec l'identité de la personne, son identifiant, la raison de la blacklist et son ancienneté ;
- l'alerte propose trois boutons au staff habilité : 🔨 Ban, 👢 Kick, 👉 Surveiller. Ban/Kick exigent le même niveau de droit que les commandes /ban et /kick, le respect de la hiérarchie de l'acteur et l'immunité du propriétaire du serveur ;
- chaque serveur reste libre de ne rien faire, de bannir, d'expulser, ou de surveiller.

5.2 Surveillance permanente

Le bouton 👉 Surveiller place la personne sous surveillance permanente pour ce serveur uniquement, décision du staff ou de la Fondation du serveur, journalisée dans le log-mybot. Concrètement :

- ses arrivées sont signalées dans ce salon ;
- ses messages y sont tracés par extraits (au plus un tracé par 30 secondes, salons de tickets exclus) ;
- ses sanctions anti-raid sont alourdies d'un cran par rapport aux autres membres : par exemple, un spam qui vaudrait un mute pour un membre ordinaire vaut une expulsion pour une personne surveillée, et une participation à une vague de raid qui vaudrait une expulsion vaut un bannissement ;
- un second clic sur le bouton retire la surveillance.

La personne peut voir cette surveillance dans son export /confidentialite et la contester selon le §9. La surveillance ne concerne que les personnes désignées par le staff d'un serveur ; elle ne s'étend pas aux autres serveurs.

5.3 Protections automatiques des serveurs

Les protections anti-raid, anti-spam, anti-liens, anti-mentions, anti-nuke et anti-bots sont configurées par les administrateurs de chaque serveur (niveaux, actions autorisées, exemptions, whitelist). Lorsqu'elles sont activées, elles peuvent supprimer des messages, rendre muet, retirer des rôles dangereux, expulser ou bannir automatiquement les comptes détectés, toujours dans la limite des permissions du bot et des garde-fous de hiérarchie (jamais le propriétaire du serveur ni le bot lui-même ; administrateurs sanctionnés uniquement si le réglage du serveur l'autorise). Les comptes blacklistés globalement et les personnes sous surveillance (§5.2) y subissent des sanctions alourdies d'un cran.

Le honeypot (salon piège anti-raid) avertit explicitement dans le salon que tout message y entraîne la sanction configurée ; seuls le propriétaire du serveur, les administrateurs, les membres de la whitelist du serveur et les personnes au-dessus du bot en sont exemptés. Seul le message écrit dans le salon piège est supprimé : aucune purge d'autres messages du membre n'est effectuée.

Les alertes de raid et les messages /sos sont transmis au salon d'assistance restreint de l'Équipe pour prise en charge commune (voir Politique de confidentialité §5) ; les invitations générées depuis ces alertes sont temporaires (un usage, une heure).

6. Sauvegardes et restauration

/backup permet à un administrateur autorisé d'un serveur de sauvegarder sa structure et, en Premium Serveur, les derniers messages de ses salons (80 maximum par salon, 40 salons maximum, conservés 90 jours maximum), puis de les restaurer. La restauration d'une sauvegarde créée sur un autre serveur est possible uniquement par un administrateur du serveur cible connaissant son identifiant, après confirmation explicite qui signale l'origine ; elle ne doit être utilisée que par une personne légitimement habilitée sur la sauvegarde source (migration de son propre serveur, fusion acceptée par les deux équipes…). Les messages restaurés sont repostés par un webhook temporaire, précédés d'un avertissement visible indiquant qu'il s'agit d'une reprise de sauvegarde, avec les mentions neutralisées. Les options destructives (supprimer des salons ou des rôles absents de la sauvegarde) sont désactivées par défaut et signalées avant confirmation.

7. Premium

- Premium Serveur : jusqu'à 3 systèmes de règlement, 3 commandes personnalisées et 3 systèmes de tickets (1 hors Premium), accès au système /securite, statistiques avancées, et l'option « Messages des salons » des sauvegardes.
- Premium Personne : rôle de soutien sur le serveur d'assistance du bot et badge dans les tickets de support MyBot.
- Le bot ne traite aucun paiement : aucun prix n'est encaissé dans MyBot, aucune monnaie virtuelle n'est vendue, et rien n'est vendu qui soit un bien Discord (Nitro, boosts, rôles de plateforme…). L'activation et le retrait sont des décisions manuelles de l'Équipe, tracées ; un désaccord ou un impayé peut entraîner un retrait du Premium sans suppression des données du serveur. Si un avantage devient payant, l'Équipe s'engage à le proposer via les produits Premium Apps de Discord dans les régions où ils sont pris en charge, à un prix au plus égal au prix proposé hors Discord, conformément à la Politique développeur de Discord.
- La désactivation d'un système conserve sa configuration ; la suppression des données suit la Politique de confidentialité.

8. Giveaways, événements et lots

La participation aux giveaways est gratuite — aucun achat n'est nécessaire. Le bot ne manipule ni argent ni billets payants : le lot, ses conditions et sa remise relèvent uniquement de l'organisateur du serveur, qui doit respecter les lois applicables (notamment sur les jeux et loteries), les règles Discord et l'âge des participants. MyBot peut afficher des avertissements à ce sujet, sans se substituer à la responsabilité de l'organisateur.

9. Signalement, contestation et contact

- Serveur d'assistance MyBot : https://discord.gg/Ne64dNK48j — questions, demandes relatives aux données, contestations de sanction, de surveillance ou de blacklist, et signalements de violations ou de problèmes liés au bot. Les signalements sont examinés et une action appropriée est prise (correction, retrait de sanction, réponse motivée).
- Dans un serveur utilisateur : /sos (urgence), les tickets du serveur, et /confidentialite pour tes données. Les conditions et la politique complètes sont accessibles depuis /help (boutons documents) et depuis /confidentialite → « Documents ».
- Aucun contenu illicite, harcelant ou contraire aux règles Discord ne doit être publié via les systèmes du bot ; les administrateurs de serveur configurant des liens ou contenus personnalisés en sont responsables. MyBot est destiné aux utilisateurs âgés d'au moins 13 ans (ou l'âge minimal légal local).

10. Données personnelles

Le traitement des données est décrit en détail dans la Politique de confidentialité : données collectées système par système, durées de conservation, salons de logs du serveur, partages limités au salon d'assistance de l'Équipe et à l'hébergeur, export et suppression via /confidentialite (dans le serveur ou en message privé du bot, y compris après un départ du serveur), et suppression automatique complète des données d'un serveur quand le bot le quitte — à l'exception étroite de l'entrée de blacklist utilisateur active décrite dans la politique.

La politique expliquée, les administrateurs d'un serveur acceptent, en activant un système de journalisation ou de surveillance, que les contenus correspondants soient affichés dans les salons qu'ils ont choisis, avec la visibilité qu'ils leur donnent.

11. Interruption, résiliation et modifications

L'Équipe peut retirer le bot d'un serveur, suspendre l'accès d'une personne (blacklist) ou d'un serveur (Premium) en cas de violation de ces conditions ou de celles de Discord, avec journalisation de la décision. Un serveur peut retirer le bot à tout moment : ses données sont alors supprimées automatiquement selon la Politique de confidentialité.

Ces conditions peuvent évoluer ; la version en vigueur est celle accessible depuis le bot (/help → boutons documents, et /confidentialite → « Documents »), datée en tête de document. L'utilisation continue du bot après une modification vaut acceptation de la nouvelle version.
