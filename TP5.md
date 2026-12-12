<html>
<body>
<!--StartFragment--><html><head></head><body><h1>TP5 · Sécurité Web — Contrôle d'accès et authentification (OWASP Juice Shop)</h1>
Auteur : Kylian Mostin-Vanderplanck

<h2>Contexte et cadre</h2>
<p>Toutes les actions décrites ci-dessous ont été menées <strong>uniquement</strong> sur l'instance OWASP Juice Shop fournie pour le TP, dans une VM Kali isolée, sur des comptes créés pour l'exercice. Reproduire ces techniques sur un site réel ou un compte qui n'est pas le sien constitue une infraction pénale (art. 550bis, 314bis du Code pénal belge).</p>
<p>Objectif pédagogique : distinguer <strong>authentification</strong> (prouver qui on est) et <strong>autorisation</strong> (ce qu'on a le droit de faire), et comprendre pourquoi le serveur — jamais le client — doit être la seule source de vérité pour ces décisions.</p>
<hr>
<h2>Mission 1 — IDOR : voir le panier d'un autre client</h2>
<p><strong>Catégorie :</strong> A01 Broken Access Control — <em>Insecure Direct Object Reference (IDOR)</em></p>
<h3>Principe</h3>
<p>Chaque panier est identifié par un numéro (<code>bid</code>). L'application affiche le panier correspondant à ce numéro sans revérifier, côté serveur, qu'il appartient bien à l'utilisateur connecté.</p>
<h3>Étapes réalisées</h3>
<ol>
<li>Connexion au compte client, ajout d'un produit au panier.</li>
<li>Ouverture des DevTools du navigateur → onglet <strong>Storage / Session Storage</strong> → repérage de la clé <code>bid</code> (identifiant du panier courant), ici <code>bid: "7"</code>.
<p>
<img width="806" height="463" alt="Capture d&#39;écran 2026-12-12 181810" src="https://github.com/user-attachments/assets/5367733b-b9a3-4167-bdd0-2cb02d5cc5a1" /> 
     
Session Storage avant modification</p></li>      
<li>Modification de cette valeur (décrémentation/incrémentation de <code>bid</code>), puis rafraîchissement de la page <code>/#/basket</code>.</li>
<li>Le panier affiché change : il ne s'agit plus du panier du compte connecté, mais de celui d'un <strong>autre utilisateur</strong> (ici le panier associé à l'adresse <code>kylian.mv@gmail.com</code>). Le challenge <strong>« View Basket »</strong> est validé et le flag s'affiche.
<p>
<img width="809" height="449" alt="Capture d&#39;écran 2026-12-12 181831" src="https://github.com/user-attachments/assets/f444950a-6332-43bd-8ff2-33be92d11656" />        

Challenge résolu – panier d'un autre utilisateur affiché</a></p></li>
</ol>
<h3>Résultat</h3>
<p>Accès en lecture au panier d'un compte tiers, simplement en modifiant un identifiant côté client (<code>bid</code>), sans aucune authentification supplémentaire ni vérification de propriété.</p>
<h3>Ce qui a manqué côté serveur</h3>
<p>Le serveur a traité <code>bid</code> comme une preuve suffisante d'autorisation, alors que ce n'est qu'une donnée fournie par le navigateur — donc manipulable. Il aurait dû, à <strong>chaque requête</strong> sur <code>/api/Baskets/:id</code>, vérifier que le panier demandé appartient bien à l'utilisateur authentifié par le jeton de session (et non se fier à l'identifiant transmis).</p>
<h3>Défense</h3>
<p>Vérifier côté serveur, à chaque accès à une ressource, que l'objet demandé appartient à l'utilisateur courant (contrôle d'accès au niveau de l'objet). Un identifiant venu du client ne prouve rien : c'est une IDOR classique, cas d'école de A01.</p>
<hr>
<h2>Mission 2 — Connexion admin par brute force</h2>
<p><strong>Catégorie :</strong> A07 Authentication Failures</p>
<h3>Principe</h3>
<p>Le compte administrateur existe, son adresse e-mail est publique (visible dans les avis produits) et son mot de passe est faible. Aucune limitation du nombre de tentatives de connexion (<em>rate limiting</em>) n'est en place.</p>
<h3>Étapes réalisées</h3>
<ol>
<li>Récupération de l'adresse e-mail admin via les avis clients sur les produits.</li>
<li>Constat qu'aucune limite de tentatives n'est appliquée sur <code>/rest/user/login</code>.</li>
<li>Attaque par dictionnaire avec <code>ffuf</code> contre le endpoint de login, en utilisant <code>rockyou.txt</code> :
<pre><code class="language-bash"># rockyou est dans /usr/share/wordlists/ (au besoin : gunzip -k rockyou.txt.gz)
ffuf -w /usr/share/wordlists/rockyou.txt -X POST \
  -u http://127.0.0.1:3001/rest/user/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"admin@juice-sh.op","password":"FUZZ"}' \
  -mc 200 -fr 'Invalid email or password'
</code></pre></li>
<li>La requête renvoyant un code <code>200</code> (au lieu du message <code>Invalid email or password</code>) révèle le mot de passe correct.</li>
</ol>
<h3>Résultat</h3>
<p>Connexion réussie sur le compte administrateur, sans aucune injection : uniquement grâce à un mot de passe faible et à l'absence de limitation des tentatives.</p>
<h3>Défense</h3>
<p>Deux fautes se cumulent ici : un mot de passe faible et l'absence de rate limiting. Il faut imposer une politique de mot de passe robuste, limiter et ralentir les tentatives (rate limiting / verrouillage progressif), ajouter une MFA, et ne jamais laisser de compte par défaut. Le mot de passe doit être stocké haché, lent et salé (bcrypt, argon2).</p>
<hr>
<h2>Mission 2b — Élévation de privilège par mass assignment</h2>
<p><strong>Catégorie :</strong> A01 Broken Access Control — élévation de privilège horizontale/verticale</p>
<h3>Étapes réalisées</h3>
<ol>
<li>Déconnexion, puis démarrage de la création d'un nouveau compte, requête interceptée dans Burp Suite (<code>POST /api/Users</code>).</li>
<li>Ajout manuel, dans le corps JSON de la requête, du champ <code>"role": "admin"</code>, avant de la transmettre.</li>
<li>Connexion avec ce nouveau compte : il dispose des droits d'administrateur.</li>
</ol>
<h3>Résultat</h3>
<p>Création d'un compte administrateur persistant, entièrement maîtrisé, sans dépendre du mot de passe de l'admin d'origine.</p>
<h3>Défense</h3>
<p>Le serveur ne doit jamais recopier en bloc (<em>mass assignment</em>) les champs envoyés par le client. Un champ sensible comme <code>role</code> doit être fixé côté serveur, jamais lu depuis la requête : on utilise une liste blanche des champs acceptés à l'inscription.</p>
<p>Dans le référentiel MITRE ATT&amp;CK, cette action correspond à <strong>T1136 – Create Account</strong> (tactique <em>Persistence</em>).</p>
<hr>
<h2>Rappel — Zone d'administration non protégée</h2>
<p>La page <code>/#/administration</code> n'est pas protégée par un contrôle serveur : elle est seulement retirée du menu, et la seule barrière est un <em>guard</em> Angular côté client qui lit le rôle dans le jeton. Son code est livré au navigateur de tout utilisateur, admin ou non.</p>
<p><strong>Défense :</strong> cacher une page côté client n'est pas un contrôle d'accès (<em>security by obscurity</em>). L'autorisation doit être vérifiée par rôle, côté serveur, sur chaque ressource, avec un principe de refus par défaut (<em>deny by default</em>).</p>
<hr>
<h2>Mission 3 — Commande à total négatif (logique métier)</h2>
<p><strong>Catégorie :</strong> A06 Insecure Design</p>
<h3>Étapes réalisées</h3>
<ol>
<li>Ajout d'un produit au panier.</li>
<li>Interception de la requête <code>POST /api/BasketItems</code> dans Burp Suite, et remplacement de la quantité par une valeur négative (ex. <code>-100</code>). L'interface web l'interdit, mais l'API l'accepte sans validation.</li>
<li>Validation de la commande : le total affiché devient négatif.</li>
</ol>
<h3>Résultat</h3>
<p>Commande passée avec un total négatif — un abus de logique métier qui, dans un contexte réel, enrichirait le compte client au lieu de le débiter.</p>
<h3>Défense</h3>
<p>Un validateur de type ne suffit pas (un nombre négatif reste un nombre valide). Il faut vérifier la règle métier côté serveur : <code>quantité &gt; 0</code> et <code>total &gt;= 0</code>. Ne jamais faire confiance à une quantité ou un montant fournis par le client — c'est un défaut de conception, pas un simple oubli d'échappement.</p>
<hr>
<h2>Bonus compétition — HTTP Parameter Pollution (HPP)</h2>
<p><strong>Objectif :</strong> déposer un produit dans le panier d'un autre utilisateur en dupliquant un paramètre.</p>
<ol>
<li>Observation de la requête <code>POST /api/BasketItems</code>, relevé du <code>BasketId</code> et du jeton d'autorisation propres au compte.</li>
<li>Tentative avec le <code>BasketId</code> d'un autre panier : refusée (contrôle d'appartenance effectif... en apparence).</li>
<li>Envoi de <strong>deux fois</strong> le paramètre <code>BasketId</code> dans le corps de la requête (le sien en premier, celui de la cible ensuite) : la validation lit le premier paramètre, mais l'enregistrement utilise le second.</li>
</ol>
<p><strong>Résultat :</strong> un produit apparaît dans le panier d'un utilisateur tiers.</p>
<p><strong>Défense :</strong> rejeter les requêtes contenant des paramètres dupliqués de même nom, et contrôler l'accès au niveau de l'objet métier (ce panier appartient-il réellement à cet utilisateur ?) plutôt que sur un identifiant simplement recopié depuis la requête.</p>
<hr>
<h2>Bonus compétition — CSRF sur le profil</h2>
<p><strong>Objectif :</strong> modifier le nom d'un utilisateur via une requête déclenchée depuis un site tiers, à son insu.</p>
<ol>
<li>Repérage de la page de profil rendue côté serveur (<code>http://127.0.0.1:3001/profile</code>), qui accepte un <code>POST</code> avec un champ <code>username</code>, sans jeton anti-CSRF.</li>
<li>Rédaction, sur une page externe autorisée pour le défi (<code>htmledit.squarefree.com</code>), d'un formulaire auto-soumis vers cette URL avec un nouveau <code>username</code>.</li>
<li>Ouverture de la page externe tout en restant connecté à la boutique : le navigateur transmet automatiquement le cookie de session, et le nom change sans action volontaire de l'utilisateur sur le site légitime.</li>
</ol>
<p><strong>Remarque :</strong> le cookie de session étant en <code>SameSite=Lax</code>, l'attaque peut échouer si le cookie est ancien ; une reconnexion récente facilite la réussite.</p>
<p><strong>Défense :</strong> un jeton anti-CSRF imprévisible, lié à la session, exigé pour toute action sensible, est la vraie protection — un site tiers ne peut pas le deviner. En complément : cookies <code>SameSite=Strict</code> et <code>Secure</code>, vérification des en-têtes <code>Origin</code>/<code>Referer</code>. Le cookie de session seul ne suffit jamais à prouver l'intention de l'utilisateur.</p>
<hr>
<h2>Option — Forger un JWT (<code>alg: none</code>)</h2>
<p>Le jeton délivré à la connexion n'est que de l'encodage base64 (pas du chiffrement) : il peut être décodé, modifié (ex. changement d'e-mail), puis sa signature neutralisée (<code>alg: none</code>). Une application qui ne vérifie pas correctement la signature acceptera alors un jeton que personne n'a réellement signé.</p>
<p><strong>Outils utilisés :</strong> décodage sur <code>jwt.io</code>, forge via l'extension <strong>JWT Editor</strong> de Burp Suite.</p>
<p><strong>Défense :</strong> un jeton de session doit être signé et sa signature vérifiée côté serveur ; un jeton <code>alg: none</code> doit être rejeté explicitement ; aucun secret ne doit jamais être placé dans un jeton, celui-ci étant lisible par n'importe qui.</p>
<hr>
<h2>Divers — A10 et A02</h2>

Test | Constat | Catégorie
-- | -- | --
Visite d'une route inexistante (/rest/qwertz) | L'application renvoie une erreur avec des détails internes (stack trace, chemins, etc.) | A10 – Mishandling of Exceptional Conditions : une application en production ne doit jamais exposer sa « plomberie » interne au client.
Accès à /metrics | Endpoint de supervision accessible sans aucune authentification | A02 – Security Misconfiguration : un service interne de monitoring laissé exposé publiquement est une erreur de configuration.


<h3>À retenir</h3>
<p>Toutes ces attaques partagent une même racine : <strong>l'application a fait confiance à une valeur fournie par le client</strong> (un identifiant, un champ de formulaire, un jeton) <strong>au lieu de la vérifier côté serveur</strong>. Le contrôle d'accès doit toujours être décidé côté serveur, en refusant par défaut, et revérifié à chaque requête — jamais déduit d'une donnée transmise par le navigateur.</p>
<hr>
<p><em>TP réalisé dans le cadre du cours de Sécurité de l'informatique — environnement OWASP Juice Shop (mode CTF), VM Kali isolée.</em></p></body></html><!--EndFragment-->
</body>
</html># TP5 · Sécurité Web — Contrôle d'accès et authentification (OWASP Juice Shop)

> Audit réalisé en local sur une instance OWASP Juice Shop (mode CTF), dans un environnement isolé (VM Kali) fourni dans le cadre du cours. Objectif : illustrer des failles de contrôle d'accès (**A01 Broken Access Control**) et d'authentification (**A07**) de l'OWASP Top 10 2025, et expliquer la défense associée à chacune.

## Sommaire

- [[Contexte et cadre](https://claude.ai/chat/215e90e6-8427-43f7-8ad1-6b519af9fd3b#contexte-et-cadre)](#contexte-et-cadre)
- [[Mission 1 — IDOR : voir le panier d'un autre client](https://claude.ai/chat/215e90e6-8427-43f7-8ad1-6b519af9fd3b#mission-1--idor--voir-le-panier-dun-autre-client)](#mission-1--idor--voir-le-panier-dun-autre-client)
- [[Mission 2 — Connexion admin par brute force](https://claude.ai/chat/215e90e6-8427-43f7-8ad1-6b519af9fd3b#mission-2--connexion-admin-par-brute-force)](#mission-2--connexion-admin-par-brute-force)
- [[Mission 2b — Élévation de privilège par mass assignment](https://claude.ai/chat/215e90e6-8427-43f7-8ad1-6b519af9fd3b#mission-2b--%C3%A9l%C3%A9vation-de-privil%C3%A8ge-par-mass-assignment)](#mission-2b--élévation-de-privilège-par-mass-assignment)
- [[Rappel — Zone d'administration non protégée](https://claude.ai/chat/215e90e6-8427-43f7-8ad1-6b519af9fd3b#rappel--zone-dadministration-non-prot%C3%A9g%C3%A9e)](#rappel--zone-dadministration-non-protégée)
- [[Mission 3 — Commande à total négatif (logique métier)](https://claude.ai/chat/215e90e6-8427-43f7-8ad1-6b519af9fd3b#mission-3--commande-%C3%A0-total-n%C3%A9gatif-logique-m%C3%A9tier)](#mission-3--commande-à-total-négatif-logique-métier)
- [[Bonus compétition — HPP sur le panier](https://claude.ai/chat/215e90e6-8427-43f7-8ad1-6b519af9fd3b#bonus-comp%C3%A9tition--http-parameter-pollution-hpp)](#bonus-compétition--http-parameter-pollution-hpp)
- [[Bonus compétition — CSRF sur le profil](https://claude.ai/chat/215e90e6-8427-43f7-8ad1-6b519af9fd3b#bonus-comp%C3%A9tition--csrf-sur-le-profil)](#bonus-compétition--csrf-sur-le-profil)
- [Option — Forger un JWT (`alg: none`)](#option--forger-un-jwt-alg-none)
- [[Divers — A10 et A02](https://claude.ai/chat/215e90e6-8427-43f7-8ad1-6b519af9fd3b#divers--a10-et-a02)](#divers--a10-et-a02)
- [[Tableau de synthèse des défenses](https://claude.ai/chat/215e90e6-8427-43f7-8ad1-6b519af9fd3b#tableau-de-synth%C3%A8se-des-d%C3%A9fenses)](#tableau-de-synthèse-des-défenses)

## Contexte et cadre

Toutes les actions décrites ci-dessous ont été menées **uniquement** sur l'instance OWASP Juice Shop fournie pour le TP, dans une VM Kali isolée, sur des comptes créés pour l'exercice. Reproduire ces techniques sur un site réel ou un compte qui n'est pas le sien constitue une infraction pénale (art. 550bis, 314bis du Code pénal belge).

Objectif pédagogique : distinguer **authentification** (prouver qui on est) et **autorisation** (ce qu'on a le droit de faire), et comprendre pourquoi le serveur — jamais le client — doit être la seule source de vérité pour ces décisions.

---

## Mission 1 — IDOR : voir le panier d'un autre client

**Catégorie :** A01 Broken Access Control — *Insecure Direct Object Reference (IDOR)*

### Principe

Chaque panier est identifié par un numéro (`bid`). L'application affiche le panier correspondant à ce numéro sans revérifier, côté serveur, qu'il appartient bien à l'utilisateur connecté.

### Étapes réalisées

1. Connexion au compte client, ajout d'un produit au panier.
2. Ouverture des DevTools du navigateur → onglet **Storage / Session Storage** → repérage de la clé `bid` (identifiant du panier courant), ici `bid: "7"`.

   ![[Session Storage avant modification](https://claude.ai/chat/images/mission1-session-storage.png)](images/mission1-session-storage.png)

3. Modification de cette valeur (décrémentation/incrémentation de `bid`), puis rafraîchissement de la page `/#/basket`.
4. Le panier affiché change : il ne s'agit plus du panier du compte connecté, mais de celui d'un **autre utilisateur** (ici le panier associé à l'adresse `kylian.mv@gmail.com`). Le challenge **« View Basket »** est validé et le flag s'affiche.

   ![[Challenge résolu – panier d'un autre utilisateur affiché](https://claude.ai/chat/images/mission1-basket-resultat.png)](images/mission1-basket-resultat.png)

### Résultat

Accès en lecture au panier d'un compte tiers, simplement en modifiant un identifiant côté client (`bid`), sans aucune authentification supplémentaire ni vérification de propriété.

### Ce qui a manqué côté serveur

Le serveur a traité `bid` comme une preuve suffisante d'autorisation, alors que ce n'est qu'une donnée fournie par le navigateur — donc manipulable. Il aurait dû, à **chaque requête** sur `/api/Baskets/:id`, vérifier que le panier demandé appartient bien à l'utilisateur authentifié par le jeton de session (et non se fier à l'identifiant transmis).

### Défense

Vérifier côté serveur, à chaque accès à une ressource, que l'objet demandé appartient à l'utilisateur courant (contrôle d'accès au niveau de l'objet). Un identifiant venu du client ne prouve rien : c'est une IDOR classique, cas d'école de A01.

---

## Mission 2 — Connexion admin par brute force

**Catégorie :** A07 Authentication Failures

### Principe

Le compte administrateur existe, son adresse e-mail est publique (visible dans les avis produits) et son mot de passe est faible. Aucune limitation du nombre de tentatives de connexion (*rate limiting*) n'est en place.

### Étapes réalisées

1. Récupération de l'adresse e-mail admin via les avis clients sur les produits.
2. Constat qu'aucune limite de tentatives n'est appliquée sur `/rest/user/login`.
3. Attaque par dictionnaire avec `ffuf` contre le endpoint de login, en utilisant `rockyou.txt` :

   ```bash
   # rockyou est dans /usr/share/wordlists/ (au besoin : gunzip -k rockyou.txt.gz)
   ffuf -w /usr/share/wordlists/rockyou.txt -X POST \
     -u http://127.0.0.1:3001/rest/user/login \
     -H 'Content-Type: application/json' \
     -d '{"email":"admin@juice-sh.op","password":"FUZZ"}' \
     -mc 200 -fr 'Invalid email or password'
   ```

4. La requête renvoyant un code `200` (au lieu du message `Invalid email or password`) révèle le mot de passe correct.

### Résultat

Connexion réussie sur le compte administrateur, sans aucune injection : uniquement grâce à un mot de passe faible et à l'absence de limitation des tentatives.

### Défense

Deux fautes se cumulent ici : un mot de passe faible et l'absence de rate limiting. Il faut imposer une politique de mot de passe robuste, limiter et ralentir les tentatives (rate limiting / verrouillage progressif), ajouter une MFA, et ne jamais laisser de compte par défaut. Le mot de passe doit être stocké haché, lent et salé (bcrypt, argon2).

---

## Mission 2b — Élévation de privilège par mass assignment

**Catégorie :** A01 Broken Access Control — élévation de privilège horizontale/verticale

### Étapes réalisées

1. Déconnexion, puis démarrage de la création d'un nouveau compte, requête interceptée dans Burp Suite (`POST /api/Users`).
2. Ajout manuel, dans le corps JSON de la requête, du champ `"role": "admin"`, avant de la transmettre.
3. Connexion avec ce nouveau compte : il dispose des droits d'administrateur.

### Résultat

Création d'un compte administrateur persistant, entièrement maîtrisé, sans dépendre du mot de passe de l'admin d'origine.

### Défense

Le serveur ne doit jamais recopier en bloc (*mass assignment*) les champs envoyés par le client. Un champ sensible comme `role` doit être fixé côté serveur, jamais lu depuis la requête : on utilise une liste blanche des champs acceptés à l'inscription.

Dans le référentiel MITRE ATT&CK, cette action correspond à **T1136 – Create Account** (tactique *Persistence*).

---

## Rappel — Zone d'administration non protégée

La page `/#/administration` n'est pas protégée par un contrôle serveur : elle est seulement retirée du menu, et la seule barrière est un *guard* Angular côté client qui lit le rôle dans le jeton. Son code est livré au navigateur de tout utilisateur, admin ou non.

**Défense :** cacher une page côté client n'est pas un contrôle d'accès (*security by obscurity*). L'autorisation doit être vérifiée par rôle, côté serveur, sur chaque ressource, avec un principe de refus par défaut (*deny by default*).

---

## Mission 3 — Commande à total négatif (logique métier)

**Catégorie :** A06 Insecure Design

### Étapes réalisées

1. Ajout d'un produit au panier.
2. Interception de la requête `POST /api/BasketItems` dans Burp Suite, et remplacement de la quantité par une valeur négative (ex. `-100`). L'interface web l'interdit, mais l'API l'accepte sans validation.
3. Validation de la commande : le total affiché devient négatif.

### Résultat

Commande passée avec un total négatif — un abus de logique métier qui, dans un contexte réel, enrichirait le compte client au lieu de le débiter.

### Défense

Un validateur de type ne suffit pas (un nombre négatif reste un nombre valide). Il faut vérifier la règle métier côté serveur : `quantité > 0` et `total >= 0`. Ne jamais faire confiance à une quantité ou un montant fournis par le client — c'est un défaut de conception, pas un simple oubli d'échappement.

---

## Bonus compétition — HTTP Parameter Pollution (HPP)

**Objectif :** déposer un produit dans le panier d'un autre utilisateur en dupliquant un paramètre.

1. Observation de la requête `POST /api/BasketItems`, relevé du `BasketId` et du jeton d'autorisation propres au compte.
2. Tentative avec le `BasketId` d'un autre panier : refusée (contrôle d'appartenance effectif... en apparence).
3. Envoi de **deux fois** le paramètre `BasketId` dans le corps de la requête (le sien en premier, celui de la cible ensuite) : la validation lit le premier paramètre, mais l'enregistrement utilise le second.

**Résultat :** un produit apparaît dans le panier d'un utilisateur tiers.

**Défense :** rejeter les requêtes contenant des paramètres dupliqués de même nom, et contrôler l'accès au niveau de l'objet métier (ce panier appartient-il réellement à cet utilisateur ?) plutôt que sur un identifiant simplement recopié depuis la requête.

---

## Bonus compétition — CSRF sur le profil

**Objectif :** modifier le nom d'un utilisateur via une requête déclenchée depuis un site tiers, à son insu.

1. Repérage de la page de profil rendue côté serveur (`http://127.0.0.1:3001/profile`), qui accepte un `POST` avec un champ `username`, sans jeton anti-CSRF.
2. Rédaction, sur une page externe autorisée pour le défi (`htmledit.squarefree.com`), d'un formulaire auto-soumis vers cette URL avec un nouveau `username`.
3. Ouverture de la page externe tout en restant connecté à la boutique : le navigateur transmet automatiquement le cookie de session, et le nom change sans action volontaire de l'utilisateur sur le site légitime.

**Remarque :** le cookie de session étant en `SameSite=Lax`, l'attaque peut échouer si le cookie est ancien ; une reconnexion récente facilite la réussite.

**Défense :** un jeton anti-CSRF imprévisible, lié à la session, exigé pour toute action sensible, est la vraie protection — un site tiers ne peut pas le deviner. En complément : cookies `SameSite=Strict` et `Secure`, vérification des en-têtes `Origin`/`Referer`. Le cookie de session seul ne suffit jamais à prouver l'intention de l'utilisateur.

---

## Option — Forger un JWT (`alg: none`)

Le jeton délivré à la connexion n'est que de l'encodage base64 (pas du chiffrement) : il peut être décodé, modifié (ex. changement d'e-mail), puis sa signature neutralisée (`alg: none`). Une application qui ne vérifie pas correctement la signature acceptera alors un jeton que personne n'a réellement signé.

**Outils utilisés :** décodage sur `jwt.io`, forge via l'extension **JWT Editor** de Burp Suite.

**Défense :** un jeton de session doit être signé et sa signature vérifiée côté serveur ; un jeton `alg: none` doit être rejeté explicitement ; aucun secret ne doit jamais être placé dans un jeton, celui-ci étant lisible par n'importe qui.

---

## Divers — A10 et A02

| Test | Constat | Catégorie |
|---|---|---|
| Visite d'une route inexistante (`/rest/qwertz`) | L'application renvoie une erreur avec des détails internes (stack trace, chemins, etc.) | **A10** – Mishandling of Exceptional Conditions : une application en production ne doit jamais exposer sa « plomberie » interne au client. |
| Accès à `/metrics` | Endpoint de supervision accessible sans aucune authentification | **A02** – Security Misconfiguration : un service interne de monitoring laissé exposé publiquement est une erreur de configuration. |

---

## Tableau de synthèse des défenses

| Attaque | Ce qui l'a permise | Défense (côté dev) |
|---|---|---|
| Voir le panier d'un autre (IDOR) | Un identifiant venu du client suffit à accéder à l'objet | Vérifier côté serveur que l'objet appartient à l'utilisateur, à chaque requête |
| Connexion admin (mot de passe faible) | Mot de passe faible + aucune limite de tentatives | Politique de mot de passe, rate limiting, MFA, pas de compte par défaut |
| Compte admin fabriqué (mass assignment) | Le serveur recopie un champ `role` envoyé par le client | Liste blanche des champs acceptés, `role` fixé côté serveur |
| Zone d'administration (privilège vertical) | Une page cachée côté client prise pour un contrôle | Contrôle de rôle côté serveur, deny by default |
| Commande truquée (logique métier, A06) | Quantité négative acceptée, total négatif | Valider la règle métier côté serveur (quantité > 0, total >= 0) |
| HPP sur le panier | Paramètre dupliqué interprété différemment par la validation et l'enregistrement | Rejeter les paramètres dupliqués, contrôle au niveau de l'objet |
| CSRF sur le profil | Aucun jeton anti-CSRF sur une action sensible | Jeton anti-CSRF, cookies `SameSite=Strict`/`Secure`, vérification `Origin`/`Referer` |
| Jeton forgé (JWT) | Signature non vérifiée (`alg: none`) | Signer et vérifier le jeton, rejeter `none`, aucun secret dans le jeton |

### À retenir

Toutes ces attaques partagent une même racine : **l'application a fait confiance à une valeur fournie par le client** (un identifiant, un champ de formulaire, un jeton) **au lieu de la vérifier côté serveur**. Le contrôle d'accès doit toujours être décidé côté serveur, en refusant par défaut, et revérifié à chaque requête — jamais déduit d'une donnée transmise par le navigateur.