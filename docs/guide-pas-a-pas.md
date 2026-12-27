# Guide pas à pas : déployer le portfolio de Git vers FTP

Ce guide explique tout depuis le début, pour refaire l'exercice seul. Il suppose seulement un Mac, GitHub Desktop installé et le compte GitHub `n7rpvygk44-gif`.

**Durée :** 20 minutes la première fois, 1 minute ensuite.

---

## 0. Comprendre ce qu'on fait (2 minutes de lecture)

L'exercice demande un script Python qui :

1. **récupère** la dernière version du portfolio depuis Git ;
2. **se connecte** au serveur FTP ;
3. **envoie** les fichiers sur le serveur.

Le vocabulaire utile :

| Mot | Ce que ça veut dire ici |
|---|---|
| **Git** | Logiciel qui garde l'historique de toutes les versions des fichiers du site. |
| **Dépôt** (repository) | Un dossier suivi par Git. Il existe en deux exemplaires : un sur GitHub (en ligne), un sur le Mac (copie locale). |
| **Commit** | Une version enregistrée du dépôt, avec un identifiant comme `4ffbf13`. |
| **Branche** | Une ligne de versions. `main` est la version officielle ; les autres branches servent à essayer des changements. |
| **Clone / Pull** | *Clone* : télécharger le dépôt la première fois. *Pull* : récupérer les nouveautés ensuite. |
| **FTP** | Protocole qui sert à déposer des fichiers sur un serveur web. |
| **FTPS** | FTP chiffré par TLS : le mot de passe et les fichiers ne circulent pas en clair. Le script l'utilise. |
| **Script** | Un programme qu'on lance dans le Terminal pour automatiser des actions qu'on ferait à la main (ici, à la place de FileZilla). |

Le trajet des fichiers :

```
GitHub (portfolio-dashboard, branche main)
        │  git clone / git pull          ← étape 1 du script
        ▼
Mac : ~/Desktop/Académie/Portefolio/portfolio-dashboard
        │  git diff : quoi de neuf ?     ← étape 2 (partie facultative)
        ▼
deployer.py ──FTPS──► Infomaniak : /portfolio   ← étapes 3 et 4
```

Il y a donc **deux dépôts** à ne pas confondre :

- `portfolio-dashboard` : le **site** (ce qu'on envoie) ;
- `deploiement-ftp` : le **script** (l'outil qui envoie).

---

## 1. Récupérer le script sur le Mac (une seule fois)

1. Ouvre **GitHub Desktop**.
2. Menu **File › Clone Repository…**
3. Onglet **GitHub.com**, choisis `n7rpvygk44-gif/deploiement-ftp`.
4. **Local Path** : `/Users/<ton nom>/Desktop/Académie/Portefolio/deploiement-ftp`.
5. Clique sur **Clone**.

Tu as maintenant le dossier `Desktop/Académie/Portefolio/deploiement-ftp` avec `deployer.py`, `config.exemple.ini`, `README.md` et ce guide.

---

## 2. Mettre la copie du portfolio sur `main` (à chaque fois)

Le script envoie la branche `main`, la version officielle. Si ta copie locale est sur une autre branche, il s'arrête (c'est l'erreur que tu as eue avec `claude/project-thread-d7tlgx`).

1. Dans GitHub Desktop, en haut à gauche, **Current Repository** : choisis `portfolio-dashboard`.
2. **Current Branch** : choisis `main`.
3. Clique sur **Fetch origin**. Si le bouton devient **Pull origin**, clique dessus. S'il reste sur *Fetch*, ta copie est déjà à jour.
4. Vérifie que la colonne **Changes** à gauche est vide (0 changed files). Sinon, fais un commit ou clic droit › *Discard changes*.

> Le script fait lui-même le `git pull`, mais il refuse de travailler sur une mauvaise branche ou avec des modifications non enregistrées, pour ne jamais envoyer un mélange.

---

## 3. Ouvrir le Terminal au bon endroit

Le Terminal est l'application où l'on tape des commandes (Launchpad › Autres › Terminal, ou Cmd + Espace puis « Terminal »).

À l'ouverture, tu es dans ton **dossier personnel**, noté `~` (par exemple `/Users/olivier`). Le script n'y est pas : c'est pour ça que `python3 deployer.py` affichait `can't open file` la première fois.

Les trois commandes de base :

```bash
pwd                                              # « où suis-je ? » : affiche le dossier actuel
ls                                               # liste les fichiers du dossier actuel
cd ~/Desktop/Académie/Portefolio/deploiement-ftp   # « change directory » : va dans le dossier du script
```

Après le `cd`, l'invite affiche `deploiement-ftp %` et `ls` doit montrer `deployer.py`. Si ce n'est pas le cas, ne va pas plus loin : vérifie le chemin du clone (étape 1).

> Astuce : tape `cd ` (avec l'espace), puis glisse le dossier depuis le Finder dans la fenêtre du Terminal ; le chemin s'écrit tout seul. Appuie ensuite sur Entrée.

---

## 4. Créer la configuration (une seule fois)

```bash
cp config.exemple.ini config.ini   # copie le modèle sous le nom config.ini
open -e config.ini                 # l'ouvre dans TextEdit pour le relire
```

Le modèle est déjà rempli pour Infomaniak. Vérifie seulement :

```ini
[git]
depot = https://github.com/n7rpvygk44-gif/portfolio-dashboard.git
branche = main
dossier_local = ~/Desktop/Académie/Portefolio/portfolio-dashboard

[ftp]
hote = jv581s.ftp.infomaniak.com
utilisateur = jv581s_olivier_
mot_de_passe =              ← laisse vide : il sera demandé
dossier_distant = /portfolio
chiffrement = oui
```

Pourquoi deux fichiers ? `config.exemple.ini` est publié sur GitHub (il ne contient aucun secret). `config.ini` est **ta** configuration : le fichier `.gitignore` empêche Git de le publier, donc même si tu y mets un jour ton mot de passe, il ne partira jamais sur GitHub.

---

## 5. Faire un essai (recommandé à chaque fois)

```bash
python3 deployer.py --essai
```

- `python3` : lance l'interpréteur Python ;
- `deployer.py` : le script à exécuter ;
- `--essai` : une **option** qui dit au script de tout préparer, de se connecter, mais de ne **rien envoyer**.

Quand il demande `Mot de passe FTP de jv581s_olivier_ :`, tape le mot de passe FTP d'Infomaniak puis Entrée. **Rien ne s'affiche pendant la frappe, c'est normal** (c'est la même chose que `sudo`).

Voici le résultat de ton essai du 16/11/2026 :

![Résultat de python3 deployer.py --essai sur Infomaniak](captures/essai-infomaniak.png)

*Image reconstituée à partir du texte copié du Terminal. Pour une vraie capture, utilise Cmd + Maj + 4, puis Espace, puis clique sur la fenêtre du Terminal ; l'image arrive sur le Bureau.*

### Lire le résultat ligne par ligne

| Ce qui s'affiche | Ce que ça veut dire |
|---|---|
| `1. Récupération du portfolio depuis Git` puis `Version obtenue : xxxxxxx « … »` | Le script a fait `git pull` et indique le commit qu'il va déployer. |
| `2. Recherche des fichiers à envoyer` puis `Déploiement complet` | Premier déploiement : il n'y a pas encore de « dernier commit envoyé », donc tous les fichiers sont pris. Les fois suivantes, tu verras seulement les fichiers modifiés, avec une lettre : **A** ajouté, **M** modifié, **D** supprimé. |
| `Connexion chiffrée (FTPS) à jv581s.ftp.infomaniak.com...` | Le script ouvre la connexion et active le chiffrement TLS. |
| `Connecté. Message du serveur : 220 … FTP server ready` | Le serveur a accepté l'identifiant et le mot de passe. **220** est le code FTP « prêt ». |
| `enverrait : public/index.php` | En mode essai : ce fichier serait envoyé. |
| `protégé, laissé tel quel : data/kb.json` | Ce fichier existe déjà sur le serveur et contient le contenu modifié depuis `/admin` : le script ne l'écrase pas. |
| `Bilan de l'essai : 76 à envoyer, 0 à supprimer, 7 protégé(s)` | Résumé. 76 fichiers de code, 7 fichiers de données protégés. `README.md`, `docs/` et `.gitignore` sont volontairement exclus. |

---

## 6. Envoyer pour de vrai

Même commande, **sans** `--essai` :

```bash
python3 deployer.py
```

Cette fois, chaque ligne devient `envoi : public/index.php (1234 octets)... ok`, avec parfois `dossier créé : /portfolio/src` quand un dossier manquait sur le serveur. À la fin :

```
Bilan : 76 envoyé(s), 0 supprimé(s), 7 protégé(s).
Commit xxxxxxx noté dans etat-deploiement.json.
Déploiement terminé.
```

Le fichier `etat-deploiement.json` vient d'être créé dans le dossier du script. Il mémorise le commit envoyé : c'est grâce à lui que la fois suivante, seuls les changements partiront (partie facultative de l'exercice).

---

## 7. Faire afficher le portfolio à l'adresse du site

**Adresse du site :** https://olivier.pizelle.mds-nantes.fr

### Le problème

L'hébergement a été créé par l'école : je n'ai pas accès au Manager Infomaniak et je ne peux pas choisir le **dossier racine** du site. Le serveur affiche donc le dossier `/` du FTP, qui contient `INFOMANIAK/` (dossier de l'hébergeur, à ne pas toucher) et `portfolio/`.

Or la page d'accueil du portfolio est dans `portfolio/public/`. Et surtout, `portfolio/src`, `portfolio/data`, `portfolio/templates`, `portfolio/bin` et `portfolio/config.php` ne doivent **jamais** être lisibles depuis Internet : ils contiennent le code et les données.

### La solution : un fichier `.htaccess` à la racine

`.htaccess` est un fichier de réglages lu par le serveur web Apache. Celui-ci, rangé dans `infomaniak/htaccess-racine.txt`, contient deux règles :

1. toute adresse tapée qui commence par `/portfolio/` est **refusée** (erreur 403) ;
2. toute autre adresse est servie depuis `portfolio/public/` : `https://olivier.pizelle.mds-nantes.fr/competences` affiche donc la page Compétences.

Le script l'envoie lui-même, si la partie `[racine]` de `config.ini` est remplie (c'est le cas dans le modèle) :

```ini
[racine]
htaccess = infomaniak/htaccess-racine.txt
dossier = /
```

À chaque lancement, l'étape **5** du script compare le `.htaccess` du serveur avec celui du dossier `infomaniak/`. Il l'envoie s'il manque ou s'il a changé. S'il existait déjà un autre `.htaccess`, une copie est d'abord gardée sur le Mac (`sauvegarde-htaccess-<date>.txt`).

> Le nom commence par un point, donc le Finder et FileZilla le cachent. Dans FileZilla : menu **Serveur › Forcer l'affichage des fichiers cachés**.

### Vérifier dans le navigateur

| Adresse | Résultat attendu |
|---|---|
| https://olivier.pizelle.mds-nantes.fr/ | La page d'accueil du portfolio (plus la page « Bienvenue ») |
| https://olivier.pizelle.mds-nantes.fr/competences | La page Compétences |
| https://olivier.pizelle.mds-nantes.fr/portfolio/config.php | **403 Forbidden** (accès interdit) : c'est voulu |
| https://olivier.pizelle.mds-nantes.fr/portfolio/data/profile.json | **403 Forbidden** : c'est voulu |

Si la page « Bienvenue » s'affiche encore : vide le cache du navigateur (Cmd + Maj + R). Si elle reste, c'est que `/` dans FileZilla n'est pas le dossier du site : envoie une capture de FileZilla.

> Rappel : ce site de l'école est un essai. Le site officiel reste https://olivierpizelle.alwaysdata.net, que ce script ne touche pas.

---

## 7 bis. Activer /admin sur le site de l'école (une seule fois)

Le backoffice `/admin` a besoin d'un compte, rangé dans `data/admin.json`. Ce fichier contient l'**empreinte** du mot de passe (pas le mot de passe lui-même) : il ne va **jamais** sur GitHub (`.gitignore`). Sur alwaysdata, on le crée en SSH ; l'école ne donne que le FTP, donc on le crée **sur le Mac** et le script l'envoie.

```bash
cd ~/Desktop/Académie/Portefolio/portfolio-dashboard   # le dossier du portfolio (pas celui du script)
php bin/create-admin.php                             # demande un identifiant puis un mot de passe (12 caractères minimum)
cd ~/Desktop/Académie/Portefolio/deploiement-ftp       # retour dans le dossier du script
python3 deployer.py                                  # l'étape 6 envoie data/admin.json
```

- `php` doit être installé (Homebrew : `brew install php`), c'est déjà le cas sur ton Mac.
- Pendant la saisie du mot de passe, rien ne s'affiche : c'est normal.
- Le même compte marche aussi sur ton site local (`php -S localhost:8000 -t public bin/router.php`).
- Pour changer de mot de passe : relance `php bin/create-admin.php`, puis `python3 deployer.py`.

Vérification : https://olivier.pizelle.mds-nantes.fr/admin affiche la page de connexion, et tes identifiants ouvrent le tableau de bord. `data/admin.json` reste illisible depuis Internet (403), grâce au `.htaccess` de la racine et à celui de `data/`.

---

## 8. Les fois suivantes (le circuit complet)

1. Une modification du site est fusionnée sur `main` sur GitHub.
2. Terminal :
   ```bash
   cd ~/Desktop/Académie/Portefolio/deploiement-ftp
   python3 deployer.py --essai     # je regarde ce qui va partir
   python3 deployer.py             # j'envoie
   ```
3. Si rien n'a changé : `Le serveur est déjà à jour. Fin.`

Pour tout renvoyer (par exemple après avoir vidé le serveur) : `python3 deployer.py --tout`.

Pour voir tout le dialogue avec le serveur (dépannage) : `python3 deployer.py --detail`. Les lignes `*cmd*` sont les commandes envoyées par le script (`STOR`, `MKD`…), les lignes `*resp*` les réponses du serveur avec leur code (`226` = fichier bien reçu). Le mot de passe y est masqué.

---

## 9. Erreurs fréquentes

| Message | Cause | Solution |
|---|---|---|
| `can't open file '/Users/…/deployer.py': No such file or directory` | Le Terminal n'est pas dans le dossier du script (tu étais dans `~`). | `cd ~/Desktop/Académie/Portefolio/deploiement-ftp`, puis relance. |
| `le dépôt local est sur la branche « claude/… » au lieu de « main »` | GitHub Desktop était resté sur une branche de travail. | GitHub Desktop › Current Branch › `main`, puis relance. |
| `le dépôt local contient des modifications non enregistrées` | Des fichiers du portfolio ont été modifiés sans commit. | Fais un commit ou *Discard changes* dans GitHub Desktop. |
| `le fichier de configuration … config.ini est introuvable` | L'étape 4 n'a pas été faite. | `cp config.exemple.ini config.ini` |
| `connexion refusée par le serveur : 530 …` | Identifiant ou mot de passe faux. | Vérifie le compte FTP dans le Manager Infomaniak. |
| `impossible de joindre … : timed out` | Problème réseau. | Vérifie la connexion internet et réessaie. |
| La page « Bienvenue » ou « Accès interdit ! Error 403 … pas de document index » s'affiche à l'adresse du site | Le `.htaccess` de la racine n'est pas sur le serveur. | Vérifie la partie `[racine]` de `config.ini` (voir partie 7) et relance le script. |
| `ERREUR : l'envoi a été interrompu : timed out` (l'essai marchait) | L'essai n'utilise que la **connexion de commande**. L'envoi réel ouvre en plus une **connexion de données** par fichier, et c'est elle qui restait bloquée : le serveur FTPS d'Infomaniak n'accepte pas la façon dont Python chiffre cette 2ᵉ connexion par défaut (TLS 1.3, fermeture TLS). Corrigé le 16/11/2026 dans le script (TLS 1.2, réutilisation de session, fermeture directe). | Récupère la dernière version du script (GitHub Desktop › `deploiement-ftp` › Fetch puis Pull) et relance. Si ça bloque encore, lance `python3 deployer.py --detail` : le dialogue FTP complet s'affiche, la dernière ligne montre où ça coince. |
| `certificate verify failed` | Python ne connaît pas encore les certificats de confiance. | Finder › Applications › dossier Python 3.x › double-clic sur *Install Certificates.command*. |
| `command not found: python3` ou `git` | Outils de développement absents. | `xcode-select --install`, puis accepte. |

---

## 10. Ce que fait chaque partie du script

Le fichier `deployer.py` est découpé en fonctions, une par étape. Chacune est commentée dans le code.

| Fonction | Rôle |
|---|---|
| `lire_configuration()` | Lit `config.ini`. Le mot de passe vient de la variable `FTP_MOT_DE_PASSE`, de `config.ini` ou d'une saisie masquée (`getpass`). |
| `recuperer_depot()` | **Étape 1.** Lance `git clone` si le dossier n'existe pas, sinon vérifie la branche, l'absence de modifications, puis lance `git pull --ff-only`. |
| `lister_changements()` | **Étape 2.** Lit le dernier commit envoyé dans `etat-deploiement.json`, puis `git diff --name-status` pour lister les fichiers ajoutés, modifiés et supprimés. Première fois : `git ls-files` (tous les fichiers). Retire les fichiers exclus. |
| `se_connecter()` | **Étape 3.** Connexion FTPS avec `ftplib.FTP_TLS` : `AUTH TLS` (chiffre la connexion), `login`, `PROT P` (chiffre aussi les transferts), mode passif. |
| `envoyer()` | **Étape 4.** Pour chaque fichier : vérifie s'il est protégé, crée les dossiers manquants (`MKD`), envoie le contenu (`STOR`). Supprime les fichiers effacés dans Git (`DELE`). |
| `envoyer_fichiers_hors_git()` | **Étape 6.** Envoie les fichiers absents de Git dont le site a besoin (`data/admin.json`), seulement s'ils ont changé. |
| `installer_htaccess_racine()` | **Étape 5.** Télécharge le `.htaccess` de la racine (`RETR`), le compare à `infomaniak/htaccess-racine.txt` et l'envoie s'il manque ou a changé, après en avoir gardé une copie. |
| `memoriser_deploiement()` | Note le commit envoyé, seulement si tout s'est bien passé. |
| `main()` | Lit les options (`--essai`, `--tout`) et enchaîne les étapes. |

---

## 11. Pour le dossier E5

Ce que je peux présenter :

- **Besoin :** mettre en ligne le portfolio sans copier les fichiers à la main avec FileZilla, et sans risque d'erreur.
- **Solution :** un script Python (bibliothèque standard uniquement) qui relie Git et un serveur FTPS, avec envoi incrémental des seuls fichiers modifiés.
- **Sécurité :** transfert chiffré FTPS, aucun mot de passe dans le code ni sur GitHub (`.gitignore`), données de production (`data/*.json`) protégées, mode essai avant tout envoi.
- **Preuves :** le dépôt https://github.com/n7rpvygk44-gif/deploiement-ftp, la capture de l'essai ci-dessus, et une capture du déploiement réel à ajouter.
