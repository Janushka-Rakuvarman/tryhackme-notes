# Notes d'apprentissage — TryHackMe

Ce fichier regroupe ce que je retiens et pratique au fil de mes labs sur TryHackMe pour mon portfolio cybersécurité.

---

## 1. Careers in Cyber

* **Diversité des métiers** : la cybersécurité ne se limite pas au *hacking* : il existe des rôles côté défense (analyste SOC, réponse à incident), côté attaque (pentester, *red team*) et côté ingénierie/sécurité.
* **Complémentarité attaque / défense** : comprendre comment une attaque fonctionne aide directement à mieux surveiller, durcir et protéger un système.

---

## 2. Linux Fundamentals (Part 1)

* **Navigation et fichiers** : prise en main du terminal Ubuntu et déplacement dans l'arborescence.
* **Analyse de logs** : lecture de fichiers texte et recherche rapide d'informations précises (ex. `access.log`).

| Commande | Utilité | Exemple testé |
| :--- | :--- | :--- |
| `ls` | Voir le contenu d'un ou plusieurs dossiers | `ls folder1 folder2 folder3 folder4` |
| `cd` | Changer de dossier | `cd /home/tryhackme` |
| `pwd` | Afficher le chemin du dossier courant | `pwd` |
| `cat` | Afficher le contenu d'un fichier | `cat folder1/passwords.txt` |
| `grep` | Chercher un motif ou mot précis dans un fichier | `grep "THM" access.log` |

---

## 3. Intro to LAN

### Topologies réseau (LAN)
* **Définition** : disposition physique ou logique d'un réseau local (ex. topologie en étoile / *Star Topology* autour d'un *switch* ou *hub*).
* **Point unique de défaillance (*SPOF*)** : dans une étoile centrée sur un *switch*, tout le trafic local transite par cet équipement ; une panne du *switch* interrompt la communication locale.

### Subnetting et adressage IPv4
* **Subnetting** : découpage d'un réseau en sous-réseaux plus petits pour améliorer l'efficacité, le contrôle et l'isolation (ex. séparer des départements ou un réseau invité).
* **Masque de sous-réseau (*Subnet Mask*)** : suite de **32 bits** répartis en **4 octets** (chaque octet de `0` à `255`).
* **Adresses clés** :
  * **Network Address** : identifie le début du sous-réseau (ex. `192.168.1.0`).
  * **Host Address** : identifie un équipement précis sur le réseau (ex. `192.168.1.100`).
  * **Default Gateway** : passerelle (souvent un routeur, ex. `.1` ou `.254`) vers laquelle part le trafic destiné à d'autres réseaux.
* **IP privée vs IP publique** : l'IP privée identifie une machine dans un réseau local (ex. `192.168.1.1`), tandis que l'IP publique identifie la connexion vers l'extérieur / Internet (ex. `8.8.8.8`).

### ARP (*Address Resolution Protocol*)
* **Rôle** : associer une adresse **IP** (logique) à une adresse **MAC** (identifiant matériel sur la carte réseau / NIC, pouvant être *spoofée*) sur un réseau local.
* **MAC spoofing** : usurpation d'adresse MAC (ex. remplacer celle d'un hôte par une autre sur un réseau filtré) — illustre pourquoi le filtrage basé uniquement sur la MAC est contournable.
* **Cache ARP** : table locale conservant les correspondances IP ↔ MAC déjà résolues.
* **Échange Request / Reply** :
  * **ARP Request** : diffusion (*broadcast*, ex. vers `FF:FF:FF:FF:FF:FF`) pour demander quelle machine détient une IP donnée.
  * **ARP Reply** : réponse de l'hôte concerné fournissant son adresse MAC.

### DHCP (*Dynamic Host Configuration Protocol*)
* **Rôle** : attribuer automatiquement (ou manuellement) la configuration IP aux machines d'un réseau.
* **Cycle DORA** :
  1. **Discover** : recherche d'un serveur DHCP sur le réseau.
  2. **Offer** : proposition d'une adresse IP disponible par le serveur.
  3. **Request** : demande formelle du client pour utiliser l'adresse proposée.
  4. **ACK** : validation finale par le serveur avec durée de bail (*lease*, ex. 24 heures).

---

## 4. Introductory Networking

### Modèle OSI (7 couches — de haut en bas)
* **7 — Application** : interface réseau pour les applications et protocoles applicatifs (ex. FTP).
* **6 — Présentation** : formatage standardisé, chiffrement, compression ou transformation des données.
* **5 — Session** : établissement, maintien et suivi des sessions de communication entre machines.
* **4 — Transport** : choix du protocole et découpage des données :
  * **TCP** : orienté connexion, fiable, avec contrôle et retransmission ; découpe en **segments** (transfert de fichiers, web).
  * **UDP** : sans connexion, privilégie la vitesse ; découpe en **datagrams** (streaming vidéo en direct).
* **3 — Network** : **adressage logique** (ex. IPv4) et choix de la route vers la destination.
* **2 — Data Link** : **adressage physique** (adresse MAC), mise en forme pour la transmission et contrôle d'intégrité à la réception.
* **1 — Physical** : support matériel et conversion des bits en signaux (impulsions électriques, etc.).

### Encapsulation et dé-encapsulation
* **Encapsulation** : à la descente dans les couches, chaque couche ajoute un en-tête (*header*) avec ses informations de contrôle ; la couche **Data Link** (couche 2) est la **seule** à ajouter aussi une fin de trame (*trailer*) pour vérifier l'intégrité des données.
* **Dé-encapsulation** : processus inverse à la réception (de la couche 1 vers la couche 7), en retirant les informations ajoutées à chaque étape.

| Couche OSI | Unité de données (*PDU*) |
| :--- | :--- |
| Couches 7, 6, 5 | *Data* |
| Couche 4 (Transport) | *Segments* (TCP) / *Datagrams* (UDP) |
| Couche 3 (Network) | *Packets* |
| Couche 2 (Data Link) | *Frames* |
| Couche 1 (Physical) | *Bits* |

### Modèle TCP/IP et TCP Three-Way Handshake
* **Modèle TCP/IP (4 couches — RFC1122)** : introduit avant le modèle OSI (1982, DoD américain) et utilisé en pratique :
  * **Application** ↔ OSI *Application*, *Presentation*, *Session*
  * **Transport** ↔ OSI *Transport*
  * **Internet** ↔ OSI *Network*
  * **Network Interface** ↔ OSI *Data Link*, *Physical*
* **Three-Way Handshake (TCP)** : établissement d'une connexion fiable (*connection-based*) en 3 étapes :
  1. **SYN** (*synchronise*) : le client initie la connexion.
  2. **SYN/ACK** : le serveur répond en synchronisant et en accusant réception.
  3. **ACK** (*acknowledgement*) : le client confirme l'établissement de la connexion.

### Outils réseau et DNS

| Outil / Notion | Rôle et points clés | Commandes / Exemples |
| :--- | :--- | :--- |
| **`ping`** | Teste la connectivité et la latence via **ICMP** (couche *Network* / *Internet*) ; révèle l'IP associée à un domaine. `-i` : intervalle ; `-4` : IPv4 ; `-v` : *verbose*. | `ping bbc.co.uk`<br>`ping -c 4 8.8.8.8` |
| **`traceroute`** | Trace le chemin (*hops*) jusqu'à la cible. Par défaut **ICMP** (couche *Internet* TCP/IP) sous Windows (`tracert`) et **UDP** sous Unix/Linux. `-i` : interface ; `-T` : requêtes **TCP SYN**. | `traceroute tryhackme.com` |
| **`whois`** | Interroge les informations d'enregistrement d'un domaine (*registrar*, dates, serveurs de noms, infos titulaire selon région) ; utile en reconnaissance / OSINT. | `whois facebook.com`<br>`whois microsoft.com` |
| **DNS & `dig`** | Résolution nom de domaine → IP. Ordre local : fichier **`hosts`** puis cache DNS local. Hiérarchie : serveur **récursif** → serveurs **racine** (*root*) → serveurs **TLD** (`.com`, `.co.uk`) → serveurs **autoritaires** (*authoritative*). `dig` interroge un serveur DNS et affiche le **TTL** (en secondes, ex. `86400` s pour 24 h). | `dig google.com @1.1.1.1` |
