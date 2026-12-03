# TP3 — Attaques Réseau : ARP Spoofing, DNS Cache Poisoning & TCP SYN Flood

- **Étudiant :** Kylian Mostin-Vanderplanck
- **Cours :** Sécurité des réseaux — EPHEC
- **Environnement :** Kali Linux + SEED Labs (Docker `10.9.0.0/24`) + Python (`Scapy`) + Wireshark

---

## Synthèse des exercices réalisés

| Exercice | Cible / Protocole | Technique utilisée | Impact observé | Contre-mesure principale |
| :--- | :--- | :--- | :--- | :--- |
| **1. ARP & MITM** | LAN `10.9.0.0/24` / ARP & Telnet | Empoisonnement cache ARP (`Scapy`) + `ip_forward=1` | Interception bidirectionnelle du trafic et récupération des identifiants `seed`/`dees` en clair | Dynamic ARP Inspection (DAI) + chiffrement (SSH/TLS) |
| **2. DNS Cache Poisoning** | BIND9 (`10.9.0.53`) / DNS (UDP/53) | *Sniff & Spoof* DNS avec injection d'enregistrements `A`, `NS` et *Glue* (`TTL 259200`) | Redirection durable de `www.example.net` vers `10.9.0.153` confirmée dans `dump.db` | DNSSEC + randomisation des ports sources (RFC 5452) |
| **3. TCP SYN Flood** | Serveur Telnet (`10.9.0.5:23`) / TCP | Envoi massif de segments `SYN` avec IP/ports sources aléatoires | Saturation de la file `SYN_RECV` et déni de service (DoS) pour le client légitime | Activation des **SYN Cookies** (`net.ipv4.tcp_syncookies=1`) |

# Exercice 1 — ARP Cache Poisoning & Attaque Man-in-the-Middle (MITM)

- **Environnement :** SEED Labs (`ARP_Attack` — sous-réseau Docker `10.9.0.0/24`)
- **Cibles :** Host A (`10.9.0.5`), Host B (`10.9.0.6`), Attaquant M (`10.9.0.105`)

---

## 1. Objectif et actions réalisées

L'objectif était de détourner le trafic entre deux hôtes d'un même segment LAN en empoisonnant leurs tables ARP, puis d'intercepter une session Telnet en clair.

1. **Vérification initiale :** Contrôle des tables ARP (`arp -n`) sur Host A et Host B avant attaque, confirmant l'association légitime entre chaque IP et sa véritable adresse MAC.
2. **Empoisonnement ARP (Scapy) :** Exécution d'un script Python forgeant en boucle des paquets ARP falsifiés (*ARP Request / ARP Reply / Gratuitous ARP*) envoyés sur l'interface pont du réseau `10.9.0.0/24` afin d'associer les adresses IP `10.9.0.5` et `10.9.0.6` à l'adresse MAC de l'attaquant (`10.9.0.105`).
3. **Activation du routage IP (MITM) :** Activation de `net.ipv4.ip_forward=1` sur la machine attaquante afin de relayer le trafic intercepté vers sa destination légitime sans couper la communication entre Host A et Host B.
4. **Capture et analyse :** Lancement d'une session `telnet 10.9.0.6` depuis Host A (`seed` / `dees`) tout en capturant le trafic avec Wireshark (`Follow TCP Stream`).

---

## 2. Observations

- Les tables ARP de Host A et Host B ont été modifiées : les deux victimes résolvent désormais l'IP de leur correspondant vers l'adresse MAC de l'attaquant.
- Grâce à l'activation de l'`ip_forward`, la session Telnet fonctionne normalement du point de vue des utilisateurs, rendant l'interception invisible sans inspection réseau.
- Dans Wireshark, le flux TCP reconstitué révèle intégralement en clair les identifiants saisis (`seed` / `dees`) ainsi que toutes les commandes exécutées.

---

## 3. Analyse et contre-mesures (Débrief)

- **Pourquoi l'attaque fonctionne-t-elle ?** Le protocole ARP est sans état (*stateless*) et dépourvu d'authentification : toute machine du réseau local accepte et met en cache une réponse ARP même sans avoir émis de requête préalable.
- **Contre-mesures :**
  - **Dynamic ARP Inspection (DAI)** sur les commutateurs managés (couplé au *DHCP Snooping*) pour rejeter les paquets ARP dont le couple IP/MAC ne correspond pas à la base légitime.
  - **Entrées ARP statiques** sur les serveurs ou passerelles critiques.
  - **Chiffrement de bout en bout** (remplacement systématique de Telnet par **SSH**, HTTP par **HTTPS**) : même en position MITM, le contenu des échanges reste illisible.

<img width="806" height="514" alt="Capture d&#39;écran 2026-12-03 150458" src="https://github.com/user-attachments/assets/778af621-f995-47ad-8221-dd7c2590781b" />

# Exercice 2 — DNS Cache Poisoning (Serveur DNS Local)

- **Environnement :** SEED Labs (`DNS_Local` — sous-réseau Docker `10.9.0.0/24`)
- **Cibles :** User (`10.9.0.5`), Local DNS Server BIND9 (`10.9.0.53`), Attaquant (`10.9.0.105`)

---

## 1. Objectif et actions réalisées

L'objectif était d'empoisonner le cache d'un résolveur DNS local (BIND9) afin de rediriger durablement toutes les requêtes destinées au domaine `example.net` vers une adresse IP contrôlée par l'attaquant (`10.9.0.153`).

1. **Vérification préalable :** Vidage du cache BIND9 (`rndc flush`) et requête initiale `dig www.example.net` depuis la machine utilisateur (`10.9.0.5`) pour observer la résolution légitime.
2. **Sniff & Spoof DNS (Scapy) :** Exécution sur l'interface pont `br-...` du script `dns_sniff_spoof.py` écoutant les requêtes DNS sortantes (`udp port 53`) émises par `10.9.0.53` vers les serveurs racines/TLD.
3. **Injection de faux enregistrements :** Dès la détection d'une requête pour `www.example.net`, forge et envoi immédiat d'une réponse DNS usurpée reprenant exactement l'**ID de transaction**, le **port source UDP** et la section *Question* de la requête, tout en injectant :
   - Section *Answer* : `www.example.net -> 10.9.0.153`
   - Section *Authority* (empoisonnement de zone) : `example.net -> ns.attacker32.com` (`TTL = 259200` s, soit 3 jours)
   - Section *Additional* (Glue record) : `ns.attacker32.com -> 10.9.0.153`
4. **Validation :** Relance de `dig www.example.net` et extraction du cache BIND9 via `rndc dumpdb -cache` (`/var/cache/bind/dump.db`).

---

## 2. Observations

- L'attaquant étant situé sur le même segment réseau que le serveur DNS local, sa réponse forgée arrive avant celle des véritables serveurs DNS faisant autorité, qui est alors ignorée par BIND9.
- Toute requête ultérieure pour `www.example.net` (ou tout autre sous-domaine de `example.net`) renvoie immédiatement `10.9.0.153` sans même générer de trafic DNS externe.
- Le fichier `dump.db` confirme la persistance des faux enregistrements `NS` et `A` dans le cache du résolveur avec un TTL de `259200`.

---

## 3. Analyse et contre-mesures (Débrief)

- **Pourquoi l'attaque fonctionne-t-elle ?** Le protocole DNS classique repose sur UDP sans signature cryptographique : le résolveur valide une réponse uniquement sur la correspondance de l'adresse IP, des ports et de l'ID de transaction (16 bits). De plus, l'acceptation d'enregistrements *Authority* (*bailiwick*) permet d'empoisonner tout un domaine en une seule réponse.
- **Contre-mesures :**
  - **DNSSEC :** Signature cryptographique des zones DNS permettant au résolveur de vérifier l'authenticité et l'intégrité des réponses reçues.
  - **Randomisation des ports sources UDP et de l'ID de transaction (RFC 5452) :** Rend le devinement quasi impossible pour un attaquant hors-chemin (*off-path*).
  - **DNS over TLS (DoT) / DNS over HTTPS (DoH) :** Protège les échanges DNS contre l'écoute et la falsification sur le réseau local.

<img width="803" height="496" alt="Capture d&#39;écran 2026-12-03 160212" src="https://github.com/user-attachments/assets/af082cbf-657c-4454-bee3-42af2389eba3" />

# Exercice 3 — Déni de Service TCP : SYN Flood & Protection SYN Cookies

- **Environnement :** SEED Labs (`TCP_Attacks` — sous-réseau Docker `10.9.0.0/24`)
- **Cibles :** Victim (`10.9.0.5`, serveur Telnet port `23`), User1 (`10.9.0.6`), Attaquant

---

## 1. Objectif et actions réalisées

L'objectif était de saturer la file des connexions semi-ouvertes d'un serveur TCP par une attaque *SYN Flood* afin de bloquer l'accès aux utilisateurs légitimes, puis d'évaluer l'efficacité de la protection noyau par **SYN Cookies**.

1. **Test nominal :** Vérification de l'accès légitime via `telnet 10.9.0.5` depuis `user1-10.9.0.6` (affichage immédiat de l'invite `login:`).
2. **Désactivation des SYN Cookies :** Vérification que `net.ipv4.tcp_syncookies=0` est actif sur `victim-10.9.0.5`.
3. **Lancement du SYN Flood (Scapy) :** Exécution du script `synflood.py` envoyant en boucle rapide des paquets TCP `SYN` vers `10.9.0.5:23` avec des adresses IP sources aléatoires (usurpées), des ports sources aléatoires et des numéros de séquence aléatoires.
4. **Observation de l'impact :** Surveillance de la table des connexions sur la victime (`netstat -tn | grep SYN_RECV`) et tentative de connexion légitime depuis `user1-10.9.0.6`.
5. **Arrêt et remédiation :** Interruption du script (`Ctrl + C`), vérification du retour à la normale, puis activation de `net.ipv4.tcp_syncookies=1` pour tester la résilience du serveur sous attaque.

---

## 2. Observations

- Pendant le flood, la table réseau de `victim-10.9.0.5` se remplit d'entrées à l'état `SYN_RECV` provenant d'adresses IP sources aléatoires inexistantes.
- Comme ces IP sources sont usurpées (ou ne répondent pas), le serveur conserve chaque demi-connexion en mémoire en attendant le `ACK` final du *three-way handshake* (retransmissions `SYN-ACK`).
- Une fois la file `tcp_max_syn_backlog` saturée, les tentatives de connexion légitimes depuis `user1-10.9.0.6` restent bloquées sur `Trying 10.9.0.5...` et échouent par dépassement de délai (*timeout*).
- Dès l'arrêt du flood (ou après activation de `tcp_syncookies=1`), le client légitime parvient de nouveau à établir sa session Telnet instantanément.

---

## 3. Analyse et contre-mesures (Débrief)

- **Pourquoi l'attaque fonctionne-t-elle ?** Lors de la réception d'un segment `SYN`, la pile TCP alloue traditionnellement une structure mémoire (*Transmission Control Block*) dans la file d'attente `SYN_RECV` avant même d'avoir la preuve que l'adresse IP source existe réellement. Une asymétrie de ressources permet alors à un attaquant d'épuiser cette file à faible coût.
- **Contre-mesures :**
  - **TCP SYN Cookies (`net.ipv4.tcp_syncookies=1`) :** Lorsque la file `SYN` est pleine, le serveur n'alloue aucune mémoire ; il encode les paramètres de la connexion dans le numéro de séquence initial (`ISN`) du paquet `SYN-ACK` via une fonction cryptographique et ne crée la socket qu'à réception d'un `ACK` valide.
  - **Filtrage anti-spoofing (BCP 38 / uRPF) :** Empêcher l'émission de paquets avec des adresses IP sources usurpées en bordure de réseau.
  - **Rate-limiting / Pare-feu / Proxys SYN :** Limitation du débit de nouveaux `SYN` par seconde (`iptables`/`nftables` ou équipements anti-DDoS).

<img width="805" height="492" alt="Capture d&#39;écran 2026-12-03 161344" src="https://github.com/user-attachments/assets/5e90e402-0b4f-4f7a-a0b6-f2a63c379569" />
