# Séance 1 : test de positionnement (2026-12-29)

## Question 1/10 : réseau
Un poste est configuré ainsi : IP `192.168.10.70`, masque `255.255.255.192` (/26), passerelle `192.168.10.1`.
Il communique avec son voisin `192.168.10.80`, mais n'a pas accès à Internet.
Quelle est la cause ? Justifier par le calcul et proposer une correction.

**Réponse :** diagnostic mené en jeu de rôle (ping du voisin, ping 8.8.8.8, paramètres IPv4). Conclusion : problème de passerelle et non de DNS ; repasser le poste en DHCP.

**Note : 6/10**
- Juste : démarche progressive, panne située sur la passerelle, DHCP adapté à un poste utilisateur.
- Manque : la justification. `.70/26` est dans le bloc `.64` à `.127`, la passerelle `.1` dans le bloc `.0` à `.63` : elle est hors du réseau du poste.
- Faux : le raisonnement DNS était inversé. Panne DNS seule = `ping 8.8.8.8` répond, `ping google.com` échoue.

## Question 2/10 : réseau et pare-feu
Règles lues de haut en bas, la première qui correspond s'applique :

| N° | Source | Destination | Service | Action |
|---|---|---|---|---|
| 1 | `10.0.10.0/24` (postes) | `10.0.20.0/24` (serveurs) | Tous | Autoriser |
| 2 | `10.0.10.0/24` (postes) | `10.0.20.15` (serveur RH) | TCP 3389 (RDP) | Bloquer |
| 3 | Toutes | Toutes | Tous | Bloquer |

Le poste `10.0.10.25` peut-il ouvrir une session RDP sur le serveur RH ? Pourquoi ? Que corriger ?

**Réponse :** reportée, à reprendre (fatigue). Pas encore notée.
- Première réponse fausse : règle la plus précise choisie au lieu de la première qui correspond.
- Compris avec indices : la règle 1 s'applique, donc le RDP passe.
- Reste à trouver : la correction des règles.

**Point fort relevé (hors barème) :** a remarqué seul qu'un utilisateur ne devrait pas pouvoir modifier la configuration IP (moindre privilège).

## Question 3/10 : Windows / AD
Une personne quitte l'entreprise ce soir. Que faire de son compte Active Directory : le supprimer ou le désactiver ? Pourquoi ?

**Réponse :** désactiver, puis supprimer après un délai (6 mois ou 1 an) fixé avec les RH et la DSI ; permet de réactiver si la personne revient.

**Note : 8/10**
- Juste : désactivation, suppression différée, règle décidée avec les RH et la DSI.
- Manque : la raison sécurité (SID, traces, accès aux données) et les actions immédiates (sessions ouvertes, VPN, messagerie, groupes, comptes partagés).

## Question 4/10 : Windows / AD
Dossier partagé `Compta`. Partage : « Tout le monde » en Contrôle total. NTFS : groupe `GG_Compta` en Lecture.
Marie, membre de `GG_Compta` uniquement, ouvre un fichier par le réseau. Peut-elle le modifier ? Pourquoi ?

**Réponse :** lecture seule, ni modification ni renommage, car seuls les droits de `GG_Compta` s'appliquent à Marie.

**Note : 7/10**
- Juste : le résultat, et le lien entre groupe et droits.
- Manque : la règle. Par le réseau, partage et NTFS se cumulent et le plus restrictif l'emporte. Marie a aussi le Contrôle total du partage via « Tout le monde ».

## Question 5/10 : Linux
Script lancé chaque nuit par `root` :
`-rwxrwxrwx 1 root root 512 /opt/scripts/backup.sh`
Que signifient ces droits, quel est le risque, et que corriger ?

**Réponse (avec indice) :** droits complets ; un simple utilisateur peut lire, exécuter et modifier le script.

**Note : 4/10**
- Juste : sens de `rwx`, tout le monde peut modifier le script.
- Manque : la conséquence (le code ajouté est exécuté par `root` la nuit suivante : élévation de privilèges) et la correction (`chmod 700`, dossier parent protégé, contrôle du contenu).

## Question 6/10 : Linux et logs
Extrait de `/var/log/auth.log` :
```
Dec 29 02:14:01 srv-web sshd[2101]: Failed password for admin from 203.0.113.45 port 51122 ssh2
Dec 29 02:14:03 srv-web sshd[2101]: Failed password for admin from 203.0.113.45 port 51122 ssh2
Dec 29 02:14:05 srv-web sshd[2104]: Failed password for admin from 203.0.113.45 port 51130 ssh2
[... 240 lignes identiques ...]
Dec 29 02:22:47 srv-web sshd[2391]: Accepted password for admin from 203.0.113.45 port 52418 ssh2
```
Que s'est-il passé, et quelle est la première action ?

**Réponse :** en attente
