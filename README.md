# Score 10.0 — CTF CVSS

Un CTF d'**analyse de vulnérabilités** : pas de machine à pirater, l'arme c'est la lecture d'un vecteur CVSS. Dix défis calqués sur de vraies CVE du dernier Patch Tuesday (Windows, VMware vCenter, Juniper SSR, SharePoint, Oracle…), du décodage de vecteur au triage KEV / EPSS.

Thème : tu rejoins le « CERT-Vigie » pour une semaine de triage.

## Jouer

Ouvre `index.html` dans un navigateur, ou via GitHub Pages. Aucune dépendance, aucun serveur : tout est en HTML/CSS/JS, y compris un SHA-256 maison pour la validation des drapeaux (fonctionne même en `file://`). La progression est sauvegardée dans le navigateur. liens web du site  https://vbenji23.github.io/score-10-cvss-ctf/

## Ce qu'on travaille

- Lire et décomposer un vecteur **CVSS 3.1** (AV / AC / PR / UI / S / C / I / A)
- Calculer un score de base à la main (exploitabilité, impact, arrondi vers le haut)
- Construire un vecteur à partir d'une description d'avis
- Repérer une erreur de notation classique (AV:N vs AV:L)
- Comprendre la **portée changée** (S:C) et comment on atteint 10,0
- Prioriser avec **KEV** (CISA) et **EPSS**, pas seulement le CVSS
- Les nouveautés de **CVSS 4.0**

## Flags

Format `SCORE{...}`. Les 10 drapeaux ne sont pas stockés en clair : seuls leurs hachés figurent dans la page. Validation côté client.

## Avertissement

Entreprises, produits, URL et comptes sont **fictifs**. Les CVE citées sont publiques ; **aucune technique d'exploitation** n'est fournie — l'objet est le *scoring* et la *priorisation*, côté défense.

---

Projet d'entraînement — Benjamin Vincenti ([TryHackMe](https://tryhackme.com/p/bvincenti))
