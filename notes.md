# Notes d'apprentissage — TryHackMe

Mon carnet de bord : ce que j'apprends et ce que je pratique au fil de mes labs TryHackMe, pour construire mon portfolio cybersécurité.

**Profil TryHackMe** : [Janushka Rakuvarman](https://tryhackme.com/p/rakuvarmanjanu)

> **Salles terminées (mise à jour : 10 décembre 2026)** : Careers in Cyber, Linux Fundamentals (Part 1), Intro to LAN, Introductory Networking, DNS in Detail, HTTP in Detail, Offensive Security Intro, Defensive Security Intro, Advent of Cyber — Prep Track, Cold Boot.

## Sommaire

1. [Careers in Cyber](#1-careers-in-cyber)
2. [Linux Fundamentals (Part 1)](#2-linux-fundamentals-part-1)
3. [Intro to LAN](#3-intro-to-lan)
4. [Introductory Networking](#4-introductory-networking)
5. [DNS in Detail](#5-dns-in-detail)
6. [HTTP in Detail](#6-http-in-detail)
7. [Offensive Security Intro](#7-offensive-security-intro)
8. [Defensive Security Intro](#8-defensive-security-intro)
9. [Advent of Cyber — Prep Track & Cold Boot](#9-advent-of-cyber--prep-track--cold-boot)
10. [Prochaines étapes](#10-prochaines-étapes)

---

## 1. Careers in Cyber

Salle : [Careers in Cyber](https://tryhackme.com/room/careersincyber)

- **Ce que j'ai compris** : la cybersécurité ne se résume pas au *hacking*. Elle réunit des rôles côté défense (analyste SOC, réponse à incident), côté attaque (pentester, *red team*) et côté ingénierie.
- **Pourquoi c'est important** : comprendre comment une attaque fonctionne aide à mieux surveiller, durcir et protéger un système.
- **Ce que j'en retire** : cette salle m'a aidée à repérer les métiers qui m'attirent, côté défense comme côté attaque.

---

## 2. Linux Fundamentals (Part 1)

Salle : [Linux Fundamentals Part 1](https://tryhackme.com/room/linuxfundamentalspart1)

| Commande | À quoi ça sert | Exemple testé |
| :--- | :--- | :--- |
| `ls` | Voir le contenu d'un dossier | `ls folder1 folder2` |
| `cd` | Changer de dossier | `cd /home/tryhackme` |
| `pwd` | Afficher le dossier courant | `pwd` |
| `cat` | Afficher le contenu d'un fichier | `cat folder1/passwords.txt` |
| `grep` | Chercher un motif dans un fichier | `grep "THM" access.log` |

- **Pourquoi c'est important** : `grep` permet de retrouver très vite une information précise dans de gros fichiers de logs, un réflexe de base pour un analyste SOC.
- **Ce que j'ai fait** : je me suis déplacée dans le système de fichiers, j'ai lu des fichiers texte et cherché un motif dans un fichier de logs.
- **Ce que j'ai trouvé difficile** : retenir toutes les options de `grep`, que j'ai dû relire plusieurs fois.
- **Pour m'entraîner** : créer un petit `access.log` factice et le filtrer avec `grep` (`-i` pour ignorer la casse, `-c` pour compter les lignes).

---

## 3. Intro to LAN

Salle : [Intro to LAN](https://tryhackme.com/room/introtolan)

- **Topologie en étoile** : le réseau est organisé autour d'un *switch*. S'il tombe en panne, la communication locale s'arrête (point unique de défaillance).
- **Subnetting** : découper un réseau en sous-réseaux pour gagner en efficacité, en contrôle et en isolation. Un masque de sous-réseau fait 32 bits (4 octets de `0` à `255`).
- **Adresses clés** : *network address* (début du sous-réseau), *host address* (un équipement) et *default gateway* (sortie vers les autres réseaux).
- **ARP** : relie une adresse IP à une adresse MAC. Une *ARP Request* est envoyée en *broadcast*, la machine concernée répond avec son adresse MAC, et le résultat est gardé dans le cache ARP.
- **DHCP** : attribue automatiquement la configuration IP. Cycle **DORA** : *Discover*, *Offer*, *Request*, *ACK*.
- **Pourquoi c'est important** : le *MAC spoofing* montre qu'un filtrage basé uniquement sur la MAC peut être contourné, et une mauvaise segmentation facilite les mouvements latéraux d'un attaquant.

---

## 4. Introductory Networking

Salle : [Introductory Networking](https://tryhackme.com/room/introductorynetworking)

| Couche OSI | Rôle | À retenir |
| :--- | :--- | :--- |
| **7 — Application** | Interface réseau des applications | ex. FTP |
| **6 — Présentation** | Formatage, chiffrement, compression | |
| **5 — Session** | Ouverture et maintien des sessions | |
| **4 — Transport** | Choix du protocole et découpage | **TCP** (fiable) et **UDP** (rapide) |
| **3 — Network** | Adressage logique et routage | IP, *packets* |
| **2 — Data Link** | Adressage physique | MAC, *frames* |
| **1 — Physical** | Signaux sur le support | *Bits* |

- **Encapsulation** : en descendant dans les couches, chacune ajoute son en-tête. La dé-encapsulation fait le chemin inverse à la réception.
- **TCP/IP** : modèle à 4 couches qui regroupe plusieurs couches OSI. **Three-Way Handshake** : SYN, SYN/ACK, ACK.

| Outil | Ce que j'en retiens |
| :--- | :--- |
| `ping` | Teste la connectivité et la latence via ICMP |
| `traceroute` | Montre le chemin (*hops*) jusqu'à la cible |
| `whois` | Donne les infos d'enregistrement d'un domaine (utile en OSINT) |
| `dig` | Interroge un serveur DNS (enregistrements, TTL) |

- **Pourquoi c'est important** : comprendre l'encapsulation et le *handshake* permet de diagnostiquer une panne réseau ou de repérer un comportement inhabituel.
- **Ce que j'ai fait** : j'ai utilisé `ping`, `traceroute`, `whois` et `dig` pour observer les routes, les informations de domaine et les réponses DNS.

---

## 5. DNS in Detail

Salle : [DNS in Detail](https://tryhackme.com/room/dnsindetail)

- **Hiérarchie** : racine (`.`) → TLD (`.com`, `.fr`) → *second-level domain* → *subdomain*.
- **Règles de nommage** : 63 caractères maximum par label, 253 au total ; lettres, chiffres et `-` (pas au début ni à la fin).

| Type | Rôle |
| :--- | :--- |
| **`A`** / **`AAAA`** | Domaine → adresse IPv4 / IPv6 |
| **`CNAME`** | Alias vers un autre nom de domaine |
| **`MX`** | Serveurs mail du domaine, avec priorité |
| **`TXT`** | Texte libre (vérification de domaine, SPF, DMARC) |

- **Résolution** : cache local → serveur récursif → *root server* → serveur du TLD → serveur autoritaire. Le **TTL** donne la durée en secondes pendant laquelle un enregistrement reste en cache.
- **Pourquoi c'est important** : les enregistrements DNS publics (`MX`, `TXT`, `CNAME`, sous-domaines) révèlent des informations sur l'infrastructure d'une organisation, une source classique de reconnaissance (OSINT).
- **Ce que j'ai fait** : j'ai interrogé plusieurs types d'enregistrements avec `nslookup` et étudié le rôle du TTL.

---

## 6. HTTP in Detail

Salle : [HTTP in Detail](https://tryhackme.com/room/httpindetail)

- **HTTP / HTTPS** : échange de ressources web entre un client et un serveur ; HTTPS ajoute le chiffrement via TLS.
- **URL** : `scheme://user:password@host:port/path?query#fragment`.
- **Requête** : méthode + chemin + version, puis *headers*, ligne vide et *body* optionnel. **Réponse** : version + code de statut, *headers*, ligne vide et *body*.

| Méthode | Rôle |
| :--- | :--- |
| **`GET`** | Récupérer une ressource |
| **`POST`** | Envoyer des données pour créer une ressource |
| **`PUT`** | Mettre à jour une ressource |
| **`DELETE`** | Supprimer une ressource |

| Codes | Signification |
| :--- | :--- |
| **`2xx`** | Succès (`200` OK, `201` Created) |
| **`3xx`** | Redirection (`301` permanente, `302` temporaire) |
| **`4xx`** | Erreur client (`400`, `401` Unauthorized, `403` Forbidden, `404`, `405`) |
| **`5xx`** | Erreur serveur (`500`, `503`) |

- **Sessions** : HTTP est *stateless*. Le serveur envoie un identifiant de session via `Set-Cookie`, et le navigateur le renvoie dans `Cookie` à chaque requête.
- **Pourquoi c'est important** :
  - Des identifiants dans l'URL peuvent finir dans l'historique du navigateur et dans les logs des serveurs.
  - `401` demande de s'authentifier, `403` refuse même si on est connecté.
  - Un cookie de session volé permet de se faire passer pour son propriétaire sans connaître son mot de passe.
- **Ce que j'ai fait** : j'ai envoyé des requêtes `GET`, `POST`, `PUT` et `DELETE` depuis l'émulateur de la salle, puis j'ai observé une vraie requête dans l'onglet **Réseau** des outils de développement du navigateur.

---

## 7. Offensive Security Intro

Salle : [Offensive Security Intro](https://tryhackme.com/room/offensivesecurityintro)

- **Ce que j'ai compris** : la sécurité offensive consiste à tester un système de manière autorisée pour trouver ses faiblesses avant un vrai attaquant. Elle suit une démarche : définir le périmètre, collecter des informations, repérer ce qui est exposé, puis proposer des corrections.
- **Pourquoi c'est important** : penser comme un attaquant aide à anticiper les failles courantes (mauvaises configurations, identifiants faibles, services exposés). Ces tests ne sont légitimes que dans un cadre autorisé.

---

## 8. Defensive Security Intro

Salle : [Defensive Security Intro](https://tryhackme.com/room/defensivesecurityintro)

- **Ce que j'ai compris** : la sécurité défensive (*blue team*) cherche à prévenir les intrusions, détecter les activités anormales, contenir les incidents et rétablir le fonctionnement normal. Elle s'appuie sur le durcissement des systèmes, le moindre privilège, la surveillance des journaux et la réponse à incident.
- **Pourquoi c'est important** : une compromission reste toujours possible, donc une détection rapide et une procédure de réponse claire limitent l'impact. Les logs sont essentiels pour distinguer un usage normal d'un comportement malveillant.

---

## 9. Advent of Cyber — Prep Track & Cold Boot

Parcours de préparation : défis courts, chacun centré sur un réflexe de sécurité.

| Défi | Ce que j'en retiens |
| :--- | :--- |
| **Cold Boot** | Rôle des composants d'un poste ; la **RAM** est volatile, le stockage (**SSD** / **HDD**) est persistant. Sans **CPU**, aucune instruction ne s'exécute. |
| **The Suspicious Chocolate.exe** | Une détection de malware sur un exécutable inconnu ne doit pas être ignorée, même si d'autres moteurs d'analyse disent « clean ». |
| **The CMD Conundrum** | Sous Windows, `dir /a` affiche les éléments cachés que `dir` seul ne montre pas. |
| **Linux Lore** | Sous Linux, les fichiers qui commencent par `.` sont cachés ; `ls -la` les affiche avec les permissions. |
| **WiFi Woes in Wareville** | Les identifiants par défaut sur l'interface d'un routeur sont un risque : il faut les changer. |
| **The App Trap** | Le moindre privilège s'applique aussi aux applications tierces connectées. |
| **The Chatbot Confession** | Un assistant IA peut laisser fuiter des informations sensibles si les accès et les filtres sont insuffisants. |
| **The Bunny's Browser Trail** | Dans des logs HTTP, croiser chemin, code de statut et `User-Agent` aide à repérer un comportement automatisé. |

- **Pourquoi c'est important** : en investigation, la RAM et les fichiers cachés sont des sources d'indices qu'un coup d'œil rapide ne montre pas. Un `User-Agent` peut être forgé côté client : c'est un indice, pas une preuve.
- **Ce que j'ai fait** : j'ai assemblé un poste, analysé un rapport de réputation de fichier, cherché des fichiers cachés sous Windows et Linux, durci l'accès d'un routeur simulé, audité les permissions d'une application tierce, relu un échange avec un chatbot et analysé un journal d'accès HTTP.

---

## 10. Prochaines étapes

- Continuer le parcours **Pre Security** et les défis d'**Advent of Cyber**.
- M'entraîner avec `grep` sur un fichier `access.log` créé par mes soins.
- Approfondir les réseaux et la lecture de journaux.
- Compléter ces notes à chaque nouvelle salle terminée.

