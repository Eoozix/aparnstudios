# Politique de confidentialité — bots Discord Car League

**Dernière mise à jour : 4 novembre 2026**

Ce document décrit les données que les bots Discord **Car League ModMail**,
**Car League Support**, **Car League Utility**, **Car League LFG**,
**Car League Tracker** et **CARLEAGUEGUARD** (« les Bots ») collectent, pourquoi
ils les collectent, combien de temps elles sont conservées, et comment en
demander la suppression.

Les Bots sont développés par Aparn Studios. Ils ne sont **ni édités ni approuvés**
par Discord ou Roblox.

---

## 1. Responsable du traitement

Les Bots sont développés et hébergés par **Aparn Studios**.

- **Contact :** contact.aparnstudios@gmail.com

L'équipe de chaque serveur Discord qui installe un Bot accède aux données de
**son propre serveur** (tickets, journaux) et décide de l'usage qu'elle en fait.

---

## 2. Données collectées, bot par bot

### 2.1 Car League ModMail et Car League Support — tickets et demandes

**Fournies volontairement.** À l'ouverture d'un ticket, un formulaire demande la
raison de la demande, et les questions que l'équipe du serveur a choisies pour
ce guichet (cinq au plus). Les réponses servent uniquement à traiter le ticket.

À la clôture, l'utilisateur peut **facultativement** laisser une note de 1 à 5 et
un commentaire.

**Collectées automatiquement.**

- **Identifiant Discord** de l'utilisateur, des joueurs ajoutés au ticket et des
  membres de l'équipe qui interviennent.
- **Contenu des messages** échangés dans un ticket (messages privés envoyés au
  Bot et réponses de l'équipe) et **pièces jointes**.
- **Métadonnées du ticket** : support concerné, numéro, horodatages, historique
  des transferts, prise en charge.
- **Préférences** : langue choisie, notifications en attente de lecture.

### 2.2 CARLEAGUEGUARD — protection, liaison Roblox

CARLEAGUEGUARD conserve la configuration du serveur sur lequel il est installé, et,
selon les modules que ce serveur active :

| Donnée | Usage |
|---|---|
| **Liaison Roblox** (facultative) : identifiant Discord, identifiant et pseudo Roblox, date de liaison | Prouver quel compte Roblox est le vôtre (connexion officielle Roblox), vous donner le rôle et le pseudo prévus par le serveur ; commune à tous les Bots |
| **Historique des sanctions** : serveur, membre visé, type (bannissement, débannissement, exclusion, exclusion temporaire), raison, modérateur, date | Montrer à l'équipe de ce serveur le passé d'un membre, par exemple dans un ticket |

Lors de la liaison Roblox, CARLEAGUEGUARD ne reçoit ni votre mot de passe Roblox ni
d'autre donnée que votre identifiant et votre pseudo publics.

### 2.3 Car League Utility — outils et niveaux Discord

Car League Utility conserve la configuration du serveur sur lequel il est installé. Si le
serveur active le module **Discord Levels**, il enregistre aussi, pour chaque
membre de cette communauté :

| Donnée | Usage |
|---|---|
| Identifiant Discord du membre | Rattacher l'activité au bon membre |
| XP, nombre de messages, temps passé en vocal | Calculer le niveau Discord, le profil /xp profile et le classement |
| Succès débloqués, et leur date | Les afficher (/xp profile) et ne les annoncer qu'une fois |
| Rôles Discord, et statistiques Car League du compte Roblox lié | Vérifier les conditions des succès définis par le serveur ; lues au moment du contrôle, **non enregistrées** |

Le **contenu** des messages n'est ni lu ni enregistré : seul leur nombre compte.
Ce niveau Discord est distinct de tout niveau en jeu (Car League).

Si un Bot venait à collecter d'autres données, cette politique sera mise à jour
**avant** la mise en service de la fonctionnalité concernée.

### 2.4 Car League LFG — recherche de coéquipiers (Looking For Group)

Car League LFG aide les joueurs de Car League à former une équipe, sur le serveur LFG ou
depuis leurs messages privés (application installée sur leur compte).

| Donnée | Usage |
|---|---|
| Réponses au formulaire : appareil, style de jeu, langue, précisions | Affichées sur la demande du joueur ; gardées pour préremplir le formulaire suivant (et pour `/lfg auto`) |
| Demande de groupe : auteur, mode de jeu, équipe, candidatures | Former le groupe ; prévenir l'auteur et les candidats par message privé |
| Statistiques Car League du joueur (rang, niveau, club) | Lues en direct dans le jeu via le compte Roblox lié, affichées sur la demande ; **non enregistrées** |
| Exclusion du LFG (identifiant du membre, auteur de l'exclusion) | Appliquer la décision de l'équipe du serveur |
| Nombre de demandes par jour, salon et mode | Statistiques **anonymes** pour l'équipe du serveur |

Un joueur accepté dans un groupe sans être membre du serveur LFG reçoit une
invitation à usage unique, valable une heure.

### 2.5 Car League Tracker — profil et match

Car League Tracker affiche le profil Car League d'un joueur (`/profile`) et les
joueurs du match qu'il est en train de jouer (`/tracker game`). Ces
informations (niveau, rang, statistiques, club) sont **lues en direct** dans le
jeu via le compte Roblox lié, ou à partir d'un pseudo Roblox, et **ne sont pas
enregistrées** par le Bot.

### 2.6 Données de jeu

Selon les modules activés sur un Bot, il peut interroger les **API de Roblox** :
état d'un jeu (joueurs connectés, visites), compte public d'un joueur à partir
de son pseudo, et les données de Car League tenues par le jeu lui-même. Les
Bots les lisent sans rien y écrire.

### 2.7 Ce que les Bots ne collectent pas

Car League ModMail et Car League Support ne lisent **aucun** message en dehors
des messages privés qui leur sont directement adressés et des salons de ticket
qu'ils ont eux-mêmes créés. Les Bots ne
collectent ni adresse e-mail, ni adresse IP, ni donnée de paiement, ni mot de
passe, ni historique de navigation.

---

## 3. Base légale

Le traitement repose sur :

- le **consentement** de l'utilisateur, qui choisit librement de contacter un Bot,
  de remplir un formulaire ou de lier un compte. Un joueur invité à rejoindre le
  ticket d'un autre doit explicitement accepter avant que ses messages y soient
  reliés ;
- l'**intérêt légitime** de l'équipe d'un serveur à assurer le support et la
  protection de sa communauté.

---

## 4. Conservation

| Donnée | Durée |
|---|---|
| État d'un ticket en cours | Supprimé à la clôture |
| Salon Discord du ticket | Supprimé à la clôture |
| **Transcription** du ticket (texte de la conversation) | **Conservée** après la clôture, rattachée à l'entrée de journal, tant que l'équipe ou Aparn Studios ne la supprime pas |
| Entrée dans le salon de journal (ouverture, clôture, transferts) | **Conservée** tant que l'équipe du serveur ne la supprime pas |
| Note et commentaire d'évaluation | **Conservés** dans le salon de journal |
| Notifications en attente | Supprimées une fois lues |
| Liaison Roblox | Conservée jusqu'à la déliaison (/roblox, puis « Unlink ») ou une demande de suppression |
| Historique des sanctions (CARLEAGUEGUARD) | Conservé tant que le module est utilisé sur le serveur, ou jusqu'à une demande de suppression |
| Demande LFG, candidatures et messages privés associés | Supprimés à la fermeture du groupe : 10 minutes sans activité, 10 minutes après qu'il est complet, ou à la demande de son auteur ; 2 jours au plus |
| Réponses au formulaire LFG | Conservées pour le formulaire suivant, jusqu'à une demande de suppression |
| Exclusion du LFG | Conservée jusqu'à sa levée par l'équipe du serveur |
| Statistiques LFG (anonymes) | 90 jours |
| XP, messages, temps en vocal et succès (Discord Levels) | Tant que le module est utilisé sur le serveur, ou jusqu'à une demande de suppression |

---

## 5. Partage des données

Aucune donnée n'est vendue, louée, ni cédée à un tiers.

Les données transitent ou résident chez :

- **Discord** (salons, messages, journaux), dont l'usage est soumis à la
  [politique de confidentialité de Discord](https://discord.com/privacy) ;
- le **serveur qui exécute les Bots** (fichiers d'état, transcriptions, base des
  liaisons), qui n'est pas exposé publiquement ;
- **Roblox**, auquel les Bots envoient uniquement le pseudo ou l'identifiant à
  consulter, pour lire des informations publiques ou celles du jeu Car League.

Le contenu d'un ticket et sa transcription sont visibles par les membres de
l'équipe du serveur concerné, et par les joueurs ayant accepté d'être ajoutés au
ticket.

---

## 6. Vos droits

Vous pouvez à tout moment demander :

- l'**accès** aux données vous concernant ;
- leur **rectification** ;
- leur **suppression** ;
- la **limitation** ou l'**opposition** au traitement.

La liaison Roblox se supprime directement depuis Discord, avec /roblox puis
« Unlink ». Pour le reste, écrivez à l'adresse indiquée en
section 1 ; la demande est traitée dans un délai raisonnable. Les entrées de
journal et les transcriptions d'un serveur peuvent aussi être supprimées par
l'équipe de ce serveur.

Vous pouvez enfin saisir l'autorité de protection des données de votre pays (en
France, la CNIL).

---

## 7. Sécurité

L'accès aux salons de ticket est restreint par les permissions Discord aux seuls
rôles de l'équipe concernée. Les fichiers d'état et la base des liaisons résident
sur le serveur hébergeant les Bots, accessible uniquement par clé, et ne sont pas
exposés publiquement.

---

## 8. Mineurs

Les Bots suivent les
[conditions d'utilisation de Discord](https://discord.com/terms), qui imposent un
âge minimum. Ils ne sont pas destinés aux personnes n'ayant pas l'âge requis pour
utiliser Discord dans leur pays de résidence.

---

## 9. Modifications

Cette politique peut évoluer. La date de dernière mise à jour figure en tête de
document. Toute modification substantielle sera annoncée avant son entrée en
vigueur.
