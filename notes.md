# Notes d'apprentissage — TryHackMe

Ce fichier regroupe ce que je retiens et pratique au fil de mes labs sur TryHackMe.

---

## 1. Careers in Cyber

**Ce que j'en retiens :**
* La cybersécurité ne se limite pas au "hacking" : il y a des rôles très différents côté défense (analyste SOC, réponse à incident), côté attaque (pentester) et côté ingénierie/sécurité.
* Les deux approches se complètent : comprendre comment une attaque fonctionne aide directement à mieux protéger et surveiller un système.

---

## 2. Linux Fundamentals (Part 1)

**Ce que j'ai pratiqué :**
* Prise en main du terminal Ubuntu et déplacement dans l'arborescence de fichiers.
* Lecture de fichiers texte et recherche rapide d'informations précises dans un fichier de logs (`access.log`).

**Commandes retenues :**

| Commande | À quoi ça sert | Exemple testé |
| :--- | :--- | :--- |
| `ls` | Voir le contenu d'un ou plusieurs dossiers | `ls folder1 folder2 folder3 folder4` |
| `cd` | Changer de dossier | `cd /home/tryhackme` |
| `pwd` | Savoir dans quel dossier je me trouve | `pwd` |
| `cat` | Afficher le contenu d'un fichier | `cat folder1/passwords.txt` |
| `grep` | Chercher un mot précis dans un fichier | `grep "THM" access.log` |

---

## 3. Introductory Networking *(en cours)*

### What is Networking? (terminé)

**Ce que j'ai pratiqué et retenu :**
* Un réseau relie des appareils pour qu'ils communiquent, chacun étant identifié par une adresse **IP** (modifiable, découpée en 4 octets de `0` à `255` en IPv4) et une adresse **MAC** (identifiant matériel en hexadécimal sur l'interface réseau).
* **IP privée vs IP publique :** l'IP privée sert dans le réseau local (ex. `192.168.1.1`), tandis que l'IP publique identifie la connexion vers l'extérieur / Internet (ex. `8.8.8.8`).
* **MAC spoofing :** dans le labo de simulation Wi-Fi d'hôtel, remplacer l'adresse MAC de Bob par celle d'Alice a permis aux paquets de traverser le routeur — utile pour comprendre pourquoi un filtrage basé uniquement sur la MAC est fragile.
* **Ping et ICMP :** le protocole **ICMP** permet de tester la connectivité et le temps de réponse entre deux machines via des requêtes/réponses *echo*.

**Notions et commandes pratiquées :**

| Élément / Commande | À quoi ça sert | Exemple testé |
| :--- | :--- | :--- |
| Adresse IPv4 | Identifier un hôte sur un réseau (4 octets) | `192.168.1.1` / `8.8.8.8` |
| Adresse MAC | Identifier une carte réseau (6 paires hexadécimales) | `00:12:32:2F:33:39` |
| `ping` (ICMP) | Tester si une machine répond et mesurer la latence | `ping -c 4 8.8.8.8` |

### Prochaines notions à travailler *(Intro to LAN & suite)*
* Fonctionnement détaillé d'un réseau local (LAN), routeurs, commutateurs (*switches*) et résolution **DNS** (`nslookup <domaine>`).
* Modèle OSI, TCP/IP et ports courants.

# TryHackMe — Notes Réseau

## 1. Intro to LAN

### Topologies réseau (LAN)
* **Définition** : disposition / architecture physique ou logique d'un réseau local (ex. topologie en étoile / *Star Topology* autour d'un *switch* ou *hub*)[cite: 1].
* **Point unique de défaillance** : dans une topologie en étoile centrée sur un *switch*, tout le trafic passe par cet équipement central ; s'il tombe en panne, la communication locale s'interrompt[cite: 2, 3].

### Subnetting & adressage IPv4
* **Subnetting** : découpage d'un réseau en sous-réseaux plus petits pour améliorer l'efficacité, la sécurité (isolation des départements ou d'un réseau invité/public) et le contrôle[cite: 4, 8].
* **Masque de sous-réseau (*Subnet Mask*)** : suite de **32 bits** répartis en **4 octets**, chaque octet allant de **0 à 255**[cite: 6].
* **Rôles des adresses** :
  * **Network Address** : identifie le début du réseau (ex. `192.168.1.0`)[cite: 7].
  * **Host Address** : identifie un équipement précis sur le sous-réseau (ex. `192.168.1.100`)[cite: 7].
  * **Default Gateway** : adresse de la passerelle (souvent un routeur, ex. `.1` ou `.254`) vers laquelle part le trafic destiné à d'autres réseaux[cite: 5, 7].

### ARP (*Address Resolution Protocol*)
* **Rôle** : associe une adresse **IP** (identifiant logique) à une adresse **MAC** (identifiant physique gravé sur la carte réseau / NIC, pouvant être *spoofée*) sur un réseau local[cite: 10, 23].
* **Cache ARP** : table locale conservant les correspondances IP ↔ MAC déjà résolues[cite: 10].
* **Échange** :
  * **ARP Request** : message diffusé (*broadcast*, ex. vers `FF:FF:FF:FF:FF:FF`) pour demander quelle machine possède une IP donnée[cite: 10, 11].
  * **ARP Reply** : réponse de l'équipement concerné indiquant son adresse MAC[cite: 10].

### DHCP (*Dynamic Host Configuration Protocol*)
* **Rôle** : attribution automatique (ou manuelle) d'une configuration IP aux équipements d'un réseau[cite: 14].
* **Cycle DORA** :
  * **DHCP Discover** : recherche d'un serveur DHCP disponible sur le réseau[cite: 14].
  * **DHCP Offer** : proposition d'une adresse IP disponible par le serveur (ex. `192.168.1.10`)[cite: 14].
  * **DHCP Request** : confirmation par le client qu'il souhaite utiliser l'IP proposée[cite: 14].
  * **DHCP ACK** : validation finale par le serveur ; l'équipement peut utiliser l'adresse (ex. pour 24 heures)[cite: 14, 15].

---

## 2. Introductory Networking

### Modèle OSI (7 couches — de la couche 7 à la couche 1)
* **Couche 7 — Application** : fournit les options/interfaces réseau aux programmes et gère les protocoles applicatifs (ex. FTP)[cite: 21, 26].
* **Couche 6 — Présentation** : traduit/met les données dans un format standardisé et gère chiffrement, compression ou transformations[cite: 21, 22].
* **Couche 5 — Session** : établit, maintient et suit les sessions de communication entre hôtes (ex. distinguer plusieurs connexions/onglets)[cite: 22].
* **Couche 4 — Transport** : choisit le protocole de transport et découpe les données :
  * **TCP** : orienté connexion, fiable, avec contrôle/retransmission ; découpe en **segments** (adapté au chargement web ou transfert de fichiers)[cite: 22, 26].
  * **UDP** : sans connexion, privilégie la vitesse ; découpe en *datagrams* (adapté au flux vidéo en direct)[cite: 22, 26].
* **Couche 3 — Network** : gère l'**adressage logique** (ex. IPv4) et détermine la route vers la destination[cite: 22, 23].
* **Couche 2 — Data Link** : gère l'**adressage physique** (adresse MAC), la mise en forme pour la transmission et le contrôle d'intégrité à la réception[cite: 23].
* **Couche 1 — Physical** : gère le matériel et la conversion des bits en signaux (impulsions électriques, etc.) pour l'émission et la réception[cite: 23].

### Suite de la room (à compléter au fil des tâches)
* **Encapsulation**
* **Modèle TCP/IP**[cite: 20]
* **Outils réseau** : `Ping`, `Traceroute`, `WHOIS`, `Dig`[cite: 20]
