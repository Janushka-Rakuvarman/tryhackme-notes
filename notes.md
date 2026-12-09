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

**Notions à travailler :**
* Fonctionnement des échanges réseau (modèle OSI, TCP/IP).
* Adresses IP, MAC, résolution DNS et ports courants.

**Commandes de base :**

| Commande | À quoi ça sert | Exemple |
| :--- | :--- | :--- |
| `ping` | Vérifier si une machine répond sur le réseau | `ping <ip>` |
| `nslookup` | Trouver l'adresse IP derrière un nom de domaine | `nslookup <domaine>` |
