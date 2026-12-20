Autheur : Kylian Mostin-Vanderplanck

### Les 4 parades

| # | Parade D3FEND | Tactique | Étape de l'attaque cassée |
|---|---------------|----------|---------------------------|
| 1 | Multi-factor Authentication (MFA) | Harden | **Accès initial** : le mot de passe volé du compte VPN ne suffit plus sans second facteur. |
| 2 | Gestion des comptes : suppression des comptes inutilisés (User Account Management) | Harden | **Accès initial** : le compte VPN orphelin n'existerait plus, donc rien à exploiter. |
| 3 | Network Isolation / segmentation réseau (IT / OT) | Isolate | **Propagation et impact** : l'attaquant connecté ne peut pas atteindre ni paralyser les systèmes critiques. |
| 4 | Détection d'anomalies de connexion (Logon Pattern Analysis) | Detect | **Accès et exécution** : connexion inhabituelle sur un ancien compte repérée avant le déploiement du ransomware. |

### La parade qui, à elle seule, aurait bloqué l'entrée

**Durcissement de la MFA (Multi-factor Authentication).** Les attaquants sont entrés avec un simple mot de passe compromis sur un compte VPN sans MFA : en exigeant un second facteur qu'ils ne possédaient pas, leur identifiant volé devenait inutilisable et l'accès initial était bloqué dès la première tentative.