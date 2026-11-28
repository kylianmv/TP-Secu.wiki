# TP1 - Fiche de renseignement ACME-BE

**Auteur : Kylian Mostin-Vanderplanck**

## Trouvailles

| # | Information | Source (page / fichier) | Méthode (outil, commande) | Fuite ou volontaire ? |
|---|---|---|---|---|
| 1 | Liste d'employés et rôles (Jean Lefevre CEO, Sophie Maes IT, Karim Haddad Dev) + format e-mail (`p.nom@acme-be.example`) | `equipe.html` | Navigateur / `cat` | Volontaire (mais facilite le ciblage) |
| 2 | Absence du CEO (salon EuroElec Munich du 17 au 20 nov., joignable uniquement par e-mail) + projet de migration VPN | `blog.html` | Navigateur / `cat` | Volontaire (trop bavard) |
| 3 | Service comptabilité : Nadia Peeters (`factures@acme-be.example`), paiements traités chaque vendredi | `contact.html` | Navigateur / `cat` | Volontaire |
| 4 | Commentaire HTML de dev révélant une ancienne sauvegarde `/interne-old/` | `index.html` | Code source (`Ctrl+U`) / `cat` | Fuite |
| 5 | `robots.txt` listant `/interne-old/` + mémo IT : même mot de passe Windows/VPN/webmail, MFA non activée, mot de passe admin partagé, existence de M. Vandenberghe | `robots.txt` et `/interne-old/index.html` | `cat` | Fuite |
| 6 | Photo `siege.jpg` prise par Sophie Maes (iPhone 13, iOS 16.3.1, 12/03/2025) avec coordonnées GPS `50°40'9.84"N, 4°36'51.84"E` | `files/siege.jpg` | `exiftool siege.jpg` | Fuite (métadonnées EXIF) |
| 7 | Auteur `j.lefevre` (Microsoft Word 2019) dans les métadonnées du rapport | `files/rapport-2025.pdf` | `exiftool rapport-2025.pdf` | Fuite (métadonnées PDF) |
| 8 | Auteur `m.vandenberghe` (Microsoft Macintosh Word, 14/03/2025), absent de la page Équipe | `files/procedure-vpn.docx` | `exiftool procedure-vpn.docx` | Fuite (métadonnées DOCX) |
| 9 | Post-it visible sur le tableau blanc avec le mot de passe du Wi-Fi invités `ACME-Guest` | `files/equipe-2024.jpg` | Inspection visuelle | Fuite physique |
| 10 | Autoindex actif sur `/files/`, note interne de MV et jeton encodé en Base64 | `files/notes.txt` | `cat` + `base64 -d` | Fuite |
| 11 | Archive ZIP (`secret.txt`) dissimulée à la fin de l'image du logo | `files/logo.png` | `binwalk logo.png` + `unzip` | Fuite (stéganographie / fichier concaténé) |
| 12 | Mot de passe Wi-Fi invités `ACME-Guest` dans le QR code | `files/qr.png` | `zbarimg qr.png` | Volontaire (mais exposé en ligne) |
| 13 | Infra `ephec.be` (OSINT passif) : messagerie Microsoft 365 (`mail.protection.outlook.com`), SPF strict (`-all`), services tiers vérifiés (Google, Adobe, Anthropic, Autodesk, Hotjar) | DNS publics `ephec.be` | `dig ephec.be MX/TXT +short` | Public (infrastructure) |

## Flags

| # | Flag | Où | Comment |
|---|---|---|---|
| 1 | `ACME{html_source_oublie}` | `index.html` | Commentaire HTML laissé par KH |
| 2 | `ACME{robots_cache_le_backup}` | `/interne-old/index.html` | Trouvé via `robots.txt` (`Disallow: /interne-old/`) |
| 3 | `ACME{exif_garde_tout}` | `files/siege.jpg` | Champ `User Comment` via `exiftool` |
| 4 | `ACME{pdf_metadata_auteur}` | `files/rapport-2025.pdf` | Champ `Keywords` via `exiftool` |
| 5 | `ACME{docx_chemin_interne}` | `files/procedure-vpn.docx` | Extraction XML (`unzip -p ... word/document.xml`) |
| 6 | `ACME{binwalk_zip_planque}` | `files/logo.png` -> `secret.txt` | Repéré avec `binwalk`, extrait avec `unzip` |
| 7 | `ACME{base64_facile_a_lire}` | `files/notes.txt` | Décodage de la chaîne avec `base64 -d` |
| 8 | `ACME{qr_code_scanne}` | `files/qr.png` | Lecture du QR code avec `zbarimg` |
| 9 | `ACME{zoom_sur_le_post_it}` | `files/equipe-2024.jpg` | Zoom visuel sur le post-it jaune du tableau blanc |

## Screenshots

<img width="811" height="195" alt="Capture d&#39;écran 2026-11-18 141644" src="https://github.com/user-attachments/assets/2d3b8171-e943-4017-944a-a6b1da21ab1c" />
<img width="806" height="422" alt="Capture d&#39;écran 2026-11-18 144602" src="https://github.com/user-attachments/assets/d3b76867-b389-4234-a01a-539e80a0662b" />
<img width="809" height="491" alt="Capture d&#39;écran 2026-11-18 141146" src="https://github.com/user-attachments/assets/a0ab3534-d119-45c6-9fba-c7fa08bc6c1a" />
<img width="661" height="221" alt="Capture d&#39;écran 2026-11-18 141436" src="https://github.com/user-attachments/assets/71b8842f-7ce3-4baa-aede-62f94259b9fa" />
<img width="797" height="431" alt="Capture d&#39;écran 2026-11-18 145029" src="https://github.com/user-attachments/assets/24d1ab31-c27f-4b7a-b895-7e0b9b268dd8" />
<img width="813" height="289" alt="Capture d&#39;écran 2026-11-18 145246" src="https://github.com/user-attachments/assets/2c01a4a8-dfce-4dca-a9d3-4f91ba8d80c1" />
<img width="807" height="537" alt="Capture d&#39;écran 2026-11-18 145537" src="https://github.com/user-attachments/assets/1e491441-d64c-4747-8d48-d1247f620795" />
<img width="806" height="491" alt="Capture d&#39;écran 2026-11-18 150026" src="https://github.com/user-attachments/assets/b4d7154a-eac1-422a-b237-6e57f7bb6cd3" />
<img width="517" height="496" alt="Capture d&#39;écran 2026-11-18 150040" src="https://github.com/user-attachments/assets/35ecb1f5-cf74-4033-90aa-ceb0b9a4a512" />
<img width="475" height="488" alt="Capture d&#39;écran 2026-11-18 150350" src="https://github.com/user-attachments/assets/7f6fc66b-1888-4d7d-9641-23401d4bc08f" />



## Le profil de la cible

| Question du fraudeur | Réponse | Source |
|---|---|---|
| Qui dois-je convaincre de faire un virement ? | Nadia Peeters (service comptabilité, `factures@acme-be.example`) | `contact.html` |
| Au nom de qui vais-je écrire ? | Jean Lefevre (CEO) | `equipe.html` |
| Quelle adresse e-mail vais-je imiter ? | `j.lefevre@acme-be.example` (déduite du format publié + confirmée par l'auteur PDF) | `equipe.html` + `rapport-2025.pdf` |
| Quand frapper ? | Vendredi pendant la période du 17 au 20 novembre (CEO au salon EuroElec à Munich, joignable uniquement par mail ; paiements traités le vendredi) | `blog.html` + `contact.html` |
| Quels détails internes rendront mon message crédible ? | 1. La migration VPN en cours menée par Sophie Maes et son équipe. 2. Le nom de l'admin système M. Vandenberghe ou l'utilisation de Word/Mac en interne. | `blog.html`, `/interne-old/index.html`, `procedure-vpn.docx` |
| Par quel portail l'employé se connecte-t-il ? | `webmail.html` (mêmes identifiants que Windows/VPN, sans MFA) | `/interne-old/index.html` |

## Le phishing kit (mission 6)

* **Ce qui trahissait le faux portail :** l'URL dans la barre d'adresse (`http://127.0.0.1` au lieu de l'adresse légitime `http://localhost:8080/webmail.html`) ainsi que l'absence de connexion chiffrée HTTPS/certificat valide.
* **Pourquoi la MFA protège :** même si l'attaquant récupère le couple identifiant/mot de passe sur la fausse page, il ne peut pas se connecter sans le second facteur.
* **Pourquoi un gestionnaire de mots de passe protège :** il associe chaque mot de passe à un nom de domaine précis et refuse de remplir automatiquement les champs sur un domaine différent ou une adresse IP inconnue (comme `127.0.0.1`), ce qui alerte immédiatement l'utilisateur.

## Recommandations pour ACME

1. **Nettoyage des métadonnées et durcissement web :** nettoyer systématiquement les photos et documents avant publication, désactiver l'autoindex de `/files/`, supprimer les sauvegardes et les commentaires HTML avant mise en production.
2. **Hygiène informationnelle et physique :** ne plus publier publiquement l'agenda précis du CEO ni les jours de traitement des factures, et vérifier les photos avant publication.
3. **Protection contre le phishing et la fraude au CEO :** activer la double authentification sur le webmail et le VPN, supprimer les mots de passe partagés, déployer un gestionnaire de mots de passe et imposer une double validation hors-bande pour tout virement urgent ou inhabituel.

## Une action pour moi

Activer la double authentification sur mes comptes sensibles, utiliser un gestionnaire de mots de passe pour éviter la réutilisation d'identifiants, et nettoyer mes anciens comptes oubliés repérés lors de la mise en bouche.