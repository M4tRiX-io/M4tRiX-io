<p align="center">
  <img src="./banner.svg" alt="Maxime Robbe, M4tRiX_" width="100%" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=JetBrains+Mono&size=20&duration=2800&pause=900&color=38BDF8&center=true&vCenter=true&width=660&lines=Flutter+Desktop+%26+Mobile+%2B+API+REST+%2B+SQL;Cybers%C3%A9curit%C3%A9+offensive%2Fd%C3%A9fensive+%26+analyse+syst%C3%A8me;Jeux+Roblox+(Luau)+et+jeux+web+HTML%2FJS;Observer%2C+diagnostiquer%2C+comprendre+avant+de+modifier" alt="Flutter, API REST, SQL, Cybersécurité, IA locale" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/maxime-robbe/"><img src="https://img.shields.io/badge/LinkedIn-Maxime_Robbe-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:matrixrobbe@gmail.com"><img src="https://img.shields.io/badge/Email-Me_contacter-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <img src="https://komarev.com/ghpvc/?username=M4tRiX-io&style=for-the-badge&color=1e3a8a&label=VISITES" alt="Compteur de visites" />
</p>

---

## `whoami`

```yaml
nom: Maxime Robbe
pseudo: M4tRiX_ (M4tRiX-io)
formation: BTS SIO option SLAM — Lycée Fénelon Notre-Dame (La Rochelle)
domaines: [applications desktop & mobile, web, API REST, bases de données, cybersécurité, jeux]
terrain_de_jeu: [Roblox, jeux HTML/JS, labo cyber local, Docker, Debian, Python, IA locale]
methode: observer, tester, lire les logs, puis modifier
```

Je conçois des applications métier de bout en bout : **modélisation** (Merise, UML), **base de données**, **API documentée**, puis **interface desktop, mobile ou web** pensée pour être fiable et utilisable sur le terrain. En parallèle, j'explore le fonctionnement bas niveau des systèmes pour mieux sécuriser mes développements.

---

## Projets mis en avant

### [TT Tournoi Manager (`flutter-tt-manager`)](https://github.com/M4tRiX-io/flutter-tt-manager)
Application desktop **Flutter / Dart** 100 % hors ligne reposant sur **SQLite** pour piloter des tournois de tennis de table de A à Z : classement initial, répartition en poules selon la règle du serpent, calcul automatique des scores par manches, tableau intégral sans élimination et export PDF.

`Flutter Desktop` `Dart` `SQLite` `Offline-First` `Architecture Domaine`

### École Indirecte — Projet fil rouge
Suite logicielle complète de gestion scolaire combinant une application mobile **Flutter / Dart** pour les étudiants et un portail d'administration web propulsé par un backend **PHP / JavaScript** sur **MariaDB**.

```mermaid
flowchart LR
    A["Application mobile<br/>Flutter / Dart"] --> C["Backend<br/>PHP / JavaScript"]
    B["Portail web"] --> C
    C --> D[("MariaDB")]
```

### Laboratoire Cybersécurité & Preuves de Concept (PoC)
Ensemble de projets dédiés à la compréhension des mécanismes d'attaque et de défense en environnement isolé :
* **Analyse d'un Keylogger (PoC) :** Étude du fonctionnement de l'interception des événements clavier au niveau système (`hooks` OS) afin de comprendre comment opèrent les logiciels espions et comment les détecter/bloquer.
* **Démo d’injection SQL :** Reproduction d'une faille SQLi suivie de sa remédiation par **requêtes préparées** avec **Flask** et **SQLite**, accompagnée d'une interface pédagogique interactive.

`Cybersécurité` `OWASP A05:2025` `Python` `Hooks Système` `Analyse Défensive`

### Développement de jeux
* **Roblox Studio (Luau) :** Conception de systèmes de jeu, gestion des mécaniques client/serveur et prototypage de gameplay.
* **Jeux Web (HTML5 / JS) :** Développement de mini-jeux légers directement jouables dans le navigateur sans dépendances lourdes.

---

## Approche technique & Qualité

Au-delà du code fonctionnel, j'accorde une importance particulière à la **maintenabilité** et à la **fiabilité** de mes projets :
* **Séparation des responsabilités :** Découplage entre l'interface utilisateur, la logique métier (testable unitairement) et la persistance des données.
* **Sécurité dès la conception (*Security by Design*) :** Validation stricte des entrées, requêtes paramétrées systématiques et gestion propre des droits.
* **Documentation & Modélisation :** Rédaction de cahiers des charges, diagrammes UML / Merise et spécifications d'API avant d'écrire la première ligne de code.

---

## Stack technique

**Langages**

<img src="https://skillicons.dev/icons?i=cs,py,php,js,dart,html,lua&theme=dark" alt="C#, Python, PHP, JavaScript, Dart, HTML, Lua / Luau" />

`Luau (Roblox)` `SQL / T-SQL`

**Desktop, Mobile, Web & API**

<img src="https://skillicons.dev/icons?i=flutter,nodejs,express,symfony&theme=dark" alt="Flutter, Node.js, Express, Symfony" />

`Flutter Desktop` `API REST` `Swagger / OpenAPI` `Offline-First`

**Bases de données & Modélisation**

<img src="https://img.shields.io/badge/MariaDB-003545?style=for-the-badge&logo=mariadb&logoColor=white" alt="MariaDB" /> <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" /> <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite" /> <img src="https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white" alt="SQL Server" />

`Merise` `UML`

**Systèmes, Réseau & Outils**

<img src="https://skillicons.dev/icons?i=docker,linux,debian,windows,git,github&theme=dark" alt="Docker, Linux, Debian, Windows, Git, GitHub" />

---

## Laboratoire personnel

* **Intelligence artificielle locale :** Déploiement et test de modèles de langage en local avec Ollama et LM Studio pour l'assistance au développement et l'automatisation.
* **Réseau & Supervision :** Création d'un scanner de ports TCP multi-threadé en Python, découverte ARP locale et supervision d'équipements via SNMP.
* **Infrastructure & Conteneurisation :** Déploiement d'environnements isolés sous Docker et machines virtuelles Debian pour les tests système, réseau et sécurité.
* **Rétro-ingénierie ludique :** Analyse de structures de fichiers de jeux locaux afin de comprendre la sérialisation et le stockage des données.
* **Outils métier :** Développement de gestionnaires d'inventaire, formulaires hors ligne synchronisables et scripts automatisés de sauvegarde SQL.

---

## Activité GitHub

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=M4tRiX-io&theme=tokyonight" alt="Résumé du profil GitHub" />
</p>
<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=M4tRiX-io&theme=tokyonight" alt="Statistiques GitHub" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=M4tRiX-io&theme=tokyonight" alt="Langages par dépôt" />
</p>

---

## Hors du clavier

Passionné par la **mécanique automobile** (diagnostic, entretien, optimisation moteur/châssis) et le **simracing** sur la Nürburgring Nordschleife. C'est exactement la même approche rigoureuse qu'en développement : mesurer, diagnostiquer la cause réelle et régler avec précision.
