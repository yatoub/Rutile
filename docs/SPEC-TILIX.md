# Spécification fonctionnelle : réécriture de Tilix en Rust

> **Référence analysée** : Tilix 1.9.7, commit `46b6a7c6` (2026-07-01), lecture
> du code D, du schéma GSettings et des fichiers d'intégration.
> **Cible** : Rutile (série 0.14), qui est déjà cette réécriture.
> **Date** : 2026-12-25.

## 1. Rôle de ce document

| Document | Répond à |
|---|---|
| `docs/SPEC-TILIX.md` (ici) | **Que fait Tilix, précisément ?** Comportement de référence, avec un identifiant stable par exigence |
| [`docs/ROADMAP.md`](ROADMAP.md) | **Que reste-t-il à faire, et dans quel ordre ?** Lots, priorités, écarts assumés |
| `CHANGELOG.md` | **Qu'est-ce qui est livré ?** |

- Les statuts viennent de la matrice de parité du `ROADMAP.md`, complétés pour
  quelques lignes par la lecture du code de Rutile. Aucun n'a été revérifié dans
  une fenêtre. En cas de désaccord, le `ROADMAP.md` fait foi
  pour l'état et ce document pour le comportement de Tilix.
- Rien n'a été compilé ni exécuté côté Tilix : tout vient de la lecture du code.

**Statut** : ✅ fait · 🟡 partiel · ❌ absent · ➖ écarté ou sans objet ·
❓ absent du `ROADMAP.md`, à trancher. Le chiffre qui suit est le lot du
`ROADMAP.md`.

**Mention [VTE patché]** : dans Tilix, la fonction exige un VTE modifié. Elle est
masquée quand le VTE installé ne l'offre pas.

### Sommaire

1. [Rôle](#1-rôle-de-ce-document) · 2. [Vue d'ensemble](#2-vue-densemble) ·
3. [Application et ligne de commande](#3-application-et-ligne-de-commande) ·
4. [Fenêtre](#4-fenêtre) · 5. [Sessions et panes](#5-sessions-et-panes) ·
6. [Terminal](#6-terminal) · 7. [Automatismes](#7-automatismes) ·
8. [Assistants](#8-assistants) · 9. [Profils et préférences](#9-profils-et-préférences) ·
10. [Intégration système](#10-intégration-système) ·
11. [Formats de fichiers](#11-formats-de-fichiers) ·
12. [Contraintes techniques](#12-contraintes-techniques) ·
13. [Bugs de Tilix à ne pas reproduire](#13-bugs-de-tilix-à-ne-pas-reproduire) ·
14. [Suivi](#14-suivi) · 15. [CI/CD](#15-cicd) ·
[Annexe A : réglages](#annexe-a--réglages) ·
[Annexe B : raccourcis](#annexe-b--actions-et-raccourcis-par-défaut)

## 2. Vue d'ensemble

```
Application (instance unique, D-Bus)
└── Fenêtre (1..n)
    └── Session (1..n) : nom, saisie synchronisée
        └── Arbre binaire de splits
            └── Terminal (1..n) : profil, titre, badge, état
```

| Tilix | Technologie | Équivalent Rutile |
|---|---|---|
| Langage, interface | D, GtkD (GTK 3) | Rust 2024, `gtk4`, `libadwaita` |
| Émulation | VTE 2.91 (0.46 minimum) | `vte4` |
| Réglages | GSettings / dconf | TOML dans `~/.config/rutile` |
| Sessions, signets, palettes | JSON | TOML ; JSON Tilix à lire et écrire (lot 0 bis) |
| Mots de passe | libsecret | `oo7` pressenti (lot 5) |
| Traductions | gettext, 47 catalogues | catalogues compilés dans le binaire |

**Licence** : Tilix est en MPL-2.0, Rutile en MIT. Décrire et réimplémenter un
comportement ne pose pas de problème ; copier du code, des traductions, des
icônes ou des palettes demande une vérification préalable.

## 3. Application et ligne de commande

### 3.1 Cycle de vie

| ID | Comportement attendu | Rutile |
|---|---|---|
| APP-01 | Une seule instance ; un second lancement transmet arguments et dossier courant à la première | ✅ |
| APP-02 | `new-instance-mode` décide alors : nouvelle fenêtre, nouvelle session, split droite, split bas, ou focus | ✅ |
| APP-03 | Quitter alors que des programmes tournent affiche leur liste (fenêtre → session → terminal) avec « Ne plus demander » | 🟡 2 |
| APP-04 | Nouvelle fenêtre : reprend le dossier et le profil du terminal actif | ❌ 1 |
| APP-05 | Thème système / clair / sombre, appliqué en direct | ✅ |
| APP-06 | Image de fond commune à l'application : échelle, mosaïque, centre, étirée ; réduite à 3840×2160 au plus | ✅ |
| APP-07 | Avertissement si le shell n'envoie pas son dossier (OSC 7), avec « Ne plus afficher » | ➖ remplacé par le repli `/proc` |
| APP-08 | `accelerators-enabled` coupe tous les raccourcis d'un coup | ❌ 4 |
| APP-09 | Fenêtres « À propos » et « Raccourcis clavier » | 🟡 2 |

### 3.2 Options

| ID | Option | Effet | Rutile |
|---|---|---|---|
| CLI-01 | `-w`, `--working-directory DIR` | Dossier de départ ; un dossier invalide est ignoré avec un message | ✅ |
| CLI-02 | `-p`, `--profile NOM` | Profil de départ, par nom visible | ✅ |
| CLI-03 | `-t`, `--title TITRE` | Titre du terminal | ✅ |
| CLI-04 | `-s`, `--session FICHIER` | Ouvre une session ; **répétable** | 🟡 0 bis |
| CLI-05 | `-e`, `--command CMD` | Exécute une commande ; accepte aussi les arguments séparés | 🟡 0 |
| CLI-06 | `-x CMD…` | Tout ce qui suit est la commande ; un argument avec espaces est re-quoté | ✅ |
| CLI-07 | `-a`, `--action NOM` | Envoie une action (`session-add-right`…) au terminal appelant | 🟡 6 |
| CLI-08 | `--maximize`, `--minimize`, `--full-screen` | État de la fenêtre | ✅ |
| CLI-09 | `--window-style STYLE` | `normal`, `disable-csd`, `disable-csd-hide-toolbar`, `borderless` | ❌ 6 |
| CLI-10 | `--focus-window` | Ramène la fenêtre existante ; prime sur `new-instance-mode` | ❌ 6 |
| CLI-11 | `--new-process` | Processus indépendant (déconseillé) | ✅ |
| CLI-12 | `--geometry COLSxLIGNES[+X+Y]` | Taille en caractères ; un décalage négatif part de la droite ou du bas | 🟡 Wayland interdit la position |
| CLI-13 | `--preferences` | Ouvre directement les préférences | ✅ |
| CLI-14 | `-v`, `--version` | Versions de l'application, de GTK et de VTE, et fonctions VTE disponibles | 🟡 version de Rutile seulement |
| CLI-15 | `-q`, `--quake` | Ouvre ou bascule la fenêtre quake | ➖ |
| CLI-16 | `-g`, `--group NOM` | Instances séparées par groupe (expérimental) | ➖ |

**Règles**

- **CLI-17** : code 1 si `--session` est combiné à un profil, un dossier ou une
  commande ; code 2 si `--action` est lancé hors d'un terminal Tilix ; code 3 si
  `--quake` est combiné à `--maximize`, `--minimize` ou `--geometry`.
- **CLI-18** : `--action` trouve sa cible grâce à la variable `TILIX_ID` du
  terminal appelant. L'action est cherchée du terminal vers la fenêtre, puis dans
  l'application. Le nom a la forme `<préfixe>-<nom>`.

## 4. Fenêtre

### 4.1 Barre d'en-tête et menus

| ID | Comportement attendu | Rutile |
|---|---|---|
| WIN-01 | Bouton de sessions « n / total » avec pastille de notifications ; ouvre la sidebar | 🟡 2 |
| WIN-02 | **Molette sur ce bouton** : session suivante ou précédente | ❓ |
| WIN-03 | Boutons nouvelle session, ajouter à droite, ajouter en bas, rechercher | 🟡 2 |
| WIN-04 | Menu : Nouvelle fenêtre · Ouvrir, Enregistrer, Enregistrer sous · Renommer, Synchroniser la saisie · Préférences, Raccourcis, À propos | 🟡 2 |
| WIN-05 | Titre modifiable au clic : Entrée valide, Échap ou perte du focus annule. Le clic attend le délai du double-clic. Option « exiger Ctrl » | ❌ 2 |
| WIN-06 | Le titre saisi ne vaut que pour cette fenêtre ; sinon, modèle `app-title` | ❌ 2 |
| WIN-07 | Styles : normal, sans CSD, sans CSD ni barre, sans bordure ; appliqués à la prochaine fenêtre | 🟡 9 |
| WIN-08 | Plein écran (F11) ; restauration optionnelle de l'état (maximisé, plein écran…) | ❌ 0, 1 |

### 4.2 Gestion des sessions

| ID | Comportement attendu | Rutile |
|---|---|---|
| WIN-10 | Nouvelle session : reprend dossier et profil du terminal actif | 🟡 0 (dossier perdu) |
| WIN-11 | Option : demander nom et profil à la création | ❌ 4 |
| WIN-12 | Session suivante / précédente **en boucle** ; accès direct 1 à 10 (`0` = dixième) | 🟡 1 |
| WIN-13 | Réordonner au clavier et à la souris | 🟡 1 (clavier) |
| WIN-14 | Fermeture d'une fenêtre à plusieurs sessions : confirmation, après celle des programmes en cours | ❌ 4 |
| WIN-15 | Fermer la dernière session ferme la fenêtre (option) ; sinon une session neuve la remplace | ✅ |
| WIN-16 | Détacher une session dans une nouvelle fenêtre, au point de dépôt, **sans tuer les programmes** | 🟡 3 |
| WIN-17 | Rattacher une session en la déposant sur un terminal d'une autre fenêtre | ❌ 3 |
| WIN-18 | Ouvrir : plusieurs fichiers à la fois, ajoutés aux sessions présentes | ❌ 0 bis |
| WIN-19 | Enregistrer : ajoute `.json` si besoin ; « Enregistrer » réutilise le fichier connu | ❌ 0 bis |

### 4.3 Sidebar

| ID | Comportement attendu | Rutile |
|---|---|---|
| SID-01 | Panneau superposé, à gauche ou à droite, avec vignette de chaque session (20 %) | ✅ |
| SID-02 | Chaque ligne : nom, numéro, nombre de notifications (texte en infobulle), bouton fermer | 🟡 2 |
| SID-03 | Clavier : flèches, chiffres pour choisir, Ctrl+PgUp/PgDn pour réordonner, Échap pour fermer | ❌ 2 |
| SID-04 | Cliquer hors de la liste ferme le panneau ; la session active est rendue visible à l'ouverture | ❓ |
| SID-05 | Glisser une ligne : réordonne ; hors de la fenêtre : détache | ✅ |

### 4.4 Onglets (alternative à la sidebar)

| ID | Comportement attendu | Rutile |
|---|---|---|
| TAB-01 | `use-tabs`, lu au démarrage : onglets à gauche, à droite, en haut ou en bas, visibles dès 2 sessions | ❌ à trancher |
| TAB-02 | Onglet : nom, notifications, icône de nouvelle sortie, bouton fermer, double-clic pour renommer | ❌ à trancher |
| TAB-03 | Onglets réordonnables, détachables et déplaçables d'une fenêtre à l'autre | ❌ à trancher |

### 4.5 Mode quake (écarté)

Décrit pour mémoire ; `ROADMAP.md` l'exclut.

- **QUA-01** : X11 seulement ; sous Wayland, Tilix ouvre une fenêtre ordinaire
  avec une notification.
- **QUA-02** : sans décoration ni entrée dans la barre des tâches ; largeur et
  hauteur en pourcentage de l'écran utile ; haut ou bas ; alignement gauche,
  centre ou droite.
- **QUA-03** : écran du pointeur ou écran précis ; tous les bureaux ; toujours
  au-dessus.
- **QUA-04** : masquage à la perte du focus après un délai, sauf si une boîte de
  dialogue est ouverte ; l'état plein écran est conservé.
- **QUA-05** : les shells reçoivent `TILIX_QUAKE=1`.

## 5. Sessions et panes

### 5.1 Arbre de splits

| ID | Comportement attendu | Rutile |
|---|---|---|
| SPL-01 | Split à droite ou en bas : 50/50, le nouveau terminal est le second enfant | ✅ |
| SPL-02 | Le nouveau terminal utilise le **profil par défaut** et le **dossier courant** | 🟡 0 (dossier perdu) |
| SPL-03 | Split automatique : à droite si le terminal est plus large que haut, sinon en bas | ❌ 1 |
| SPL-04 | Les proportions sont conservées quand la fenêtre change de taille | ✅ |
| SPL-05 | **Double-clic sur une poignée** : répartit également les panes voisins de même orientation | ❓ |
| SPL-06 | Redimensionner au clavier : 10 px, sur le parent le plus proche de bonne orientation | ✅ |
| SPL-07 | Focus directionnel : terminal rencontré en avançant depuis le terminal actif | ✅ |
| SPL-08 | Terminal suivant / précédent **en boucle** ; accès direct 1 à 10 | ❌ 1 |
| SPL-09 | Fermeture d'un pane : son voisin prend la place, le focus revient au dernier terminal utilisé | 🟡 0 (focus volé) |
| SPL-10 | Les numéros `${id}` sont recalculés de 1 à n après chaque changement | ❌ 2 |
| SPL-11 | Maximiser un pane ; sans effet s'il est seul | ✅ |
| SPL-12 | **Pane maximisé** : split désactivé ; aller vers un autre terminal maximise celui-ci à la place | ❓ splitter annule la maximisation |
| SPL-13 | Poignées larges (option) | ✅ |
| SPL-14 | Fermer le dernier pane ferme la session | ✅ |

### 5.2 Saisie synchronisée

| ID | Comportement attendu | Rutile |
|---|---|---|
| SYN-01 | S'active **par session** ; désactivée par défaut | 🟡 1 |
| SYN-02 | Chaque terminal peut s'exclure ; son bouton n'apparaît que si la session est synchronisée | 🟡 0 bis (non enregistré) |
| SYN-03 | Un nouveau terminal suit l'état de la session | ✅ |
| SYN-04 | Diffuse frappes, texte inséré ou collé, reset, et reset avec effacement | 🟡 1 |
| SYN-05 | « Insérer le numéro » : chaque terminal reçoit **son** numéro | ✅ |
| SYN-06 | Les réponses automatiques du terminal ne sont pas diffusées | 🟡 0 |

### 5.3 Glisser-déposer

| ID | Comportement attendu | Rutile |
|---|---|---|
| DND-01 | Déplacer un pane par sa barre de titre, ou Alt+glisser dans le terminal | ❌ 3 |
| DND-02 | Cible divisée en 4 triangles (haut, bas, gauche, droite), avec contour de la zone | ❌ 3 |
| DND-03 | Lâché hors fenêtre : nouvelle fenêtre, si ce n'est pas le seul terminal de la seule session | ❌ 3 |
| DND-04 | Fichiers : chemins protégés pour le shell, séparés par une espace | ❌ 3 |
| DND-05 | Texte : inséré dans le terminal | ❌ 3 |
| DND-06 | Couleur : devient le fond du profil | ➖ |
| DND-07 | Aucun dépôt de pane sur un terminal maximisé | ❓ |

## 6. Terminal

### 6.1 Barre de titre

| ID | Comportement attendu | Rutile |
|---|---|---|
| TTL-01 | Styles normal, réduit, masqué ; une action passe de l'un à l'autre | ❌ 2 |
| TTL-02 | Option : afficher le titre même s'il n'y a qu'un terminal | ✅ |
| TTL-03 | Double-clic : maximise ; clic milieu : ferme (option) | ❌ 2 |
| TTL-04 | Indicateurs : cloche (5 s, dès que le terminal est visible), nouvelle sortie, lecture seule, synchro | 🟡 2 |
| TTL-05 | « Nouvelle sortie » : apparaît si du texte arrive hors de la vue et que le défilement automatique est coupé | 🟡 2 |
| TTL-06 | Boutons maximiser et fermer | ✅ |
| TTL-07 | Menu : Rechercher, Lecture seule · Mot de passe, Signets, Ajouter un signet · Profils, Modifier le profil · Dossier courant, Enregistrer la sortie, Reset, Reset et effacer, Encodage, Disposition, Surveiller le silence | ❌ 2 |

### 6.2 Menu contextuel et souris

| ID | Comportement attendu | Rutile |
|---|---|---|
| MOU-01 | Menu : Ouvrir/Copier le lien · Ajouter à droite/en bas · Copier, Copier en HTML, Coller, Tout sélectionner | 🟡 2 |
| MOU-02 | Titre masqué : le menu ajoute Maximiser, Fermer, Synchro et le menu de titre | ❌ 2 |
| MOU-03 | Le clic droit va d'abord au programme en mode souris, sauf avec Maj, Ctrl ou Alt | 🟡 2 |
| MOU-04 | Ctrl+clic ouvre un lien | ✅ |
| MOU-05 | Clic milieu : colle la sélection primaire **avec les contrôles de collage** | 🟡 0 |
| MOU-06 | Ctrl+molette : zoom (option) | ❌ 1 |
| MOU-07 | Focus au survol (option) ; pointeur masqué pendant la frappe (option) | 🟡 4 |

### 6.3 Affichage

| ID | Comportement attendu | Rutile |
|---|---|---|
| DSP-01 | Zoom par pas de 0,1, de 0,1 à 5 ; retour à la normale | ❌ 1 |
| DSP-02 | Défilement par ligne et par page au clavier | ❌ 1 |
| DSP-03 | Transparence du fond, par profil | ✅ |
| DSP-04 | Assombrissement des terminaux sans focus, par profil | ❌ 2 |
| DSP-05 | Badge : grand texte dans un des 4 coins, couleur et police réglables ; police système doublée par défaut | ✅ |
| DSP-06 | Ligne verticale à la colonne `draw-margin`, basculée par une action | 🟡 4 (80 en dur) |
| DSP-07 | Cloche : rien, son, icône, ou les deux | ✅ |

### 6.4 Presse-papiers

| ID | Comportement attendu | Rutile |
|---|---|---|
| CLP-01 | Copier, copier en HTML, coller, coller la sélection primaire, tout sélectionner / désélectionner | 🟡 1 |
| CLP-02 | `Ctrl+C` affecté à « Copier » : copie s'il y a une sélection, sinon envoie `^C` | ❌ 1 |
| CLP-03 | Copie automatique à la sélection (option, **désactivée** par défaut) | ✅ défaut différent |
| CLP-04 | Alerte si le texte contient `sudo` **et** un saut de ligne ; « Coller quand même » la coupe pour ce terminal | ✅ |
| CLP-05 | Options : retirer les espaces de fin ; retirer un premier `#` ou `$` | ✅ |
| CLP-06 | Collage avancé : texte modifiable, tabulations → N espaces (0–32), CRLF/CR → LF ; Ctrl+Entrée valide | ✅ |
| CLP-07 | Option « toujours » : ne s'ouvre que pour un texte de plusieurs lignes | ✅ |
| CLP-08 | Si la recherche a le focus, coller y insère le texte | ❓ |

### 6.5 Recherche

| ID | Comportement attendu | Rutile |
|---|---|---|
| SEA-01 | Barre superposée ; Entrée cherche vers le haut, Maj+Entrée vers le bas, Échap ferme | ✅ |
| SEA-02 | Options : casse, mot entier, regex, reprise en boucle | ❌ 1 |
| SEA-03 | Valeurs par défaut réglables ; option « toujours en regex » | ❌ 1 |
| SEA-04 | Motif invalide : champ marqué en erreur | ❌ 1 |
| SEA-05 | Résultat suivant / précédent par raccourci, sans rouvrir la barre | ❌ 1 |

### 6.6 Processus

| ID | Comportement attendu | Rutile |
|---|---|---|
| PRC-01 | Commande : explicite > ligne de commande > commande du profil > shell (de connexion en option) | ✅ |
| PRC-02 | Shell : `$SHELL`, puis `/etc/passwd`, puis liste connue, puis `/bin/sh` | 🟡 `$SHELL`, sinon `/bin/bash` |
| PRC-03 | Fin du processus : fermer, relancer, ou garder ouvert avec code de sortie et bouton « Relancer » | ✅ |
| PRC-04 | Environnement : `TILIX_ID`, `PWD` ; `WINDOWID` retiré | ❌ 6 |
| PRC-05 | Variables de proxy tirées des réglages GNOME en mode manuel (option) | ❌ 6 |
| PRC-06 | Programme en cours = groupe au premier plan différent du shell | 🟡 0 |
| PRC-07 | Lecture seule : ignore toute saisie, y compris synchronisée | ❌ 1 |
| PRC-08 | Reset ; reset et effacer ; enregistrer la sortie en texte ; ouvrir le dossier courant | ❌ 1 |
| PRC-09 | Options de disposition : titre et badge (immédiats), commande (au chargement de la session) | ❌ 2 |
| PRC-10 | Taille initiale en colonnes et lignes, par profil | ❌ 4 |

## 7. Automatismes

### 7.1 Titres et variables

| Portée | Variables |
|---|---|
| Terminal | `${title}` `${iconTitle}` `${id}` `${directory}` `${hostname}` `${username}` `${columns}` `${rows}` `${process}` `${status.readonly}` `${status.silence}` `${status.input-sync}` |
| Session (+ terminal actif) | `${terminalCount}` `${terminalNumber}` `${activeTerminalTitle}` |
| Fenêtre (+ session active) | `${appName}` `${sessionName}` `${sessionNumber}` `${sessionCount}` |

| ID | Comportement attendu | Rutile |
|---|---|---|
| VAR-01 | Les 19 variables, selon leur portée. Les variables de terminal servent aussi aux badges, liens et triggers | 🟡 2 (16 manquantes) |
| VAR-02 | Chaque champ de modèle a un menu qui insère une variable à la position du curseur | ❌ 2 |
| VAR-03 | `${process}` : programme au premier plan, relevé toutes les 300 ms (option `process-monitor`) | ❌ 2 |

### 7.2 Notifications

| ID | Comportement attendu | Rutile |
|---|---|---|
| NOT-01 | Fin de commande : notification du bureau si la fenêtre est inactive **[VTE patché]** | 🟡 0, 4, 6 |
| NOT-02 | Session non affichée : la notification est comptée dans la sidebar ou l'onglet, puis retirée à la visite | 🟡 2 |
| NOT-03 | Clic sur la notification : ramène la **session** concernée | ❌ 6 |
| NOT-04 | Silence : prévient quand la sortie **reprend** après au moins N secondes ; corps = dernière ligne | 🟡 1 |
| NOT-05 | Surveillance activable par terminal, avec défaut et seuil par profil | ❌ 1 |

NOT-03 : Tilix émet `app.activate-session::<uuid>` (`appwindow.d:1166`).
`activate-terminal` existe mais ne sert pas ici. Viser le terminal, comme le
prévoit le lot 6, est donc une **amélioration**, pas de la parité.

### 7.3 Changement automatique de profil

| ID | Comportement attendu | Rutile |
|---|---|---|
| SWI-01 | Règles `utilisateur@machine:dossier` par profil ; chaque partie est facultative | ✅ |
| SWI-02 | Le dossier correspond aussi à ses sous-dossiers, par composant (`/a/b` ≠ `/a/bc`) ; `~` est développé | ✅ |
| SWI-03 | Premier profil correspondant, dans l'ordre de la liste ; sans correspondance, retour au profil initial | ✅ |
| SWI-04 | Tant qu'une règle s'applique, le choix manuel du profil est désactivé | ❓ |
| SWI-05 | Sources : OSC 7 et trigger `UpdateState` | ✅ |

### 7.4 Triggers **[VTE patché]**

Une regex est appliquée à la sortie ; chaque correspondance lance une action.
Rutile a son propre moteur, qui n'a pas besoin du VTE patché.

| Action | Paramètre | Effet |
|---|---|---|
| `UpdateState` | `hostname=…;username=…;directory=…` | Met à jour l'état, puis le profil automatique |
| `ExecuteCommand` | commande | Lance une commande en arrière-plan |
| `SendNotification` | `title=…;body=…` | Notifie, seulement si le terminal n'a pas le focus |
| `UpdateTitle`, `UpdateBadge` | texte | Remplace le titre ou le badge |
| `PlayBell` | — | Déclenche la cloche |
| `SendText` | texte | Écrit dans le terminal |
| `InsertPassword` | — | Ouvre le gestionnaire de mots de passe |
| `RunProcess` | commande | Lance un processus et envoie sa sortie au terminal |

| ID | Comportement attendu | Rutile |
|---|---|---|
| TRG-01 | Liste globale + liste du profil ; actions traitées dans l'ordre du texte | ✅ |
| TRG-02 | `$0` à `$9` (groupes) et variables de terminal dans les paramètres | ✅ |
| TRG-03 | Analyse limitée à N lignes (256 par défaut) ou illimitée | ✅ |
| TRG-04 | Inactif sur l'écran alternatif (`vim`, `less`) | ➖ limite connue : VTE standard ne le signale pas |
| TRG-05 | Éditeur : regex, action, paramètre ; une regex invalide bloque « Appliquer » et indique la ligne | ✅ |
| TRG-06 | Action `InsertPassword` | ❌ 5 |

### 7.5 Liens et prompts

| ID | Comportement attendu | Rutile |
|---|---|---|
| LNK-01 | Liens OSC 8 | ✅ |
| LNK-02 | URL : `http(s)`, `ftp(s)`, `sftp`, `telnet`, `nntp`, `news`, `webcal`, `file:` ; `www.`/`ftp.` sans schéma → `http://` | 🟡 5 |
| LNK-03 | Courriel → `mailto:` ; `sip:`, `sips:`, `h323:` ; `man:`, `info:` | ❌ 5 |
| LNK-04 | Hôtes IPv4, IPv6 entre crochets, noms Unicode ; port ≤ 65535 ; ponctuation finale exclue | 🟡 5 (motif `http(s)` simple, le point final est inclus) |
| LNK-05 | `file://` d'une autre machine : refusé | ❌ 5 |
| LNK-06 | Liens personnalisés : regex → commande, casse, ordre modifiable ; globaux et par profil | ❌ 5 |
| PRM-01 | Prompt précédent / suivant **[VTE patché]** | ❌ 6 |

Les tests de `terminal/regex.d` listent environ 200 cas précis : une bonne base
de scénarios pour LNK-02 à LNK-04, à réécrire plutôt qu'à copier (licence).

## 8. Assistants

### 8.1 Signets

| ID | Comportement attendu | Rutile |
|---|---|---|
| BMK-01 | Dossiers imbriqués | ✅ |
| BMK-02 | Types : commande, chemin (`cd …`), distant | 🟡 5 |
| BMK-03 | Distant : SSH, Telnet, FTP, SFTP ; hôte, port, utilisateur, paramètres ; commande pour SSH | ❌ 5 |
| BMK-04 | Sélecteur : filtre insensible à la casse, parents gardés visibles, premier signet sélectionné | ✅ liste à plat, filtrée par mots |
| BMK-05 | Option « ajouter Entrée », modifiable depuis le sélecteur | ✅ |
| BMK-06 | Ajouter depuis le terminal, avec choix du dossier | ✅ |
| BMK-07 | Réorganiser par glisser-déposer (avant, après, dans un dossier) | ❌ 5 |

### 8.2 Mots de passe

| ID | Comportement attendu | Rutile |
|---|---|---|
| PWD-01 | Stockage dans le Secret Service, collection par défaut ; jamais dans la configuration | ❌ 5 |
| PWD-02 | Ajouter, modifier, supprimer, filtrer ; saisie en double | ❌ 5 |
| PWD-03 | Insérer dans le terminal, option « ajouter Entrée » | ❌ 5 |

### 8.3 Encodage

| ID | Comportement attendu | Rutile |
|---|---|---|
| ENC-01 | Encodage par profil, 67 valeurs | ✅ |
| ENC-02 | Choix par terminal, parmi une liste réglable (UTF-8 seul par défaut) | ❌ 5 |

## 9. Profils et préférences

| ID | Comportement attendu | Rutile |
|---|---|---|
| PRF-01 | Créer, renommer, cloner (« … (Copie) »), supprimer avec confirmation ; il en reste toujours un | 🟡 4 (confirmation) |
| PRF-02 | Profil par défaut signalé ; le supprimer désigne le premier restant | ✅ |
| PRF-03 | Un changement s'applique **aussitôt** aux terminaux ouverts | 🟡 0 ter |
| PRF-04 | Raccourci dédié par profil | ❌ 4 |
| PRF-05 | Onglets : Général, Commande, Couleurs, Défilement, Compatibilité, Badge, Avancé | 🟡 4 |
| PRF-06 | Palette modifiable : 16 couleurs, texte, fond, curseur, sélection, gras, badge ; toute retouche passe en « Personnalisé » | ❌ 4 |
| PRF-07 | Exporter une palette « Personnalisé » en JSON | ❌ 4 |
| PRF-08 | Utiliser les couleurs du thème | ❌ 4 |
| PRE-01 | Pages : Global, Apparence, Quake, Signets, Raccourcis, Encodage, Avancé, puis un élément par profil | 🟡 4 |
| PRE-02 | Raccourcis : recherche, effacer, valeur par défaut, conflit signalé avec proposition de remplacement | ❌ 4 |

## 10. Intégration système

| ID | Comportement attendu | Rutile |
|---|---|---|
| SYS-01 | `.desktop` : activation D-Bus, actions nouvelle fenêtre, nouvelle session, préférences | 🟡 0, 6 |
| SYS-02 | Nautilus : « Ouvrir ici » ; dossier `sftp`/`ftp` → `ssh` puis `cd` ; raccourci propre | ❌ 6 |
| SYS-03 | Script shell `tilix_int.sh` : envoie OSC 7 (bash, zsh) | ➖ repli `/proc` |
| SYS-04 | Page de manuel et metainfo | ❌ 6 |
| SYS-05 | Flatpak : lance le shell de l'hôte par D-Bus | ❌ après 1.0.0 |
| SYS-06 | Interface traduite | 🟡 français et anglais |
| SYS-07 | Reprendre une configuration Tilix (propre à Rutile, absent de Tilix) | ❌ 7 |

## 11. Formats de fichiers

### 11.1 Session (`*.json`)

```json
{
  "version": "1.0", "type": "Session", "uuid": "…", "name": "Dev",
  "synchronizedInput": false, "width": 1200, "height": 800,
  "child": {
    "type": "Paned", "orientation": 0, "position": 50, "ratio": 0.5,
    "child1": { "type": "Terminal", "uuid": "…", "profile": "<uuid>",
                "directory": "/home/moi", "width": 600, "height": 800 },
    "child2": { "type": "Terminal", "uuid": "…", "profile": "<uuid>",
                "directory": "/tmp", "width": 600, "height": 800,
                "title": "logs", "badge": "PROD", "overrideCommand": "htop",
                "readOnly": false, "synchronizedInput": true }
  }
}
```

- **FMT-01** : `orientation` vaut 0 (côte à côte) ou 1 (empilés).
- **FMT-02** : `position` est un pourcentage entier ; les vieux fichiers ont un
  décimal. Préférer `ratio` s'il existe.
- **FMT-03** : profil inconnu → profil par défaut. `maximized` n'est écrit que
  s'il est vrai ; les autres champs facultatifs peuvent manquer.
- **FMT-04** : `overrideCommand` s'exécute à l'ouverture. Tilix ne demande rien ;
  Rutile doit montrer la commande et demander confirmation (lot 0 bis).

### 11.2 Signets (`~/.config/tilix/bookmarks.json`)

Objet racine de type `FOLDER`. Champs communs : `type`, `name`.

| `type` | Champs propres |
|---|---|
| `FOLDER` | `list` (tableau de signets) |
| `PATH` | `path` |
| `COMMAND` | `command` |
| `REMOTE` | `protocolType` (`SSH`, `TELNET`, `FTP`, `SFTP`), `host`, `port` (0 = défaut), `user`, `params`, `command` |

- **FMT-05** : un signet illisible est ignoré, les autres sont chargés.

### 11.3 Palettes (`schemes/*.json`)

- **FMT-06** : cherchées dans `tilix/schemes` des dossiers de données système et
  dans `~/.config/tilix/schemes`, triées par nom.
- **FMT-07** : obligatoires : `name`, `use-theme-colors`, `palette`
  (**16 couleurs exactement**).
- **FMT-08** : facultatifs : `comment`, `foreground-color`, `background-color`,
  et les paires `use-highlight-color` / `highlight-{foreground,background}-color`,
  `use-cursor-color` / `cursor-{foreground,background}-color`,
  `use-badge-color` / `badge-color`, `use-bold-color` / `bold-color`.
- 9 palettes fournies : base16-twilight-dark, linux, material, monokai, orchis,
  solarized-dark, solarized-light, tango, yaru.

### 11.4 Réglages (dconf)

- **FMT-09** : tout est sous `/com/gexperts/Tilix/` ; un profil est sous
  `profiles/<uuid>/`. `dconf dump` n'écrit que les valeurs modifiées : compléter
  avec les défauts de l'[annexe A](#annexe-a--réglages).
- **FMT-10** : triggers et liens sont des lignes CSV : `regex,action,paramètres`
  et `regex,commande,insensible-à-la-casse` (`true`/`false`).
- **FMT-11** : couleurs en `#RRGGBB` ou `#RRRRGGGGBBBB` : lire les deux.

## 12. Contraintes techniques

| Sujet | Tilix | Conséquence pour la réécriture |
|---|---|---|
| Signaux de VTE | VTE patché pour fin de commande, écran alternatif et prompts | Signaux standard de VTE 0.78+, détectés à l'exécution, avec repli |
| Position des fenêtres | X11 | Impossible sous Wayland : quake et `+X+Y` écartés |
| Dépôt de fichiers | Géré avec GTK 3 | À écrire avec `GtkDropTarget` |
| Vignettes | Capture de widget | `WidgetPaintable` |
| Boîtes de dialogue | Bloquantes (`dialog.run()`) | Asynchrones en GTK 4 |
| CSD désactivables | Oui | Impossible tant que libadwaita est là (lot 9) |
| Suivi des programmes | Lecture de tout `/proc` toutes les 300 ms | `tcgetpgrp` par terminal suffit |

**Architecture** : garder la règle actuelle de Rutile. Toute la logique (arbre,
synchro, collage, triggers, titres, formats) reste **sans GTK**, donc testable
sans écran ; les widgets ne font que l'appeler.

## 13. Bugs de Tilix à ne pas reproduire

Relevés à la lecture du code, non reproduits à l'exécution.

| ID | Bug | Source |
|---|---|---|
| BUG-01 | Trigger : les variables sont remplacées dans la définition même, donc **figées** après le premier déclenchement | `terminal/terminal.d:1685` |
| BUG-02 | Proxy avec identifiants : l'URL commence par un `@` en trop (`http://@user:…`) | `terminal/terminal.d:3097` |
| BUG-03 | Signet distant : le protocole choisi **n'est jamais enregistré**, il reste SSH | `bookmark/bmeditor.d` (`RemoteEditor.update`) |
| BUG-04 | Signet chemin : seules les espaces sont échappées dans `cd` ; quotes, `$` et `;` passent au shell | `bookmark/manager.d` |
| BUG-05 | Palettes : texte et fond ne sont comparés que si les couleurs du thème sont actives, soit l'inverse du nécessaire. Solarized Dark et Light, de même palette, sont confondues | `colorschemes.d:106` |
| BUG-06 | Sidebar : la touche `0` vise la 11ᵉ session au lieu de la 10ᵉ | `sidebar.d:222` |
| BUG-07 | Recherche : les défauts « casse » et « mot entier » cochent l'option sans l'appliquer ; le défaut « regex » est écrasé | `terminal/search.d:179` |
| BUG-08 | Profil : « Réinitialiser » l'espacement remet deux fois la largeur, jamais la hauteur | `prefeditor/profileeditor.d:330` |
| BUG-09 | Collage avancé : le libellé dit « espaces en tabulations », le code fait l'inverse | `terminal/advpaste.d:104` |
| BUG-10 | Rétablir un raccourci par défaut ne détecte pas les conflits (compare `<Ctrl>c` à `Ctrl+C`) | `prefeditor/prefdialog.d:822` |
| BUG-11 | Trigger ajouté sans choisir d'action : la validation échoue sur une clé absente | `prefeditor/advdialog.d:373` |
| BUG-12 | Mot de passe supprimé : la liste filtrée peut encore l'afficher | `terminal/password.d:224` |
| BUG-13 | Session ouverte avec un terminal en lecture seule : l'icône n'apparaît pas | `terminal/terminal.d` |
| BUG-14 | Signets écrits seulement à la fermeture : perdus en cas de plantage | `application.d:549` |

BUG-03 a une conséquence pour l'import : un signet Tilix peut être marqué `SSH`
alors que l'utilisateur avait choisi un autre protocole.

## 14. Suivi

### 14.1 Traçabilité

Chaque exigence a un identifiant stable (`SPL-05`), jamais réattribué.

| Où | Comment |
|---|---|
| Issue GitHub | Titre `[SPL-05] Double-clic sur une poignée` ; un label par lot ; un jalon par étape du `ROADMAP.md` |
| Test | L'identifiant dans le commentaire de doc : `/// SPL-05` |
| Pull request | « Couvre SPL-05 » dans la description |
| Ce document | Statut mis à jour dans la même PR |

### 14.2 Définition de « fait »

1. Le comportement décrit est en place, avec son réglage.
2. Un test le couvre : unitaire sans GTK, ou GTK sous affichage virtuel.
3. La chaîne est traduite en français.
4. Le statut est à jour ici et dans la matrice du `ROADMAP.md`.
5. La CI est verte.

### 14.3 À trancher

Comportements de Tilix absents du `ROADMAP.md` :

| ID | Sujet | Proposition |
|---|---|---|
| SPL-05 | Double-clic sur une poignée | Lot 1 : petit, utile au quotidien |
| SPL-12 | Panes et maximisation | Lot 0, avec le bug du bouton maximiser |
| WIN-02 | Molette sur le bouton de sessions | Lot 2, avec le compteur |
| SID-04 | Fermeture et défilement de la sidebar | Lot 2 |
| SWI-04 | Choix manuel pendant un profil automatique | Lot 2, avec le menu des profils |
| DND-07 | Dépôt sur un pane maximisé | Lot 3 |
| CLP-08 | Coller dans la recherche | Lot 1 |
| NOT-03 | Notification : session ou terminal | Garder le terminal, corriger la mention « dans Tilix » |

Pas encore de lot non plus pour CLI-14 (détail de `--version`) et PRC-02 (choix
du shell quand `$SHELL` est absent) : mineurs. Le `ROADMAP.md` garde aussi ses propres questions ouvertes : raccourcis par défaut,
onglets, et deux défauts pris à tort pour ceux de Tilix.

## 15. CI/CD

### 15.1 En place dans Rutile

| Étape | Contenu |
|---|---|
| Chaque PR | Format, clippy, tests, version minimale de Rust, `cargo deny`, MegaLinter, couverture, CodeQL, format des commits |
| Publication | release-plz prépare version, changelog et tag |
| Paquets | Binaire, `.deb`, `.rpm`, testés au lancement ; AUR |
| Confiance | Actions épinglées par SHA, sommes SHA-256, attestations SLSA, Scorecard, Dependabot |

Tilix, à titre de comparaison, compile sur trois distributions et ne teste que
quelques modules de logique : aucune interface.

### 15.2 À ajouter

| ID | Ajout | Pourquoi | Quand |
|---|---|---|---|
| CI-01 | Tests GTK sous affichage virtuel (`gtk4-broadwayd`, `dbus-run-session`) | Focus, dossier au split et maximisation ne sont vérifiables que dans une fenêtre | Lot 0 |
| CI-02 | Fichiers de référence : sessions, signets, palettes, exports dconf anonymisés | Garantit la compatibilité Tilix à chaque PR | Lot 0 bis, 7 |
| CI-03 | Aller-retour JSON sur des arbres aléatoires (`proptest`) | Couvre les arbres profonds qu'on n'écrit pas à la main | Lot 0 bis |
| CI-04 | Contrôle des identifiants : un ✅ sans test est signalé | Empêche la spec de dériver ; non bloquant au début | Après CI-01 |
| CI-05 | Compilation sur Ubuntu 24.04 et sur une distribution récente | Vérifie le repli quand VTE est ancien | Lot 6 |
| CI-06 | Mesures : démarrage, mémoire à 20 terminaux, sortie massive | Évite les régressions avant la 1.0.0 | Lot 8 |

## Annexe A : réglages

Générée depuis `data/gsettings/com.gexperts.Tilix.gschema.xml`. Types : `b`
booléen, `i` entier, `d` décimal, `s` texte, `as` liste de textes.

### A.1 Général (67 clés)

| Clé | Type | Défaut | Valeurs | Effet |
|---|---|---|---|---|
| `window-state` | i | `0` |  | État mémorisé de la fenêtre (interne) |
| `window-save-state` | b | `false` |  | Restaurer l'état de la fenêtre |
| `window-style` | enum | `normal` | normal, disable-csd, disable-csd-hide-toolbar, borderless | Décorations de la fenêtre |
| `app-title` | s | `${appName}: ${sessionName}` |  | Modèle du titre de fenêtre |
| `auto-hide-mouse` | b | `false` |  | Masquer le pointeur pendant la frappe |
| `prompt-on-new-session` | b | `false` |  | Demander nom et profil à la création |
| `prompt-on-close` | b | `true` |  | Confirmer si plusieurs sessions sont ouvertes |
| `prompt-on-close-process` | b | `true` |  | Confirmer si un programme tourne |
| `prompt-on-delete-profile` | b | `true` |  | Confirmer la suppression d'un profil |
| `session-name` | s | `${title}` |  | Modèle du nom de session |
| `enable-transparency` | b | `true` |  | Autoriser transparence et image de fond |
| `terminal-title-style` | enum | `normal` | normal, small, none | Style de la barre de titre |
| `terminal-title-show-when-single` | b | `true` |  | Titre visible même pour un seul terminal |
| `enable-wide-handle` | b | `false` |  | Poignées de split larges |
| `close-with-last-session` | b | `true` |  | Fermer la fenêtre avec la dernière session |
| `use-overlay-scrollbar` | b | `true` |  | Barre de défilement superposée (redémarrage) |
| `theme-variant` | enum | `system` | system, light, dark | Thème clair ou sombre |
| `new-instance-mode` | enum | `new-window` | new-window, new-session, split-right, split-down, focus-window | Effet d'un second lancement |
| `notify-on-process-complete` | b | `true` |  | Notifier la fin d'une commande |
| `menu-accelerator-enabled` | b | `false` |  | F10 ouvre le menu |
| `middle-click-close` | b | `false` |  | Clic milieu sur le titre : ferme |
| `control-scroll-zoom` | b | `false` |  | Ctrl+molette : zoom |
| `accelerators-enabled` | b | `true` |  | Activer les raccourcis |
| `unsafe-paste-alert` | b | `true` |  | Alerte de collage dangereux |
| `paste-strip-first-char` | b | `false` |  | Retirer un premier # ou $ |
| `paste-strip-trailing-whitespace` | b | `false` |  | Retirer les espaces de fin |
| `paste-advanced-default` | b | `false` |  | Toujours le collage avancé |
| `copy-on-select` | b | `false` |  | Copier à la sélection |
| `search-default-match-case` | b | `false` |  | Recherche : respecter la casse |
| `search-default-match-entire-word` | b | `false` |  | Recherche : mot entier |
| `search-default-match-as-regex` | b | `false` |  | Recherche : regex |
| `always-use-regex-in-search` | b | `false` |  | Recherche : regex imposée |
| `search-default-wrap-around` | b | `true` |  | Recherche : reprise en boucle |
| `encodings` | as | `["UTF-8"]` |  | Encodages proposés dans le menu |
| `warn-vte-config-issue` | b | `true` |  | Avertir si OSC 7 est absent |
| `focus-follow-mouse` | b | `false` |  | Focus au survol |
| `background-image` | s | (vide) |  | Chemin de l'image de fond |
| `background-image-mode` | enum | `scale` | scale, tile, center, stretch | Disposition de l'image |
| `background-image-scale` | enum | `bilinear` | fast, good, best, nearest, bilinear | Qualité de mise à l'échelle |
| `password-include-return` | b | `true` |  | Mot de passe suivi d'Entrée |
| `bookmark-include-return` | b | `true` |  | Signet suivi d'Entrée |
| `sidebar-on-right` | b | `false` |  | Sidebar à droite |
| `quake-height-percent` | i | `40` | 10 à 100 | Hauteur |
| `quake-width-percent` | i | `100` | 10 à 100 | Largeur |
| `quake-active-monitor` | b | `true` |  | Écran du pointeur |
| `quake-specific-monitor` | i | `0` |  | Écran précis sinon |
| `quake-show-on-all-workspaces` | b | `true` |  | Tous les bureaux |
| `quake-hide-lose-focus` | b | `false` |  | Masquer à la perte du focus |
| `quake-hide-lose-focus-delay` | i | `150` |  | Délai de masquage (ms) |
| `quake-alignment` | enum | `center` | left, center, right | Alignement horizontal |
| `quake-hide-headerbar` | b | `false` |  | Masquer la barre d'outils |
| `quake-tab-position` | enum | `top` | left, right, top, bottom | Position des onglets |
| `quake-keep-on-top` | b | `true` |  | Toujours au-dessus |
| `quake-window-position` | enum | `top` | top, bottom | Bord de l'écran |
| `advanced-paste-replace-tabs` | b | `false` |  | Tabulations en espaces |
| `advanced-paste-space-count` | i | `4` |  | Espaces par tabulation |
| `advanced-paste-replace-crlf` | b | `false` |  | CRLF et CR en LF |
| `recent-session-files` | as | `[]` |  | Fichiers récents (jamais affichés) |
| `set-proxy-env` | b | `true` |  | Variables de proxy |
| `control-click-titlebar` | b | `false` |  | Ctrl requis pour modifier un titre |
| `process-monitor` | b | `false` |  | Suivre le programme en cours |
| `custom-hyperlinks` | as | `[]` |  | Liens personnalisés (CSV) |
| `triggers` | as | `[]` |  | Triggers (CSV) |
| `triggers-lines` | i | `256` |  | Lignes analysées |
| `trigger-unlimit-lines` | b | `false` |  | Analyse sans limite |
| `use-tabs` | b | `false` |  | Onglets au lieu de la sidebar (redémarrage) |
| `tab-position` | enum | `top` | left, right, top, bottom | Position des onglets |

### A.2 Profil (56 clés)

La liste des profils et le profil par défaut sont dans `ProfilesList`
(`list`, `default`).

| Clé | Type | Défaut | Valeurs | Effet |
|---|---|---|---|---|
| `visible-name` | s | `Unnamed` |  | Nom affiché |
| `shortcut` | s | `disabled` |  | Raccourci du profil |
| `default-size-columns` | i | `80` | 16 à 511 | Largeur initiale |
| `default-size-rows` | i | `24` | 4 à 511 | Hauteur initiale |
| `cell-height-scale` | d | `1.0` | 1.0 à 2.0 | Espacement vertical |
| `cell-width-scale` | d | `1.0` | 1.0 à 2.0 | Espacement horizontal |
| `cursor-blink-mode` | enum | `system` | system, on, off | Clignotement du curseur |
| `cursor-shape` | enum | `block` | block, ibeam, underline | Forme du curseur |
| `text-blink-mode` | enum | `always` | never, focused, unfocused, always | Texte clignotant |
| `terminal-bell` | enum | `sound` | none, sound, icon, icon-sound | Cloche |
| `allow-bold` | b | `true` |  | Autoriser le gras |
| `bold-is-bright` | b | `true` |  | Gras en couleur vive |
| `rewrap-on-resize` | b | `true` |  | Recalculer les lignes au redimensionnement |
| `use-system-font` | b | `true` |  | Police système |
| `font` | s | `Monospace 12` |  | Police |
| `draw-margin` | i | `80` |  | Colonne de la marge |
| `background-transparency-percent` | i | `0` | 0 à 100 | Transparence du fond |
| `dim-transparency-percent` | i | `0` | 0 à 100 | Assombrissement sans focus |
| `foreground-color` | s | `#00FF00` |  | Texte |
| `background-color` | s | `#000000` |  | Fond |
| `cursor-colors-set` | b | `false` |  | Couleurs de curseur propres |
| `cursor-background-color` | s | `#000000` |  | Fond du curseur |
| `cursor-foreground-color` | s | `#ffffff` |  | Texte du curseur |
| `highlight-colors-set` | b | `false` |  | Couleurs de sélection propres |
| `highlight-background-color` | s | `#000000` |  | Fond de sélection |
| `highlight-foreground-color` | s | `#ffffff` |  | Texte de sélection |
| `palette` | as | `Tango (16 couleurs)` |  | 16 couleurs ANSI |
| `use-theme-colors` | b | `true` |  | Texte et fond du thème |
| `show-scrollbar` | b | `true` |  | Barre de défilement |
| `scrollback-lines` | i | `8192` |  | Lignes d'historique |
| `scrollback-unlimited` | b | `false` |  | Historique illimité |
| `scroll-on-keystroke` | b | `true` |  | Défiler à la frappe |
| `scroll-on-output` | b | `false` |  | Défiler à la sortie |
| `backspace-binding` | enum | `ascii-delete` | auto, ascii-backspace, ascii-delete, delete-sequence, tty | Touche Retour arrière |
| `delete-binding` | enum | `delete-sequence` | auto, ascii-backspace, ascii-delete, delete-sequence, tty | Touche Suppr |
| `cjk-utf8-ambiguous-width` | enum | `narrow` | narrow, wide | Largeur des caractères ambigus |
| `terminal-title` | s | `${id}: ${title}` |  | Modèle du titre |
| `select-by-word-chars` | s | `-,./?%&#:_` |  | Caractères inclus au double-clic |
| `exit-action` | enum | `close` | close, restart, hold | À la fin du processus |
| `login-shell` | b | `false` |  | Shell de connexion |
| `use-custom-command` | b | `false` |  | Utiliser la commande |
| `custom-command` | s | (vide) |  | Commande |
| `encoding` | s | `UTF-8` | 67 encodages | Encodage |
| `automatic-switch` | as | `[]` |  | Règles de changement automatique |
| `custom-hyperlinks` | as | `[]` |  | Liens personnalisés (CSV) |
| `triggers` | as | `[]` |  | Triggers (CSV) |
| `badge-text` | s | (vide) |  | Modèle du badge |
| `badge-color` | s | `#ffffff` |  | Couleur du badge |
| `badge-color-set` | b | `false` |  | Couleur de badge propre |
| `badge-position` | enum | `northeast` | northwest, northeast, southwest, southeast | Coin du badge |
| `badge-use-system-font` | b | `true` |  | Police système |
| `badge-font` | s | `Monospace 12` |  | Police du badge |
| `notify-silence-enabled` | b | `false` |  | Surveiller le silence par défaut |
| `notify-silence-threshold` | i | `0` |  | Seuil de silence (s) |
| `bold-color` | s | `#ffffff` |  | Couleur du gras |
| `bold-color-set` | b | `false` |  | Couleur de gras propre |

## Annexe B : actions et raccourcis par défaut

86 raccourcis. `disabled` : l'action existe, sans raccourci. Le nom est aussi
celui qu'attend `--action`.

| Action | Défaut |
|---|---|
| `app-new-window` | `<Shift><Ctrl>N` |
| `app-new-session` | `<Shift><Ctrl>T` |
| `app-preferences` | `disabled` |
| `app-shortcuts` | `disabled` |
| `win-view-sidebar` | `F12` |
| `win-switch-to-session-0` à `-9` (0 = dixième) | `<Ctrl><Alt>0` à `<Ctrl><Alt>9` |
| `win-switch-to-next-session` | `<Ctrl>Page_Down` |
| `win-switch-to-previous-session` | `<Ctrl>Page_Up` |
| `win-reorder-previous-session` | `<Ctrl><Shift>Page_Up` |
| `win-reorder-next-session` | `<Ctrl><Shift>Page_Down` |
| `win-fullscreen` | `F11` |
| `session-synchronize-input` | `disabled` |
| `session-close` | `<Shift><Ctrl>Q` |
| `session-name` | `disabled` |
| `session-open` | `<Shift><Ctrl>o` |
| `session-save` | `<Shift><Ctrl>s` |
| `session-save-as` | `disabled` |
| `session-switch-to-terminal-0` à `-9` (0 = dixième) | `<Alt>0` à `<Alt>9` |
| `session-switch-to-terminal-up` | `<Alt>Up` |
| `session-switch-to-terminal-down` | `<Alt>Down` |
| `session-switch-to-terminal-left` | `<Alt>Left` |
| `session-switch-to-terminal-right` | `<Alt>Right` |
| `session-resize-terminal-up` | `<Shift><Alt>Up` |
| `session-resize-terminal-down` | `<Shift><Alt>Down` |
| `session-resize-terminal-left` | `<Shift><Alt>Left` |
| `session-resize-terminal-right` | `<Shift><Alt>Right` |
| `session-add-right` | `<Ctrl><Alt>r` |
| `session-add-down` | `<Ctrl><Alt>d` |
| `session-add-auto` | `<Ctrl><Alt>a` |
| `session-switch-to-next-terminal` | `<Ctrl>Tab` |
| `session-switch-to-previous-terminal` | `<Ctrl><Shift>Tab` |
| `terminal-find` | `<Ctrl><Shift>f` |
| `terminal-find-next` | `<Ctrl><Shift>g` |
| `terminal-find-previous` | `<Ctrl><Shift>h` |
| `terminal-layout` | `disabled` |
| `terminal-close` | `<Shift><Ctrl>W` |
| `terminal-maximize` | `<Shift><Ctrl>X` |
| `terminal-profile-preference` | `disabled` |
| `terminal-read-only` | `disabled` |
| `terminal-reset` | `disabled` |
| `terminal-reset-and-clear` | `disabled` |
| `terminal-copy` | `<Ctrl><Shift>c` |
| `terminal-copy-as-html` | `disabled` |
| `terminal-paste` | `<Ctrl><Shift>v` |
| `terminal-paste-primary` | `<Shift>Insert` |
| `terminal-advanced-paste` | `disabled` |
| `terminal-select-all` | `<Ctrl><Shift>a` |
| `terminal-unselect-all` | `disabled` |
| `terminal-zoom-in` | `<Ctrl>plus` |
| `terminal-zoom-out` | `<Ctrl>minus` |
| `terminal-zoom-normal` | `<Ctrl>0` |
| `terminal-save` | `disabled` |
| `terminal-insert-number` | `disabled` |
| `terminal-insert-password` | `disabled` |
| `terminal-title-style` | `disabled` |
| `terminal-select-bookmark` | `<Ctrl><Shift>b` |
| `terminal-add-bookmark` | `disabled` |
| `terminal-scroll-up` | `<Ctrl><Shift>Up` |
| `terminal-scroll-down` | `<Ctrl><Shift>Down` |
| `terminal-page-up` | `<Shift>Page_Up` |
| `terminal-page-down` | `<Shift>Page_Down` |
| `terminal-monitor-silence` | `disabled` |
| `terminal-sync-input-override` | `disabled` |
| `terminal-file-browser` | `disabled` |
| `terminal-next-prompt` | `disabled` |
| `terminal-previous-prompt` | `disabled` |
| `terminal-toggle-margin` | `<Ctrl><Alt>m` |
| `nautilus-open` | `<Ctrl><Alt>t` |

**Actions sans réglage de raccourci** : `app-about`, `app-quit`,
`app-activate-session`, `app-activate-terminal`, `terminal-open-link`,
`terminal-copy-link`, `terminal-encoding-select`, `terminal-encoding-preference`,
`terminal-profile-select` (raccourci porté par le profil).

**Raccourcis fixes** : `Ctrl+Maj+Inser` colle et `Maj+Inser` colle la sélection
primaire, en plus des raccourcis réglés.
