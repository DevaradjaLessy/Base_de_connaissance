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

**Réponse :** en attente
