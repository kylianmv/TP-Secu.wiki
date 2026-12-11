# Examen Pratique — Sécurité des Réseaux et des Systèmes (OWASP crAPI)

* **Auteurs:** Kylian Mostin-Vanderplanck
* **Durée :** 2 heures (sans accès Internet)
* **Support :** VM Kali Linux isolée avec stack locale OWASP crAPI
* **Objectif :** Analyser l'architecture microservices d'une API REST moderne, identifier les failles d'autorisation, d'authentification et de validation des entrées, et rédiger un plan de remédiation défensif complet.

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
2. Accède au portail principal (`http://localhost:8888`), crée un compte utilisateur et valide les e-mails de confirmation ou de réinitialisation via l'interface MailHog (`http://localhost:8025`).
3. Parcours les fonctionnalités nominales de l'application (enregistrement d'un véhicule, consultation du tableau de bord, publication sur le forum communautaire, consultation de la boutique/atelier).
4. **Livrable attendu :** Schéma ou synthèse des services actifs et des principaux endpoints API interceptés lors du parcours nominal.

---

## 3. Partie 1 — Reconnaissance, interception et contrôle d'accès objet (BOLA / IDOR)

Les API REST/microservices exposent des identifiants et ressources métier qui doivent être vérifiés côté serveur à chaque requête. Le mécanisme repose sur l'absence de contrôle d'autorisation cohérent entre l'identité authentifiée et la ressource ciblée, permettant d'accéder ou de modifier des objets appartenant à d'autres utilisateurs.

* **Travail demandé :**
  1. Intercepte les requêtes API liées à la consultation des véhicules, des commandes ou des profils utilisateurs dans Burp Suite.
  2. Identifie les points de contrôle manquants permettant à un utilisateur authentifié de consulter ou manipuler la ressource d'un autre compte.
  3. Fournis les preuves techniques (requête et réponse HTTP anonymisées/ciblées) et explique précisément pourquoi le contrôle d'accès échoue côté serveur.
  4. **Remédiation :** Propose l'implémentation d'une vérification systématique de propriété (*Object-Level Authorization*) au niveau des microservices et justifie l'utilisation d'identifiants non prévisibles (UUID).

---

## 4. Partie 2 — Authentification, gestion des jetons et exposition excessive de données

Les mécanismes d'authentification et de gestion de session d'une API doivent garantir l'intégrité des identités et limiter l'exposition des attributs sensibles dans les réponses. Le défaut provient d'une validation insuffisante des jetons/flux d'authentification ou d'un filtrage incomplet des champs retournés par les services.

* **Travail demandé :**
  1. Analyse les échanges d'authentification (en-têtes `Authorization: Bearer ...`, structure des jetons JWT, mécanismes de réinitialisation de mot de passe via MailHog) et inspecte la structure complète des réponses JSON renvoyées par l'API (notamment sur les endpoints communautaires ou de profil).
  2. Mets en évidence les informations sensibles exposées inutilement par le back-end (attributs internes, identifiants, métadonnées utilisateurs) ou les faiblesses liées à la gestion des jetons/mots de passe.
  3. **Remédiation :** Rédige les mesures de durcissement complètes (validation stricte de la signature et des revendications JWT, utilisation de DTO / filtrage des champs sérialisés en sortie, limitation de débit sur l'authentification et hachage robuste des secrets).

---

## 5. Partie 3 — Validation des entrées, requêtes inter-services (SSRF) et défense en profondeur

Les paramètres fournis aux endpoints applicatifs ou aux connecteurs externes peuvent altérer la logique d'exécution ou déclencher des requêtes côté serveur vers des cibles internes. Ce risque découle d'une confiance excessive accordée aux entrées utilisateur et d'une absence de filtrage/isolation des appels sortants ou requêtes.

* **Travail demandé :**
  1. Repère les fonctionnalités de l'application qui acceptent des URL, des paramètres de recherche ou des appels vers des services tiers/internes (ex. vérification de disponibilité ou intégration externe dans l'atelier).
  2. Diagnostique le comportement du serveur face à des entrées modifiées ou des cibles internes et vérifie les traces applicatives ou courriels générés dans MailHog.
  3. **Remédiation :** Élabore un plan de défense en profondeur couvrant la validation stricte des entrées par liste blanche, l'isolation réseau des microservices Docker, le cloisonnement des requêtes sortantes côté serveur (prévention SSRF) et la journalisation des anomalies.

---

## 6. Section optionnelle — QCM théorique de synthèse

**Question 1 :** Dans une architecture microservices exposant une API REST, quel contrôle est indispensable pour éviter qu'un utilisateur authentifié n'accède à la ressource d'un autre compte ?
* [ ] A) Le masquage de l'identifiant dans l'interface front-end
* [x] B) Un contrôle d'accès au niveau de l'objet (*BOLA / IDOR*) vérifiant la propriété de la ressource côté serveur à chaque requête
* [ ] C) L'activation de la compression HTTP sur le reverse proxy

**Question 2 :** Quel est le rôle principal de MailHog dans l'environnement local crAPI ?
* [ ] A) Filtrer les requêtes SQL malveillantes (WAF)
* [x] B) Intercepter et afficher localement tous les courriels émis par les microservices sans nécessiter d'accès Internet
* [ ] C) Générer et signer les jetons JWT des utilisateurs

**Question 3 :** Pourquoi l'utilisation du protocole HTTPS seul ne suffit-elle pas à sécuriser une API REST ?
* [ ] A) Parce que TLS ne chiffre pas les corps de requêtes au format JSON
* [x] B) Parce que le chiffrement en transit ne corrige ni les défauts d'autorisation (BOLA), ni l'exposition excessive de données, ni les failles d'injection côté serveur
* [ ] C) Parce que HTTPS désactive la vérification des en-têtes `Authorization`

---

## 7. Synthèse des vulnérabilités et mesures de défense attendues

| Domaine / Risque API | Cause racine | Défense principale | Défense en profondeur |
| :--- | :--- | :--- | :--- |
| **Broken Object Level Authorization (BOLA)** | Absence de vérification entre l'utilisateur authentifié et le propriétaire de l'objet | Contrôle d'autorisation systématique côté serveur sur chaque ressource | Utilisation d'UUID v4 non séquentiels + journalisation des accès refusés |
| **Broken Authentication & JWT** | Validation incomplète des jetons ou flux de récupération faible | Vérification stricte de la signature, de l'algorithme et de l'expiration (`exp`) | Rate-limiting, MFA et hachage Argon2id / bcrypt |
| **Excessive Data Exposure** | Sérialisation brute des objets de base de données en JSON | Filtrage explicite des champs retournés via des DTO (*Data Transfer Objects*) | Revue des schémas OpenAPI et minimisation des données |
| **SSRF & Injections** | Confiance accordée aux URL ou paramètres fournis par le client | Validation stricte par liste blanche et requêtes paramétrées | Segmentation réseau des conteneurs Docker et blocage des appels sortants non autorisés |