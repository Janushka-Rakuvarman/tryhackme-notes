# Notes d'apprentissage — TryHackMe

Mon carnet de bord : ce que j'apprends et ce que je pratique au fil de mes labs TryHackMe, pour construire mon portfolio cybersécurité.

> **Rooms TryHackMe complétées (mise à jour : 10 décembre 2026)** : Careers in Cyber, Linux Fundamentals (Part 1), Intro to LAN, Introductory Networking, DNS in Detail, HTTP in Detail, Advent of Cyber Prep Track (dont *Cold Boot*).  
> *Note : ce périmètre correspond exactement aux notions pratiquées et à ce que j'indique sur mon CV.*

---

## 1. Careers in Cyber

- **Ce que j'ai compris** : la cybersécurité ne se résume pas au *hacking*. Elle réunit des rôles côté défense (analyste SOC, réponse à incident), côté attaque (pentester, *red team*) et côté ingénierie/sécurité. Comprendre le fonctionnement d'une attaque aide à mieux surveiller, durcir et protéger un système.
- **Pourquoi c'est important** : savoir situer une alerte ou une vulnérabilité dans le contexte métier permet de prioriser les risques efficacement.
- **Ce que j'ai fait** : j'ai parcouru les différents métiers présentés dans la salle et mis en relation les approches défensives et offensives avec des situations concrètes.

---

## 2. Linux Fundamentals (Part 1)

- **Ce que j'ai compris** : le terminal est essentiel pour naviguer dans l'arborescence d'un système, lire des fichiers et filtrer rapidement des informations dans des journaux (comme `access.log`).

| Commande | À quoi ça sert | Exemple testé |
| :--- | :--- | :--- |
| `ls` | Voir le contenu d'un ou plusieurs dossiers | `ls folder1 folder2 folder3 folder4` |
| `cd` | Changer de dossier | `cd /home/tryhackme` |
| `pwd` | Afficher le chemin du dossier courant | `pwd` |
| `cat` | Afficher le contenu d'un fichier | `cat folder1/passwords.txt` |
| `grep` | Chercher un mot ou un motif dans un fichier | `grep "THM" access.log` |

- **Pourquoi c'est important** : `grep` permet de retrouver très vite une information précise dans de gros fichiers de logs, un réflexe de base pour un analyste SOC.
- **Ce que j'ai fait** : je me suis déplacé dans le système de fichiers, j'ai consulté des fichiers texte et j'ai testé la recherche de motifs dans des logs.
- **Entraînement à venir** : créer moi-même un petit fichier `access.log` factice et y filtrer des adresses IP ou des codes de statut avec `grep` pour automatiser mes réflexes d'analyse.

---

## 3. Intro to LAN

- **Ce que j'ai compris** :
  - **Topologies et SPOF** : un réseau local est souvent organisé autour d'un *switch* ou d'un *hub* (topologie en étoile), où le *switch* constitue un point unique de défaillance (*SPOF*) pour la communication locale.
  - **Subnetting et IPv4** : le découpage en sous-réseaux isole et organise le trafic ; un masque de sous-réseau fait **32 bits** (4 octets de `0` à `255`), avec des notions clés comme la *network address*, l'*host address*, la *default gateway* et la distinction entre IP privée et IP publique.
  - **ARP** : relie l'adresse IP (logique) à l'adresse MAC (matérielle) sur le réseau local via *ARP Request* (broadcast) et *ARP Reply*, en s'appuyant sur le cache ARP.
  - **DHCP** : attribue automatiquement la configuration IP selon le cycle **DORA** (*Discover*, *Offer*, *Request*, *ACK*) et la durée du bail (*lease*).
- **Pourquoi c'est important** : le *MAC spoofing* montre qu'un filtrage basé uniquement sur l'adresse MAC peut être contourné, et une mauvaise segmentation réseau facilite les mouvements latéraux.
- **Ce que j'ai fait** : j'ai étudié le rôle de chaque équipement et suivi les échanges d'adressage local (ARP et DHCP) pas à pas.

---

## 4. Introductory Networking

- **Ce que j'ai compris** :
  - **Modèle OSI (7 couches, de 7 à 1)** : *Application*, *Présentation*, *Session*, *Transport* (**TCP** fiable en **segments**, **UDP** rapide en **datagrams**), *Network* (adressage logique IP, **packets**), *Data Link* (adressage physique MAC, **frames**), *Physical* (signaux/bits).
  - **Encapsulation et dé-encapsulation** : chaque couche ajoute son *header* à l'envoi (et la couche *Data Link* ajoute aussi un *trailer* pour l'intégrité), puis l'ensemble est retiré en remontant à la réception.
  - **TCP/IP (4 couches) et Three-Way Handshake** : *Application*, *Transport*, *Internet*, *Network Interface* ; établissement de connexion TCP en **SYN**, **SYN/ACK**, **ACK**.
  - **DNS et résolution** : ordre de consultation local (`hosts`, cache local) puis serveur récursif, serveurs *root*, *TLD* et *authoritative*, avec gestion du **TTL** en secondes.

| Outil / Notion | Ce que j'en retiens | Commandes / Exemples |
| :--- | :--- | :--- |
| **`ping`** | Teste la connectivité et la latence via **ICMP** et révèle l'IP associée à un domaine (`-i`, `-4`, `-v`). | `ping bbc.co.uk`<br>`ping -c 4 8.8.8.8` |
| **`traceroute`** | Montre le chemin (*hops*) jusqu'à la cible (ICMP sous Windows avec `tracert`, UDP par défaut sous Unix/Linux ; `-i`, `-T` pour TCP SYN). | `traceroute tryhackme.com` |
| **`whois`** | Donne les infos d'enregistrement d'un domaine (*registrar*, dates, serveurs de noms) utiles en reconnaissance / OSINT. | `whois facebook.com`<br>`whois microsoft.com` |
| **`dig`** | Interroge un serveur DNS et affiche les enregistrements ainsi que le **TTL** (ex. `86400` s). | `dig google.com @1.1.1.1` |

- **Pourquoi c'est important** : comprendre l'encapsulation, le *handshake* TCP et la résolution DNS permet de diagnostiquer une panne réseau ou de repérer des comportements inhabituels dès la reconnaissance.
- **Ce que j'ai fait** : j'ai manipulé `ping`, `traceroute`, `whois` et `dig` pour observer les routes, les informations de domaine et les réponses DNS.

---

## 5. DNS in Detail

- **Ce que j'ai compris** :
  - **Hiérarchie et règles** : racine (`.`) → *TLD* (*gTLD* comme `.com`/`.org` ou *ccTLD* comme `.fr`/`.co.uk`) → *second-level domain* → *subdomain*. Limites de longueur (63 caractères par label, 253 au total) et caractères autorisés (`a-z`, `0-9`, `-` hors début/fin et hors tirets consécutifs ; pas de `_` dans un sous-domaine).
  - **Résolution et TTL** : cache local → *recursive resolver* → *root* → *TLD* → *authoritative*, avec une durée de mise en cache définie par le **TTL** en secondes.

| Type | Rôle | Exemple | Commande pratiquée |
| :--- | :--- | :--- | :--- |
| **`A`** | Résout un domaine vers une adresse **IPv4** | `104.26.10.229` | `nslookup --type=A www.website.thm` |
| **`AAAA`** | Résout un domaine vers une adresse **IPv6** | `2606:4700:20::681a:be5` | `nslookup --type=AAAA ...` |
| **`CNAME`** | Alias qui pointe vers un autre nom de domaine | `shop.website.thm` → `shops.myshopify.com` | `nslookup --type=CNAME shop.website.thm` |
| **`MX`** | Indique les serveurs mail du domaine et leur priorité | `30 alt4.aspmx.l.google.com` | `nslookup --type=MX website.thm` |
| **`TXT`** | Champ texte libre (vérification de domaine, SPF, DMARC) | Enregistrement texte du domaine | `nslookup --type=TXT website.thm` |

- **Pourquoi c'est important** : les enregistrements DNS publics (`MX`, `TXT`, sous-domaines, `CNAME`) révèlent des informations clés sur l'infrastructure d'une organisation lors d'une phase de reconnaissance (OSINT).
- **Ce que j'ai fait** : j'ai interrogé différents types d'enregistrements DNS avec `nslookup` et vérifié comment le TTL régit la mise en cache.

---

## 6. HTTP in Detail

- **Ce que j'ai compris** :
  - **HTTP et HTTPS** : HTTP échange les ressources web ; **HTTPS** ajoute le chiffrement via **TLS** pour protéger la confidentialité et l'intégrité des échanges.
  - **Anatomie d'une URL** (`http://user:password@tryhackme.com:80/view-room?id=1#task3`) : *scheme*, *user*, *host/domain*, *port*, *path*, *query string* et *fragment*.
  - **Structure requête / réponse** : ligne de requête ou de statut, *headers*, ligne vide puis *body*.
  - **Méthodes** : `GET` (récupérer), `POST` (envoyer / créer), `PUT` (mettre à jour), `DELETE` (supprimer).
  - **Codes de statut** : `100–199` (*Information*), `200–299` (*Success* : `200 OK`, `201 Created`), `300–399` (*Redirection* : `301 Moved Permanently`, `302 Found`), `400–499` (*Client Errors* : `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `405 Method Not Allowed`), `500–599` (*Server Errors* : `500 Internal Server Error`, `503 Service Unavailable`).
  - **Headers et cookies** : `Host`, `User-Agent`, `Content-Length`, `Accept-Encoding`, `Cookie` en requête ; `Set-Cookie`, `Cache-Control`, `Content-Type`, `Content-Encoding` en réponse. Comme HTTP est *stateless*, `Set-Cookie` et `Cookie` permettent de suivre une session.
- **Pourquoi c'est important** :
  - Les identifiants dans l'URL (`user:password@`) sont dangereux car ils peuvent apparaître dans l'historique ou les journaux.
  - `401 Unauthorized` (authentification requise) et `403 Forbidden` (accès refusé même connecté) n'ont pas le même sens, et un code `500` peut révéler un dysfonctionnement serveur ou une erreur mal gérée.
  - Un cookie de session volé permet d'usurper l'identité de son propriétaire sans connaître son mot de passe.
- **Ce que j'ai fait** :
  - J'ai utilisé l'émulateur de la salle pour envoyer des requêtes `GET`, `POST`, `PUT` et `DELETE` avec paramètres d'URL et de *body* et observer les réponses.
  - J'ai ouvert les outils de développement du navigateur (onglet **Réseau**) pour observer une vraie requête et sa réponse (méthode, code de statut, en-têtes).
  - J'ai essayé `curl -v` sur un site pour voir la requête et la réponse en ligne de commande, et j'ai repéré `Set-Cookie` dans les en-têtes de réponse.

---

## 7. Advent of Cyber — Prep Track & Cold Boot

- **Ce que j'ai compris** :
  - **Matériel et *forensics* (*Cold Boot*)** : distinction entre composants d'un poste fixe (**CPU**, **GPU** de bureau, **RAM** volatile, stockage persistant **SSD** / **HDD**, carte mère, **PSU**, réseau/I/O) et pièces non pertinentes ou incompatibles, ainsi que l'impact de l'absence d'un composant (ex. sans **CPU**, aucune instruction ne s'exécute).
  - **Réputation de fichiers (*The Suspicious Chocolate.exe*)** : lecture d'un rapport multi-moteurs inspiré de **VirusTotal** et évaluation d'un exécutable suspect (`chocolate.exe`) trouvé sur une clé USB lorsqu'un moteur signale un cheval de Troie (`MalhareTrojan`) malgré de nombreux avis *Clean*.
  - **Ligne de commande Windows et Linux (*The CMD Conundrum* / *Linux Lore*)** : repérage des fichiers cachés et lecture de leur contenu depuis le terminal, en reliant les réflexes Windows (`cmd.exe`) et Linux (`/home/mcskidy`).
  - **Durcissement réseau, accès tiers, IA et logs HTTP** : dangers des identifiants par défaut (`admin`/`admin`) sur l'interface d'administration d'un routeur (`192.168.0.1`), contrôle des permissions d'applications tierces, fuite d'informations sensibles (URL interne, identifiants/mot de passe) via un assistant IA, et repérage d'une requête vers `/admin/panel` avec un `User-Agent` de type bot (`HopSecBot`) dans un journal d'accès HTTP.

| Contexte / Défi | Ce que j'en retiens | Commandes / Actions pratiquées |
| :--- | :--- | :--- |
| **`Cold Boot`** | Rôle du matériel et volatilité de la **RAM** vs persistance du stockage (**SSD** / **HDD**). | Assemblage des composants, test du démarrage et questionnaire *Evidence Viewer* |
| **`The Suspicious Chocolate.exe`** | Une détection de malware sur un binaire inconnu (clé USB) ne doit pas être ignorée. | Analyse du rapport type VirusTotal et qualification du fichier comme malveillant |
| **`The CMD Conundrum`** | `dir /a` affiche les éléments cachés sous Windows là où `dir` seul ne les montre pas. | `cd mystery_data`, `dir /a`, `type hidden_flag.txt` |
| **`Linux Lore`** | Sous Linux, les fichiers commençant par `.` sont cachés ; `ls -la` affiche aussi les permissions. | `cd /home/mcskidy/`, `ls -la`, `cat .secret_message` |
| **`WiFi Woes in Wareville`** | Les identifiants par défaut exposent l'interface de gestion d'un routeur. | Connexion à `http://192.168.0.1` (`admin`/`admin`) et changement de mot de passe |
| **`The App Trap`** | Le principe du moindre privilège s'applique aussi aux applications tierces connectées. | Audit des permissions et révocation de l'accès de l'application suspecte |
| **`The Chatbot Confession`** | Un chatbot peut exposer des URLs internes ou des identifiants si les accès/filtres sont insuffisants. | Revue des messages et sélection de ceux contenant des données sensibles |
| **`The Bunny's Browser Trail`** | Croiser chemin (`/admin/panel`), statut HTTP (`200`) et `User-Agent` aide à repérer des bots. | Sélection de la ligne `200 GET /admin/panel` avec `BunnyOS (HopSecBot)` |

- **Pourquoi c'est important** :
  - En investigation (*forensics*) et réponse à incident, la **RAM** et les fichiers cachés sont des sources d'indices clés qui échappent à un coup d'œil rapide dans l'interface graphique.
  - Les identifiants par défaut, les permissions tierces trop larges et les fuites via des outils connectés créent des points d'entrée fréquents, tandis que l'analyse des logs HTTP aide à détecter des comportements automatisés — tout en gardant à l'esprit qu'un `User-Agent` peut être forgé côté client.
- **Ce que j'ai fait** :
  - J'ai assemblé le poste dans *Cold Boot*, analysé le rapport de *chocolate.exe*, exploré les fichiers cachés sous Windows et Linux, durci l'accès d'un routeur simulé, révoqué une application tierce abusive, repéré des fuites dans un échange de chatbot et identifié un `User-Agent` suspect dans des logs HTTP.
