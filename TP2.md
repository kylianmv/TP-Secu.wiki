# TP2 — Fiche de surface d'attaque d'ACME

Nom : Kylian Mostin-Vanderplanck     
Date : 2026-02-12     
Position d'observation : Kali, hôte des deux réseaux Docker du labo.

## Carte observée

| IP | Ports et protocoles testés | Services / versions identifiées | Limites / vérifications restantes |
|---|---|---|---|
| `172.21.0.1` / `172.22.0.1` | Host discovery (`-sn`) / interface locale | Passerelles Docker / interfaces de Kali (hors périmètre cible ACME) | Ne pas compter comme serveurs ACME ; reflètent la vue directe depuis Kali |
| `172.21.0.10` | `80/tcp` (top 1000 TCP + NSE `-sC`) | `http` — Apache httpd `2.4.69` (`WebServer`, méthode `TRACE` signalée) | Ports TCP hors top 1000 et ports UDP non testés ; vulnérabilité non démontrée par un simple scan |
| `172.21.0.11` | `22/tcp`, `80/tcp` (`-sV`, `-sC`, `-sS`, `-sT`) | `ssh` (`22/tcp` open) — OpenSSH `8.9p1` Ubuntu `3ubuntu0.18` ; `80/tcp` closed | Ports hors sélection non testés ; `-sS` et `-sT` donnent le même état ici, sans prouver l'absence de trace réseau |
| `172.21.0.13` | Top 1000 TCP + `6379/tcp` (`-sV`, `redis-info`) | `redis` (`6379/tcp` open) — Redis `7.4.11` (`role:master`, bind `*` / `-::*`) | Absent du top 1000 TCP par défaut ; `redis-info` montre la config/exposition sans prouver d'exploitation |
| `172.21.0.14` | Top 1000 TCP (`-sV`) après `nmap -sn` | Hôte actif (`Host is up`), aucun port TCP ouvert sur les 1000 premiers ports | « Hôte vivant » sans port TCP ouvert : autres ports TCP, services UDP ou écoute non exposée non exclus |
| `172.22.0.12` | Top 1000 TCP (`-sV`) | `mysql` (`3306/tcp` open) — MySQL `8.0.43` | Ports hors top 1000 et UDP non testés ; accès `root` depuis `172.22.0.1` refusé (`ERROR 1045`) |
| `172.22.0.13` | Top 1000 TCP (`-sV`, `-sS` sur `445`) | `netbios-ssn` / `microsoft-ds` (`139/tcp`, `445/tcp` open) — Samba `smbd 4` | Ports hors top 1000 et UDP non testés ; l'ouverture du port ne détaille pas les ACL par partage |
| `172.22.0.14` | Top 1000 TCP (`-sV`) + `161/udp` (`-sU -sV`) | `snmp` (`161/udp` open) — SNMPv1 / SNMPv3 (`snmpsim`), `enum-edge-router-01` | Scan TCP seul ne voyait rien ; les autres OID/interfaces UDP ne sont pas tous parcourus ici[cite: 2, 3, 4, 5, 12, 13, 14, 15, 17, 18, 23]

Les passerelles `.1` sont des interfaces de Kali : les distinguer des sept cibles.
Une version non identifiée ou une vulnérabilité non démontrée n'est pas à inventer.

## Constat 1

- Observation et preuve (commande, fichier de sortie ou paquet) : `snmpwalk -v2c -c public 172.22.0.14 1.3.6.1.2.1.1` révèle le modèle annoncé (`Cisco IOS Software, ENUM-2901 Software (15.7(3)M3)...`), le contact (`noc@enum.lab`), le nom (`enum-edge-router-01`) et l'emplacement (`HQ Datacenter - Rack 12 - Edge Rack`) ; `tshark -r ~/tp2-traces/reseau.pcapng -Y snmp -T fields -e ip.src -e ip.dst -e snmp.community` montre la communauté `public` en clair entre `172.22.0.1` et `172.22.0.14`.
- Condition d'accès (invité, compte fourni, secret partagé, test de vulnérabilité) : accès réseau sur `161/udp` avec le secret partagé trivial `public` en SNMPv2c (sans chiffrement).
- Risque / information réellement accessible : divulgation d'informations système et d'emplacement facilitant la reconnaissance, et lecture/rejeu de la communauté en clair sur le réseau (un secret plus long seul ne corrige pas l'absence de chiffrement).
- Ce que la preuve ne démontre pas : ne prouve ni la compromission de l'équipement ni le déclenchement d'une alerte IDS.
- Protection proposée et vérification attendue (y compris l'usage légitime) : passer à SNMPv3 (`authPriv`) avec un secret fort, remplacer `public` et restreindre `161/udp` aux postes de supervision autorisés ; vérifier avec `snmpwalk` authentifié/chiffré depuis la source légitime et le rejet depuis une source non autorisée.

## Constat 2

- Observation et preuve : sur `127.0.0.1:8080` (`acme-apache-cve`), `curl -sS -I http://127.0.0.1:8080/` annonce `Apache/2.4.49 (Unix)` ; `curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8080/etc/passwd` renvoie `404`, tandis que `curl -sS --path-as-is 'http://127.0.0.1:8080/icons/.%2e/.%2e/.%2e/.%2e/etc/passwd'` retourne le contenu de `/etc/passwd` (associé à CVE-2021-41773 via `searchsploit apache 2.4.49`).
- Condition d'accès : test de vulnérabilité sur `Apache/2.4.49` avec un chemin (`%2e` encodé via `--path-as-is` sur `/icons/`) non bloqué par la configuration.
- Risque / information réellement accessible : path traversal permettant de lire des fichiers accessibles au serveur hors de la racine web (ici `/etc/passwd`).
- Ce que la preuve ne démontre pas : ne donne pas les mots de passe en clair (absents de `/etc/passwd`) et ne démontre pas l'obtention d'un shell (RCE).
- Protection proposée et vérification attendue : mettre à jour vers une version maintenue et corrigée d'Apache HTTP Server et vérifier la sécurisation des alias/répertoires ; contrôler le rejet de la requête de traversée et le bon fonctionnement normal du service web.

## Synthèse

Corriger en premier la mise à jour d'Apache `2.4.49` (path traversal prouvé) et le passage en SNMPv3 chiffré + filtrage sur `161/udp` (exposition et secret en clair).
Cela neutralise une lecture de fichiers démontrée et l'exposition d'un secret partagé en clair sur le réseau.
Vérifier ensuite via les tests refusés/filtrés et la validation des usages légitimes (supervision et accès applicatif).

## Traces conservées

- Sorties Nmap : `~/tp2-traces/scan-dmz.txt`, `~/tp2-traces/scan-lan.txt`, `~/tp2-traces/scan-redis.txt`.
- PCAP et paquet commenté : `~/tp2-traces/reseau.pcapng` (paquets SNMPv2c sur `161/udp` avec la communauté `public` en clair et scan SYN `445/tcp` capturés sur `br-665125e7dc3a`).
- Preuve pour Moodle : capture d'écran avec `echo "TP2 HE202475"` + la commande exécutée + une phrase d'explication.

## Captures d'écran
<img width="809" height="107" alt="Capture d&#39;écran 2026-12-02 182303" src="https://github.com/user-attachments/assets/558b7653-12f2-44c3-b0e2-7b3e80bd53fe" />
<img width="407" height="197" alt="Capture d&#39;écran 2026-12-02 181930" src="https://github.com/user-attachments/assets/3894145c-c246-4f18-ad04-b5217064c379" />
<img width="280" height="413" alt="Capture d&#39;écran 2026-12-02 182211" src="https://github.com/user-attachments/assets/fede25f5-8188-45b9-a67c-02e197664b8d" />
<img width="522" height="443" alt="Capture d&#39;écran 2026-12-02 182241" src="https://github.com/user-attachments/assets/0c7a5825-1ee4-4640-9cb0-5eea43819805" />
<img width="566" height="78" alt="Capture d&#39;écran 2026-12-02 182540" src="https://github.com/user-attachments/assets/4bc42230-bad1-45ed-b6db-912ddfa44d19" />
<img width="359" height="276" alt="Capture d&#39;écran 2026-12-02 184315" src="https://github.com/user-attachments/assets/926b125f-702c-4400-a09d-89b7b9bcdf03" />
<img width="284" height="194" alt="Capture d&#39;écran 2026-12-02 184343" src="https://github.com/user-attachments/assets/cbee2904-46d3-4d36-996b-1d837449ddfc" />
<img width="504" height="164" alt="image" src="https://github.com/user-attachments/assets/8f2f9de5-c95f-419c-a27a-5837f950e1ae" />
