# Examen Pratique — Sécurité des Réseaux et des Systèmes (OWASP crAPI)

* **Auteurs :** Kylian Mostin-Vanderplanck & Lucas Schenkel
* **Durée :** 2 heures (sans accès Internet)
* **Support :** VM Kali Linux isolée avec stack locale OWASP crAPI
* **Objectif :** Analyser l'architecture microservices d'une API REST moderne, démontrer par l'exploitation contrôlée les failles d'autorisation, d'exposition de données et de requêtes côté serveur, et rédiger un plan de remédiation défensif complet.

---

## 1. Configuration de l'environnement d'examen & Pare-feu

### 1.1 Images Docker préchargées & Outils installés dans la VM

* **Images Docker locales (pré-téléchargées hors ligne) :**
  * `crapi/crapi-web` (Interface front-end exposée sur `http://localhost:8888`)
  * `crapi/crapi-identity` (Microservice d'authentification et gestion des comptes/jetons)
  * `crapi/crapi-community` (Microservice forum/communauté)
  * `crapi/crapi-workshop` (Microservice atelier/mécaniciens et commandes)
  * Bases de données associées (`postgres`, `mongodb`)
  * `mailhog/mailhog` (Serveur SMTP de test et interface web sur `http://localhost:8025`)
* **Programmes et outils installés :**
  * Docker Engine & Docker Compose (`docker compose`)
  * Burp Suite Community Edition
  * `curl`, `jq`, Python 3
  * `sqlmap`, `John the Ripper`
  * Navigateur web (Chromium / Firefox) et éditeur de texte / Markdown

### 1.2 Règles du pare-feu (Liste blanche)

* **Pendant l'épreuve (2 h) :** **Aucun site web externe autorisé.** Tout trafic sortant vers Internet est bloqué par défaut (`DROP`). Seules les communications locales (`127.0.0.1` / `localhost`) et le réseau interne Docker sont autorisés.
* **En phase de préparation (hors examen) :** `github.com` (dépôt `OWASP/crAPI`) et registres Docker (`hub.docker.com` / `ghcr.io`) pour l'exécution préalable de `docker compose pull`.

---

## 2. Mise en route & Parcours nominal (*Happy Path*) (00:00 – 00:20)

1. Démarre la stack Docker crAPI depuis le répertoire de déploiement local et vérifie que tous les conteneurs sont actifs (`docker compose ps`).
2. Accède au portail principal (`http://localhost:8888`), crée un compte utilisateur et valide les e-mails de confirmation via l'interface MailHog (`http://localhost:8025`).
3. Parcours les fonctionnalités nominales de l'application (enregistrement d'un véhicule, consultation du tableau de bord, publication sur le forum communautaire, consultation de l'atelier).
4. **Livrable attendu :** Schéma ou tableau synthétisant les microservices actifs et les principaux endpoints API observés lors du parcours nominal.

---

## 3. Partie 1 — Fuite d'informations par défaut de contrôle d'accès objet (BOLA / IDOR)

Dans une architecture REST, l'absence de vérification côté serveur entre l'identité portée par le jeton d'authentification et le propriétaire légitime d'une ressource permet à un utilisateur standard d'accéder aux données privées d'autres comptes en manipulant les identifiants transmis dans les requêtes.

* **Objectif opérationnel :** Exploiter une faille BOLA/IDOR afin de **faire fuiter (*leak*) les informations confidentielles d'un véhicule ou d'une commande appartenant à un autre utilisateur** (ex. numéro de châssis/VIN, identifiant propriétaire ou détails techniques).
* **Travail demandé :**
  1. À l'aide du proxy **Burp Suite** (*HTTP History* puis *Repeater*), capture les requêtes API émises lors de la consultation des détails d'un véhicule ou d'un rapport de diagnostic sur le tableau de bord.
  2. Repère la manière dont les identifiants de ressources sont exposés (notamment via d'autres endpoints de l'application) et modifie le paramètre ciblé dans *Repeater* pour extraire les données d'un autre compte.
  3. **Preuves attendues :** Capture d'écran de la requête modifiée et de la réponse JSON contenant les données extraites, accompagnée d'une explication précise de la faille côté serveur.
  4. **Remédiation :** Propose l'implémentation d'une vérification systématique de propriété (*Object-Level Authorization*) au niveau du microservice concerné et justifie le remplacement des identifiants prévisibles par des UUID non séquentiels.

---

## 4. Partie 2 — Fuite de métadonnées sensibles & Gestion de l'authentification

Les endpoints d'API renvoient fréquemment des objets sérialisés directement depuis la base de données sans filtrage des attributs internes, exposant ainsi des informations sensibles exploitables pour compromettre d'autres comptes ou contourner les mécanismes d'authentification.

* **Objectif opérationnel :** Extraire des **données utilisateurs sensibles exposées par l'API communautaire** (e-mails privés, identifiants internes ou métadonnées) et auditer la robustesse des jetons JWT et du flux de réinitialisation de mot de passe.
* **Travail demandé :**
  1. Intercepte les réponses JSON des endpoints liés au forum communautaire (`community`) et inspecte l'intégralité des champs retournés dans Burp Suite : identifie les données personnelles qui ne sont pas affichées dans l'interface web mais bien présentes dans la réponse HTTP (*Excessive Data Exposure*).
  2. Analyse un jeton `Authorization: Bearer` (en-tête, charge utile, algorithme de signature) ainsi que le mécanisme de récupération de mot de passe observé dans MailHog.
  3. **Preuves attendues :** Extrait de la réponse JSON mettant en évidence la fuite de données et analyse critique du jeton/flux d'authentification.
  4. **Remédiation :** Rédige les mesures de durcissement complètes (filtrage explicite des champs en sortie via des DTO, validation stricte de la signature/expiration JWT, limitation de débit sur la récupération de compte et hachage Argon2id/bcrypt).

---

## 5. Partie 3 — Validation des entrées, requêtes côté serveur (SSRF) et défense en profondeur

Lorsque le back-end accepte une URL ou un paramètre externe fourni par le client pour interroger un service tiers, l'absence de filtrage strict permet de détourner le serveur applicatif afin qu'il émette des requêtes vers des ressources internes normalement inaccessibles depuis l'extérieur.

* **Objectif opérationnel :** Identifier un vecteur de **Server-Side Request Forgery (SSRF)** dans les fonctionnalités de l'atelier et démontrer comment le serveur peut être contraint d'interroger une cible interne ou un service local.
* **Travail demandé :**
  1. Identifie dans l'interface de l'atelier (*Workshop* / prise de contact ou vérification externe) la requête HTTP transmettant une URL ou un paramètre de destination au back-end.
  2. Modifie la cible dans *Burp Repeater* vers une adresse interne du réseau local/Docker (ou vers le service MailHog local) et analyse la différence de comportement ou le message d'erreur renvoyé par l'API.
  3. **Preuves attendues :** Requête/réponse HTTP illustrant le comportement du serveur face à l'adresse interne et diagnostic du risque sur l'infrastructure microservices.
  4. **Remédiation :** Élabore un plan de défense en profondeur incluant la validation par liste blanche stricte des domaines/protocoles autorisés, la segmentation réseau des conteneurs Docker et la journalisation des tentatives bloquées.

---

## 6. Partie 4 — Questions théoriques de synthèse (QCM)

*Cette section évalue les concepts transversaux vus lors des séances de TP (sécurité réseau, API, authentification et cryptographie).*

**Question 1 :** Dans une architecture microservices exposant une API REST, quel contrôle est indispensable pour empêcher qu'un utilisateur authentifié ne fasse fuiter les ressources d'un autre compte ?
* [ ] A) Le masquage de l'identifiant dans le code front-end Angular/React
* [ ] B) Un contrôle d'accès au niveau de l'objet (*BOLA / IDOR*) vérifiant la propriété de la ressource côté serveur à chaque requête
* [ ] C) L'activation de la compression Gzip sur le reverse proxy

**Question 2 :** Quel est le rôle principal de MailHog dans l'environnement local crAPI ?
* [ ] A) Filtrer les requêtes HTTP malveillantes (WAF)
* [ ] B) Intercepter et afficher localement tous les courriels émis par les microservices sans nécessiter d'accès Internet
* [ ] C) Signer cryptographiquement les jetons JWT des utilisateurs

**Question 3 :** Pourquoi l'utilisation du protocole HTTPS seul ne suffit-elle pas à prévenir les fuites de données sur une API REST ?
* [ ] A) Parce que TLS ne chiffre pas les charges utiles au format JSON
* [ ] B) Parce que le chiffrement en transit protège uniquement le canal réseau et ne corrige ni les défauts d'autorisation (BOLA), ni l'exposition excessive de données (DTO manquants), ni les failles SSRF
* [ ] C) Parce que HTTPS désactive la vérification des en-têtes `Authorization`

---

## 7. Synthèse des vulnérabilités et mesures de défense attendues

| Risque OWASP API | Cause racine | Défense principale | Défense en profondeur |
| :--- | :--- | :--- | :--- |
| **Broken Object Level Authorization (BOLA)** | Absence de vérification entre l'utilisateur authentifié et le propriétaire de l'objet | Contrôle d'autorisation systématique côté serveur sur chaque ressource | Utilisation d'UUID v4 non séquentiels + journalisation des accès refusés |
| **Excessive Data Exposure** | Sérialisation brute des objets de base de données en JSON | Filtrage explicite des champs retournés via des DTO (*Data Transfer Objects*) | Revue des schémas OpenAPI et principe de minimisation des données |
| **Broken Authentication & JWT** | Validation incomplète des jetons ou flux de récupération faible | Vérification stricte de la signature, de l'algorithme et de l'expiration (`exp`) | Rate-limiting, MFA et hachage Argon2id / bcrypt |
| **Server-Side Request Forgery (SSRF)** | Confiance accordée aux URL fournies par le client | Validation stricte par liste blanche des hôtes et schémas autorisés | Segmentation réseau des conteneurs Docker et blocage des appels sortants vers les plages privées |