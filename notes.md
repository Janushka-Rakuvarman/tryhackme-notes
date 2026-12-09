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
