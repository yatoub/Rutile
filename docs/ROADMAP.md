# Roadmap

> **État réel au 2026-12-25 : série v0.14** (version exacte : badge Release
> du README / `CHANGELOG.md` / fenêtre « À propos », jamais en dur ici).
> La parité avec Tilix a largement été atteinte (voir ✅ ci-dessous). Ce
> document couvre **ce qui manque encore** pour la **parité fonctionnelle**
> avec Tilix, priorisé par **lots** livrables et testables
> séparément, avec une taille relative par lot.
>
> Analyse comparative Tilix ↔ Rutile refaite le 2026-11-03 contre le repo D
> de Tilix (dépôt voisin `../tilix`), delta validé le
> 2026-11-08, puis refait et élargi à l'UI/UX le 2026-12-25, avec la
> **1.0.0 comme cible : remplacer Tilix**. **Le quake mode est
> volontairement écarté** (ni repris ni planifié : tension forte avec le
> Wayland-first de GTK4/libadwaita, et pas de demande d'usage).
> Ce document part du principe que les 4 piliers (split + broadcast +
> sessions + thème) sont stables et utilisés au quotidien.

## ✅ Déjà livré (v0.1 → v0.14)

Le socle de parité Tilix est **codé, testé et utilisé au quotidien**. La
liste complète des livraisons est dans `CHANGELOG.md` ; voici l'état
réel consolidé à la série **v0.14**.

### 4 piliers (v0.1) — stable et utilisé au quotidien

- [x] Fenêtre GTK4/libadwaita, `vte4::Terminal`
- [x] `split_tree.rs` (GTK-free) : arbre binaire de splits + `pane_view.rs`
  en `GtkPaned` imbriqués ; split H/V au clavier, **ratio conservé après
  drag**, navigation directionnelle entre panes
- [x] `broadcast.rs` (GTK-free) : saisie synchronisée par session,
  opt-out par pane
- [x] Sessions multiples (`AdwTabView`), sidebar avec vignettes live,
  détachement en nouvelle fenêtre ; raccourcis configurables (`keymap.rs`
  → TOML)
- [x] Thème Catppuccin (Mocha sombre par défaut, Latte clair) via
  `gtk::CssProvider`

### Profils, palettes & persistance (v0.3 / Phase 1)

- [x] `Profile` + `ColorScheme` TOML (`profiles.toml`, `schemes/*.toml`),
  11 palettes (9 Tilix + Mocha/Latte)
- [x] **Profondeur des profils** : commande perso + args, login shell,
  `exit_action` (close/restart/hold), font/cell scale, curseur, scrollback
  (défaut 8192), cloche, scroll on output/keystroke, 16 couleurs +
  cursor/highlight/bold + `bold_is_bright`, **badge**, **switch auto de
  profil** (`user@host:dir`, réévalué à l'OSC 7, logique testée GTK-free)
- [x] Persistance de session (`session/persist.rs` TOML, auto-save/restore)
- [x] Éditeur de profil à onglets (General / Command / Color / Scrolling)

### UX terminal (v0.4–0.6 / Phases 2–3, & 5 pour encodage/insert)

- [x] **Recherche** in-terminal (PCRE2, overlay, Ctrl+Shift+F)
- [x] **Hyperliens** : OSC 8 + URLs nues + chemins fs, hover + Ctrl+Click,
  whitelist de schemes
- [x] **Titres** live avec templates (`${title}/${id}/${directory}/${host}
  /${user}`), rename pane/session
- [x] **Notifications** de fond (cloche + silence via poll `/proc`)
- [x] Confirmation de fermeture quand un process est au premier plan
  (5 points de fermeture, `prompt_on_close_with_process` défaut `true`)
- [x] **Encodage par profil** (onglet Compatibility, 221 encodages ICU)
- [x] Copy-as-HTML, paste avancé, margin guide 80 cols, copy-on-select,
  menu contextuel (sous-ensemble de Tilix, voir Lot 2),
  **unsafe-paste-alert**, **insert number**, **focus au survol**

### Appearance (Phase 2) ✅

- [x] Variant de thème System/Light(**Latte**)/Dark(**Mocha**, défaut)
- [x] Transparence de fond par profil, **image de fond** + modes, style de
  fenêtre (normal/hide-toolbar/borderless), position sidebar,
  poignées larges, “title show when single”

### CLI (Phase 3) ✅

- [x] `src/cli.rs` (clap) : `-w/-p/-t/-s/-e/-x/-a/--geometry/--maximize/
  --minimize/--full-screen/--new-window/--new-tab/--preferences/
  --new-process` (testé sans GTK) ; redirection des arguments + cwd vers
  l'instance en cours ; modes d'activation (parité `new-instance`)

### Signets crud + DnD sidebar (Phase 4) ✅

- [x] **Signets** commandes avec dossiers imbriqués (TOML, logique testée
  GTK-free), éditeur + picker, Ctrl+Shift+B / Ctrl+Alt+Shift+B
- [x] **DnD sidebar** : réordonner les sessions, lâcher hors fenêtre pour
  détacher (réutilise `detach_session`)

### Paste avancé complet + triggers (Phase 5) ✅

- [x] **Paste avancé complet** (`terminal/paste.rs` testé) : nettoyage,
  alerte sûre (sudo + saut de ligne), onglet (tabs/CRLF) avec choix mémorisés
- [x] **Insert number** (`Action::InsertNumber`, Ctrl+Shift+Alt+N) — chaque
  pane synchronisé tape son propre numéro
- [x] **Triggers regex→action complets** (`terminal/triggers.rs` + PR 1
  actions passives, PR 2 actions actives, changelog v0.12/v0.13) :
  MOTEUR par ligne logique + déduplication (plus robuste que le repère
  Tilix), actions passives (état/titre/badge/changement de profil/
  notification/cloche) **et actives** (envoyer texte / exécuter commande /
  lancer un process), éditeur global + par profil, aplicables en direct

### i18n + outillage + packaging (Phase 6 réalisée, partielle) ✅

- [x] **i18n maison** compiled dans le binaire (`src/i18n.rs`, `build.rs` +
  polib) : `tr()/trn()/tr_args()/n_()`, langue via `LANGUAGE`/`LC_ALL`/
  `LC_MESSAGES`/`LANG` ; **`po/fr.po` (286 chaînes)** + anglais source.
  Autres langues : voir Lot 6
- [x] CI (fmt + clippy `-D warnings` + test + deny + megalinter), scorecard,
  coverage (codecov), MSRV (rust 1.92)
- [x] Conventional Commits + release-plz automatisé, CHANGELOG
- [x] Packaging : AUR (`rutile` source + `rutile-bin`), `.deb`, `.rpm`,
  binaire standalone, `SHA256SUMS.txt`, provenance SLSA
- [x] Sécurité : dependabot, secret scanning, pinning SHA des actions,
  megalinter sécurité, politique `SECURITY.md`

---

## 🔭 Delta restant — ce qui manque pour la 1.0.0

**Objectif de la 1.0.0 : remplacer Tilix au quotidien.** Un utilisateur
Tilix doit pouvoir importer sa configuration, retrouver ses gestes et
désinstaller Tilix, aux écarts assumés près (« Hors périmètre »).

Comparaison refaite le 2026-12-25 par lecture du code des deux projets
(Tilix `master` du 2026-06-30), en passant en revue **chaque clé** du schéma
GSettings, chaque action, menu et option de ligne de commande. Le détail est
dans la [matrice de parité](#matrice-de-parité), qui fait foi en cas de doute.

Les bugs marqués **[reproduit]** ont été observés dans une vraie fenêtre
Rutile (affichage virtuel `gtk4-broadwayd`) ; les autres viennent de la
lecture du code et restent à confirmer.

Le moteur (profils, triggers, collage avancé, CLI) est proche de Tilix ;
l'écart restant est surtout dans l'**UI/UX** : actions, menus, barre de
titre des panes, déplacement des terminaux à la souris, et reprise d'une
configuration Tilix existante.

| Lot | Contenu | Taille | Dépend de | Pour la 1.0.0 |
|---|---|---|---|---|
| **0** | Bugs du quotidien et tests GTK | M | — | Oui |
| **0 ter** | Fondations | L | — | Oui |
| **0 bis** | Sessions au format JSON de Tilix | M | 0 ter | Oui |
| **1** | Actions de terminal manquantes | M | 0 ter (registre d'actions) | Oui |
| **2** | Interface : menus, barres, titres, sidebar | L | 1 ; 0 bis pour les options de disposition | Oui |
| **3** | Déplacer les terminaux | L | 0 bis (profil par pane) | Oui |
| **4** | Préférences et profils | M | 0 ter | Oui |
| **5** | Assistants : liens, signets, encodage, mots de passe | L | 0 ter, 2 | Oui |
| **6** | Intégration système | M | 0 ter, 1 | En partie |
| **7** | Migration depuis Tilix | M | en deux temps : 0 bis, 1, 4, puis 5 | Oui |
| **8** | Stabilisation et sortie | M | tous | Oui |
| **9** | Long terme : indépendance vis-à-vis de GNOME | XL | 8 | Non, version finale |

Tailles relatives (S/M/L), pas des durées. **Ordre conseillé** : 0, 0 ter,
1, 0 bis, 2, 4, 3, 6, 7 (première partie), 5, 7 (fin), 8. Chaque lot se
publie seul, en plusieurs PR.

Règles pour que les lots restent indépendants :

- une fonction et **son réglage** sont livrés dans le même lot ;
- un menu n'affiche que ce qui existe : chaque lot y ajoute ses entrées ;
- **pas de nouvelle dépendance à GNOME** : préférer les standards
  freedesktop et les portails, et isoler ce qui est propre à un bureau
  (prépare le lot 9) ;
- le lot 3 peut passer avant le lot 2 si perdre des processus au détachement
  gêne au quotidien.

### Étapes

1. **Usage personnel** (lots 0, 0 ter, 1, 0 bis, 2, 4) : l'essentiel d'une
   journée Tilix, configuration refaite à la main.
2. **Bêta publique** (+ 3, 6, première partie de 7) : un utilisateur Tilix
   importe ses profils, palettes et raccourcis.
3. **1.0.0** (+ 5, fin de 7, 8).
4. **Version finale** (+ 9) : indépendante de l'environnement de bureau.

Si le périmètre doit être réduit, couper dans cet ordre : navigation entre
prompts, import des mots de passe, rattachement d'une session, éditeur de
palette. Ne pas couper : les lots 0 et 0 ter, les sessions JSON, l'import des
profils et des raccourcis.

### Faisabilité

Versions visées : GTK 4.14, libadwaita 1.5, VTE 0.76 (Ubuntu 24.04).

| Point risqué | Verdict |
|---|---|
| Déplacer un terminal vivant entre deux fenêtres (3) | **Essayé, fonctionne** : `AdwTabView::transfer_page` garde le processus, l'écran et le shell. Reste le câblage Rutile |
| Terminal en lecture seule (1) | **Essayé, fonctionne** : `set_input_enabled(false)` bloque aussi `feed_child`, donc la synchro et les triggers |
| Clic droit et programmes en mode souris (2) | API standard depuis VTE 0.76 (`setup-context-menu`) : passer la feature `vte4` à `v0_76`, à valider en CI |
| Déposer un fichier ou du texte (3) | VTE pour GTK4 ne le gère pas : à écrire avec `GtkDropTarget`, sans difficulté connue |
| Zoom, silence, enregistrer la sortie, reset, souris masquée, Backspace/Delete | API présentes dans VTE |
| Accélérateurs GTK avec le focus dans VTE (0 ter) | **À essayer en premier** : tout le registre d'actions en dépend. Repli : garder la capture actuelle et comparer les touches physiques |
| Filtrer les réponses automatiques (0) | Pas d'API : reconnaître leurs séquences, sans bloquer flèches et touches de fonction |
| Signaux du shell (6) | VTE 0.78 ou plus : optionnel, détecté à l'exécution |
| Lire la configuration Tilix (7) | GSettings exige le schéma, absent si Tilix est désinstallé : passer par `dconf dump`, ou un fichier exporté par l'utilisateur |
| Encodages (5) | Marchent, mais `set_encoding` est déprécié par VTE : ne pas investir au-delà de la parité |
| Mots de passe (5) | `oo7` à valider au début du lot |

---

## Lot 0 — Bugs du quotidien

- [ ] **Tests GTK automatisés** (M, en premier) : `gtk4-broadwayd` sous
  `dbus-run-session` permet d'ouvrir une vraie fenêtre sans écran. Y mettre
  un test par bug ci-dessous, d'abord en local puis en CI.
- [ ] **Notifications perdues sous GNOME** (S) : l'application s'appelle
  `dev.rutile.Rutile` mais son fichier s'installe sous `rutile.desktop`. GNOME
  Shell cherche `dev.rutile.Rutile.desktop` et rejette la notification s'il ne
  le trouve pas. Renommer le fichier partout (`.deb`, `.rpm`, AUR) ; l'icône
  sous Wayland et l'activation D-Bus en dépendent aussi.
- [ ] **Dossier perdu au split** (S) **[reproduit]** : un split ou une
  nouvelle session s'ouvre dans le dossier où **Rutile** a été lancé, pas
  dans celui du terminal courant (Tilix : `currentLocalDirectory`). Quand le
  shell n'envoie pas OSC 7, se rabattre sur `/proc/<pid>/cwd` — ce qui évite
  aussi l'avertissement « VTE mal configuré » de Tilix. La sauvegarde de
  session dépend du même OSC 7 et profite du même repli.
- [ ] **Focus volé** (S) **[reproduit]** : quand un pane *en arrière-plan* se
  termine, le focus saute au premier pane de la session, et la frappe en
  cours part dans un autre terminal. Ne rien changer si le pane fermé
  n'avait pas le focus ; sinon revenir au dernier utilisé (Tilix :
  `mruTerminals`).
- [ ] **Saisie synchronisée** (S) **[reproduit]** : les réponses automatiques
  du terminal (position du curseur `ESC[6n`, attributs `ESC[c`) sont
  diffusées aux autres panes, qui les reçoivent comme du texte tapé. Tilix
  n'en filtre que deux, en dur (son bug #888) : viser un filtre général.
- [ ] **`-e` avec arguments** (S) **[reproduit]** : `rutile -e ls -l` est
  refusé, seul `rutile -e "ls -l"` passe. Beaucoup de lanceurs utilisent la
  première forme ; l'accepter comme `-x`.
- [ ] **« Commande terminée » à tort** (M) : la détection suit le temps CPU
  **du shell**, qui ne compte pas ses enfants en cours. Une commande longue
  et muette est donc annoncée finie alors qu'elle tourne. Utiliser le groupe
  de processus au premier plan (`tcgetpgrp`, déjà dans `confirm_close.rs`),
  et les signaux du shell quand VTE les fournit (voir lot 6).
- [ ] **Collage au clic milieu et `Shift+Insert`** (S) : gérés par VTE, ils
  contournent l'alerte de collage dangereux et le nettoyage. Les reprendre
  sans réintroduire le double collage (issue #39).
- [ ] **Bouton maximiser** (S) : splitter au clavier annule la maximisation,
  mais l'icône du pane reste sur « Restaurer ».
- [ ] **Accents / touches mortes** (S, issue #103) : cassés avec la méthode
  de saisie par défaut (signalé sous KDE) ; correctif annoncé par un
  contributeur.
- [ ] **Taille de fenêtre** (S) : `window_width`/`window_height` sont
  sauvegardés mais jamais relus (900×600 en dur). Restaurer aussi l'état
  maximisé (Tilix : option `window-save-state`).

**Vérification** : chaque bug corrigé a son test.

---

## Lot 0 ter — Fondations

- [ ] **Configuration partagée** (M) : chaque fenêtre charge ses propres
  `Preferences`/`ProfileStore`/`Keymap` et `save()` réécrit tout le
  fichier, donc deux fenêtres peuvent s'écraser. À remonter au niveau
  application.
- [ ] **Fichiers de configuration sûrs** (S) : un TOML illisible est remplacé
  en silence par les défauts, puis **écrasé** au premier réglage modifié.
  Garder une copie, prévenir l'utilisateur, et écrire de façon atomique
  (fichier temporaire puis renommage).
- [ ] **Profils appliqués en direct** (M) : modifier un profil ne touche pas
  les terminaux ouverts (seuls les triggers sont rechargés).
- [ ] **Registre d'actions unique** (M) : menus, boutons et raccourcis
  passent par les mêmes actions (Tilix : `GAction`). Une action doit
  pouvoir exister **sans raccourci**, ce que `Keymap` ne permet pas.
- [ ] **Raccourcis dépendants du clavier** (M) **[reproduit]** : la table
  compare le caractère produit. `Ctrl+Shift+1` ne marche pas en QWERTY (la
  touche donne `!`), et Verr. Maj. désactive tous les `Ctrl+Shift+lettre`. À
  traiter avec le registre d'actions (accélérateurs GTK).

**Vérification** : deux fenêtres modifient des réglages différents sans se
les perdre ; les raccourcis marchent en QWERTY et avec Verr. Maj. ;
un changement de police s'applique aux terminaux ouverts.

---

## Lot 0 bis — Sessions au format JSON de Tilix

Import **et** export compatibles avec les fichiers de session Tilix (arbre
`Session` / `Paned` / `Terminal`, presque identique à `SplitTree`).

| Champ Tilix | Côté Rutile |
|---|---|
| `orientation`, `ratio`, `child1`/`child2` | Correspondance directe ; `position` en secours pour les vieux fichiers sans `ratio` |
| `directory`, `name` | Déjà présents |
| `profile` (par terminal) | Un seul profil par session aujourd'hui : à étendre. UUID Tilix inconnu → profil par défaut + avertissement |
| `synchronizedInput` (par session **et** par terminal) | Groupe commun à toute la fenêtre, exclusion par pane non sauvegardée : à passer par session et à enregistrer |
| `maximized`, titre, badge, commande et lecture seule par terminal | Absents : à ajouter |

- [ ] **Modèle de session enrichi** : profil, titre, badge, commande, lecture
  seule, exclusion de synchro et état maximisé par pane, synchro par session
  (`#[serde(default)]` pour relire les fichiers existants).
- [ ] **`session/tilix_json.rs`**, sans GTK : lecture et écriture, testées en
  aller-retour et sur de vrais fichiers Tilix. Dépendance : `serde_json`.
- [ ] **Enregistrer** en JSON (« Enregistrer » et « Enregistrer sous ») ;
  **ouvrir** JSON et anciens TOML, y compris avec `rutile -s`, **répétable**
  comme dans Tilix. La sauvegarde automatique reste en TOML.
- [ ] **Ouvrir ajoute** la session aux autres, comme Tilix : aujourd'hui
  toutes les sessions en cours sont fermées sans confirmation.
- [ ] **Erreurs visibles** dans l'interface (aujourd'hui `eprintln!`).
- [ ] **Sécurité** : un fichier peut contenir des commandes à lancer. Les
  montrer et demander confirmation avant exécution.

Un fichier Tilix contient **une** session, un TOML Rutile **toute la
fenêtre** : l'export porte sur la session courante, ou produit un fichier
par session. Tilix lit les champs par nom : des champs propres à Rutile
peuvent être ajoutés sans l'empêcher d'ouvrir le fichier.

**Vérification** : un fichier enregistré par Tilix s'ouvre dans Rutile avec
la même disposition, et inversement.

---

## Lot 1 — Actions de terminal manquantes

- [ ] **Affichage** : zoom avant/arrière/normal, option Ctrl+molette, plein
  écran, défilement par ligne et par page.
- [ ] **Terminal** : lecture seule, reset, reset et effacer (diffusés aux
  panes synchronisés), enregistrer la sortie, ouvrir le dossier courant.
- [ ] **Surveillance du silence** par terminal, à activer à la demande, avec
  un défaut par profil (`notify-silence-enabled`). Tilix prévient quand la
  sortie **reprend** après un silence, Rutile quand elle s'arrête.
- [ ] **Navigation** : terminal 1 à 10, suivant/précédent, split
  automatique, session 10, réordonner les sessions.
- [ ] **Au clavier** : maximiser un pane, tout sélectionner/désélectionner,
  coller la sélection primaire, afficher la sidebar, nouvelle
  fenêtre, ouvrir/enregistrer une session, modifier le profil courant.
- [ ] **Saisie synchronisée à la demande** (S, prioritaire) : un raccourci
  l'active et la désactive pour la session courante (l'état est commun à
  toute la fenêtre aujourd'hui : le passer par session ici, le lot 0 bis
  s'en servira). Seul le menu contextuel permet de l'activer ;
  `Ctrl+Shift+S` ne fait qu'exclure un pane.
  Proposition : `Ctrl+Shift+S` pour la session, `Ctrl+Shift+Alt+S` pour
  l'exclusion, en convertissant les `keybindings.toml` existants.
  - **Jamais active par défaut** : ni dans une nouvelle session, ni au
    démarrage. Aujourd'hui la restauration automatique la réactive si elle
    l'était à la fermeture. Seule l'ouverture explicite d'un fichier de
    session peut la rétablir.
  - **Discrète quand elle est coupée** : une seule entrée à cocher dans les
    menus au lieu des deux lignes actuelles, aucun bouton dans les panes. Bien
    visible quand elle est active.
- [ ] **`Ctrl+C` intelligent** : affecté à « Copier », il copie s'il y a une
  sélection et interrompt le programme sinon (Tilix le fait).
- [ ] **Recherche** : options casse, mot entier, regex et boucle, avec leurs
  valeurs par défaut réglables ; raccourcis résultat suivant/précédent ;
  erreur visible si le motif est invalide. Aujourd'hui tout est traité comme
  une regex sensible à la casse et l'erreur est silencieuse.

**Vérification** : fermer Rutile avec la synchro active puis le relancer
donne une saisie non synchronisée ; le zoom ne casse pas la disposition ;
un pane en lecture seule refuse la saisie, y compris synchronisée.

---

## Lot 2 — Interface

- [ ] **Titre de pane** : menu déroulant (profils, recherche, lecture seule,
  signets… ; encodage et mots de passe s'y ajoutent au lot 5), double-clic pour
  maximiser, clic milieu pour fermer (option), icônes lecture seule et nouvelle
  sortie, styles normal/réduit/masqué (`terminal-title-style`), option
  Ctrl+clic pour renommer.
- [ ] **Options de disposition** par terminal (Tilix : « Layout Options ») :
  titre, badge et commande propres à ce terminal, enregistrés avec la
  session.
- [ ] **Menu contextuel** : ouvrir/copier le lien, sous-menus, raccourcis
  affichés, touche Menu ; maximiser et fermer quand le titre est masqué.
- [ ] **Clic droit et programmes en mode souris** (`vim`, `htop`) : vérifier
  que le programme reçoit bien le clic, comme dans Tilix.
- [ ] **Icônes de split** (S, faisable sans attendre le reste du lot) : deux
  icônes façon Tilix (ajouter à droite / en bas) à la place des textes
  « Split ↔ » et « Split ↕ », dans la barre d'outils et, côte à côte, dans le
  menu contextuel. Adwaita n'en a pas d'équivalent : dessiner deux icônes
  symboliques embarquées dans le binaire, avec infobulle et nom accessible.
- [ ] **Barre d'outils** : compteur de sessions « 1 / 3 », boutons nouvelle
  session et recherche. Infobulles tirées de la table de raccourcis
  (`Ctrl+Shift+O` écrit en dur aujourd'hui).
- [ ] **Menu principal** : nouvelle fenêtre, enregistrer, renommer la
  session, synchroniser la saisie, raccourcis.
- [ ] **Sidebar** : numéro et compteur de notifications par session,
  navigation au clavier.
- [ ] **Titres** : modèles réglables pour l'application, la session et le
  terminal, ce dernier par profil (« Session N » et « Rutile » aujourd'hui).
- [ ] **Variables de titre** : il en manque 16 — `${iconTitle}`, `${process}`,
  `${columns}`, `${rows}`, `${hostname}`, `${username}`, `${appName}`,
  `${sessionName}`, `${sessionNumber}`, `${sessionCount}`,
  `${terminalCount}`, `${terminalNumber}`, `${activeTerminalTitle}` et
  `${status.*}`. Garder `${host}`/`${user}` comme alias. Attention :
  `${id}` est le numéro du terminal dans Tilix, un identifiant interne ici.
- [ ] **Fermeture** : la confirmation liste les programmes en cours et propose
  « ne plus demander ».
- [ ] **Divers** : assombrissement des panes inactifs (réglable par profil),
  fenêtre des raccourcis, vraie icône d'application (les icônes de Tilix sont
  en LGPL/CC-BY-SA : en dessiner une plutôt que la reprendre).

**Vérification** : chaque commande est accessible à la souris, même barre
d'outils et titres de panes masqués.

---

## Lot 3 — Déplacer les terminaux

- [ ] **Préalable** : `PaneId` et `SessionId` repartent de 0 dans **chaque
  fenêtre** **[reproduit]**, et le câblage des panes (`context_menu::attach`)
  capture la fenêtre et la session d'origine. Rendre les identifiants uniques
  dans tout le processus et recâbler un pane déplacé. Sans cela, déposer une
  session sur la sidebar d'une autre fenêtre peut déjà y déplacer la mauvaise.
- [ ] **Glisser un pane** par son titre (ou Alt+glisser dans le terminal,
  utile quand le titre est masqué) vers un bord d'un autre pane, une autre
  session ou une nouvelle fenêtre. Logique d'arbre dans `split_tree.rs`,
  testée sans GTK.
- [ ] **Détacher une session sans la tuer** : aujourd'hui des shells neufs
  sont relancés et les anciens fermés sans confirmation, donc un `ssh` ou
  un `vim` en cours est perdu. Déplacer les widgets vivants.
- [ ] **Rattacher une session** en la déposant dans une autre fenêtre.
- [ ] **Déposer un fichier** (chemin quoté pour le shell) ou du texte dans un
  terminal. Le texte passe par l'alerte de collage dangereux.

**Vérification** : un `vim` ouvert survit à un déplacement de pane et à un
détachement de session.

---

## Lot 4 — Préférences et profils

- [ ] **Profil** : taille par défaut, colonne de la marge (80 en dur), touches
  Backspace/Delete, raccourci dédié.
- [ ] **Couleurs** : éditeur de palette, texte et fond personnalisés, couleurs
  du thème, import et export (fichiers à la main aujourd'hui).
- [ ] **Général** : masquer la souris pendant la saisie, demander le nom et le
  profil à la création d'une session, confirmer la fermeture de plusieurs
  sessions et la suppression d'un profil, notification de fin de commande
  séparée de la cloche, barre de défilement superposée ou non.
- [ ] **Raccourcis** : désactiver un raccourci ou tous, réinitialiser, avertir
  d'un conflit (l'ancien raccourci est retiré sans prévenir), préréglage
  « Tilix ».

**Vérification** : chaque réglage s'applique aux terminaux ouverts et
survit à un redémarrage.

---

## Lot 5 — Assistants

- [ ] **Hyperliens personnalisés** (regex → commande), globaux et par profil.
  Garder la liste blanche de schémas et découper les arguments **avant**
  substitution, comme les triggers (Tilix passe par un shell).
- [ ] **Détection d'URL élargie** (`ftp`, `sftp`, courriel, `www.` sans
  schéma…). Refuser un lien `file://` qui désigne une autre machine.
- [ ] **Signets chemin et SSH** (protocole, hôte, port, utilisateur,
  paramètres), réorganisation par glisser-déposer.
- [ ] **Encodage** : liste globale proposée et choix par terminal. Remplace la
  page « Coming later » des préférences.
- [ ] **Mots de passe** via le Secret Service, action « insérer un mot de
  passe » (option : suivi d'Entrée) et trigger associé. Stockage pressenti :
  `oo7` (Rust pur, sans dépendance native), à valider au début du lot.

**Vérification** : changer l'encodage d'un terminal n'affecte que lui ; un
mot de passe enregistré s'insère par l'action et par un trigger.

---

## Lot 6 — Intégration système

### Pour la 1.0.0

- [ ] **Notifications** : un clic ramène au bon terminal (`activate-terminal`
  dans Tilix) ; notification avec le code de retour quand le shell le donne.
- [ ] **Signaux du shell** : essai technique d'abord. Tilix dépend d'un **VTE
  patché**, mais le VTE **standard** annonce depuis la 0.78 le prompt, le
  début et la fin d'une commande (`vte.shell.precmd`, `preexec`,
  `postexec`). Ubuntu 24.04 livre une version plus ancienne : détecter à
  l'exécution, **sans relever** la feature `v0_72`, et garder un repli.
- [ ] **Navigation entre prompts** (si l'essai est concluant) : absente
  proprement quand VTE est trop ancien.
- [ ] **Terminal par défaut** : fichier `.desktop` complété (`StartupNotify`,
  actions nouvelle fenêtre/session/préférences, activation D-Bus),
  alternative `x-terminal-emulator` dans le `.deb`, essai avec
  `xdg-terminal-exec`.
- [ ] **Extension Nautilus** « Ouvrir dans Rutile » (`rutile -w <dir>`), y
  compris pour un dossier distant (`ssh`).
- [ ] **Ligne de commande** : `--focus-window`, `--window-style`, et `-a` avec
  n'importe quelle action (il n'accepte que les 5 modes d'ouverture).
  Accepter les noms d'actions Tilix (`session-add-right`, `app-new-window`…)
  pour ne pas casser les scripts.
- [ ] **Environnement** : variables de proxy GNOME, `PWD` pour les liens
  symboliques, identifiant de terminal (`RUTILE_ID`, équivalent de
  `TILIX_ID`) avec lequel `-a` sait depuis quel terminal il est appelé.
- [ ] **Distribution** : page de manuel, metainfo.

### Après la 1.0.0

- [ ] **Flatpak** : lancer le shell de l'hôte demande un chantier dédié
  (environ 300 lignes dans Tilix).
- [ ] **Autres langues** : après les lots 1 à 5, qui ajoutent beaucoup de
  texte.

### i18n

- Le moteur et le français sont livrés (286 chaînes sur 286, PR #98).
- **En continu** : chaque lot livre ses chaînes et leur traduction française
  dans la même PR (`scripts/update-po.sh`).
- Tilix a 47 catalogues, mais seules 89 de nos 287 entrées correspondent
  exactement (vérifié en `de`, `es`, `it`, `pt_BR`) : une amorce d'environ
  30 %, à relire.
- **Licence à vérifier avant toute reprise** : Tilix est en MPL-2.0, Rutile
  en MIT.

**Vérification** : cliquer une notification ouvre le bon terminal ; les
commandes `tilix …` d'un script marchent en remplaçant le nom du programme ;
`man rutile` fonctionne.

---

## Lot 7 — Migration depuis Tilix

Sans lui, remplacer Tilix oblige à tout reconfigurer à la main.

Deux temps : profils, palettes, raccourcis, triggers et sessions d'abord ;
hyperliens, signets et mots de passe après le lot 5.

- [ ] **Import en un clic**, proposé au premier lancement si une
  configuration Tilix existe, et disponible ensuite dans les préférences.
  Lecture seule côté Tilix, aperçu avant d'écrire, rapport de ce qui n'a pas
  pu être repris.
- [ ] **Profils et réglages** : lus par `dconf dump /com/gexperts/Tilix/`, même
  si Tilix est désinstallé, ou depuis ce même export en fichier. dconf ne
  stocke que les valeurs modifiées : les autres prennent le défaut **de
  Tilix**, pas celui de Rutile.
- [ ] **Identifiants** : garder la correspondance UUID Tilix → profil Rutile,
  pour que les sessions JSON (lot 0 bis) retrouvent leur profil.
- [ ] **Palettes** : lire les `schemes/*.json` de Tilix (utilisateur et
  système) tels quels.
- [ ] **Raccourcis, triggers, hyperliens** : convertis vers le registre
  d'actions. Les commandes importées sont montrées avant d'être activées.
- [ ] **Signets** (`bookmarks.json`), dossiers compris.
- [ ] **Mots de passe** : relire les entrées Tilix du Secret Service, sur
  demande explicite.
- [ ] **Guide de migration** : correspondances, écarts assumés, équivalents.

Logique de conversion sans GTK, testée sur des exports dconf anonymisés.

**Vérification** : une configuration Tilix réelle donne dans Rutile les mêmes
couleurs, polices, raccourcis et profils, sans retouche.

---

## Lot 8 — Stabilisation et sortie de la 1.0.0

- [ ] **Matrice de parité** : plus aucun ❌ ni 🟡 hors de ceux prévus après la
  1.0.0.
- [ ] **Formats figés** : numéro de version dans chaque fichier TOML, et test
  de relecture des fichiers de la série 0.x. Une action inconnue dans
  `keybindings.toml` ne doit plus faire perdre toute la table.
- [ ] **Usage réel** : quelques semaines avec Tilix désinstallé, sous GNOME et
  KDE, Wayland et X11, sans bug bloquant.
- [ ] **Performance** : comparer avec Tilix le démarrage, la mémoire à 20
  terminaux et une sortie massive. Rutile relève aussi le CPU de chaque
  terminal toutes les 2 secondes : mesurer.
- [ ] **Accessibilité** : navigation complète au clavier, noms des boutons à
  icône pour les lecteurs d'écran.
- [ ] **Documentation** : README (il annonce encore des chantiers terminés et
  le quake mode), `GUIDELINE.md`, captures d'écran.
- [ ] **Version** : release-plz reste en 0.x tout seul ; fixer `1.0.0` à la
  main dans `Cargo.toml` pour cette sortie.

---

## Lot 9 — Long terme : indépendance vis-à-vis de GNOME

**Objectif de la version finale : Rutile ne dépend d'aucun environnement de
bureau.** Même niveau de fonctions et d'intégration sous GNOME, KDE Plasma,
XFCE, COSMIC, Sway ou Hyprland, sans composant GNOME à installer.

GTK4 et VTE **restent** : ils viennent de l'écosystème GNOME mais ne
demandent aucun bureau particulier. Les remplacer serait une autre
réécriture.

État des lieux (2026-12-25) :

| Dépendance | Aujourd'hui | Cible |
|---|---|---|
| **libadwaita** | 19 fichiers ; surtout les préférences, plus la fenêtre, les onglets internes, les dialogues et le thème clair/sombre | GTK4 seul |
| **Police système** | GSettings `org.gnome.desktop.interface` | Portail Settings, puis réglage GTK, puis police monospace de fontconfig |
| **Notifications** | `GNotification`, clic à venir (lot 6) | Vérifiées sur chaque bureau, y compris sans service de notification |
| **Proxy** (lot 6) | Réglages GNOME prévus | Variables d'environnement déjà présentes d'abord, réglages du bureau ensuite |
| **Gestionnaire de fichiers** (lot 6) | Nautilus prévu | Aussi Dolphin, Thunar et Nemo |
| **Mots de passe** (lot 5) | Secret Service (standard) | Testé avec GNOME Keyring, KWallet et KeePassXC ; message clair sans service |
| **Icônes** | Noms du thème Adwaita | Embarquées dans le binaire |
| **Présentation** | « GNOME-native » dans les paquets et le `.desktop` | Texte neutre |

### Étape A — Aucune hypothèse sur le bureau

- [ ] **Remplacer les accès propres à GNOME** par ceux du tableau, avec un
  repli quand un service manque.
- [ ] **Icônes embarquées** (M) : aucune icône manquante avec Breeze, Papirus
  ou sans thème installé.
- [ ] **Matrice de test** (M) : GNOME, KDE, XFCE, COSMIC et un gestionnaire en
  pavage, sous Wayland et X11 quand il existe. Saisie et accents (issue
  #103), presse-papiers, glisser-déposer, notifications.
- [ ] **Textes et documentation** neutres.

Cette étape apporte l'essentiel aux utilisateurs et peut commencer dès la
1.0.0.

### Étape B — Sortir de libadwaita

Objectif ferme (décidé le 2026-12-25), pas une option : la version finale ne
dépend plus de libadwaita.

- [ ] **Module `ui/`** (M) : regrouper d'abord les usages de `adw::` derrière
  nos propres composants (ligne de réglage, dialogue, bannière), sans rien
  changer à l'écran. La suite se fait alors écran par écran.
- [ ] **Sessions** (M) : remplacer `AdwTabView` par une pile GTK. À faire avec
  un test : le déplacement d'une session vivante (lot 3) s'appuie dessus.
- [ ] **Préférences** (L) : c'est le plus gros morceau, avec 7 types de
  composants à remplacer.
- [ ] **Fenêtre et décorations** (M) : au choix, barre de Rutile ou
  décorations du bureau. Rend possible l'option « désactiver les CSD » de
  Tilix, écartée tant que libadwaita est là.
- [ ] **Thème** (M) : Catppuccin embarqué, clair/sombre suivi par le portail,
  couleur d'accent du bureau respectée, contraste élevé.
- [ ] **Retirer la dépendance** du `Cargo.toml` et des paquets.

**Vérification** : `ldd rutile` ne cite plus libadwaita ; dans une session
sans aucun composant GNOME, toutes les fonctions marchent ou expliquent ce
qui manque ; aucune régression visuelle ou d'accessibilité sous GNOME.

---

## Matrice de parité

Toutes les clés GSettings de Tilix, regroupées. ✅ fait · 🟡 partiel ·
❌ absent · ➖ sans objet ou écarté.

### Réglages généraux

| Tilix | État | Lot / remarque |
|---|---|---|
| `new-instance-mode`, `close-with-last-session`, `focus-follow-mouse`, `copy-on-select` | ✅ | Deux défauts diffèrent, voir « À trancher » |
| `unsafe-paste-alert`, `paste-*`, `advanced-paste-*` | 🟡 | 0 : contournés au clic milieu |
| `theme-variant`, `background-image`, `background-image-mode`, `enable-wide-handle`, `sidebar-on-right`, `terminal-title-show-when-single` | ✅ | |
| `prompt-on-close-process`, `bookmark-include-return`, `triggers*` | ✅ | |
| `window-style` | 🟡 | `disable-csd*` écartés jusqu'au lot 9 |
| `notify-on-process-complete` | 🟡 | 0, 4, 6 |
| `window-state`, `window-save-state` | ❌ | 0 |
| `control-scroll-zoom`, `search-default-*`, `always-use-regex-in-search` | ❌ | 1 |
| `app-title`, `session-name`, `terminal-title-style`, `middle-click-close`, `control-click-titlebar`, `process-monitor` (`${process}`) | ❌ | 2 |
| `auto-hide-mouse`, `prompt-on-new-session`, `prompt-on-close`, `prompt-on-delete-profile`, `accelerators-enabled`, `use-overlay-scrollbar` | ❌ | 4 |
| `encodings`, `custom-hyperlinks`, `password-include-return` | ❌ | 5 |
| `set-proxy-env` | ❌ | 6 |
| `use-tabs`, `tab-position` | ❌ | Voir « À trancher » |
| `recent-session-files` | ➖ | Enregistré par Tilix mais jamais affiché dans son interface |
| `enable-transparency`, `background-image-scale`, `menu-accelerator-enabled`, `warn-vte-config-issue` | ➖ | Propres à GTK3, ou rendus inutiles par le repli `/proc` |
| `quake-*` (14 clés) | ➖ | Hors périmètre |

### Profils

| Tilix | État | Lot / remarque |
|---|---|---|
| Police, espacement, curseur, clignotement, cloche, défilement, `select-by-word-chars`, `cjk-utf8-ambiguous-width` | ✅ | |
| Commande, `login-shell`, `exit-action`, `encoding`, `automatic-switch`, `triggers`, `badge-*` | ✅ | |
| Couleurs du curseur, de la sélection, du gras, `bold-is-bright`, transparence | ✅ | |
| `palette`, `foreground-color`, `background-color` | 🟡 | 4 : par fichier de palette seulement |
| `notify-silence-*` | 🟡 | 1 |
| `draw-margin` | 🟡 | 4 : 80 en dur |
| `default-size-*`, `shortcut`, `backspace-binding`, `delete-binding`, `use-theme-colors` | ❌ | 4 |
| `terminal-title`, `dim-transparency-percent` | ❌ | 2 |
| `allow-bold`, `rewrap-on-resize` | ➖ | Dépréciés par VTE (0.60, 0.58) ; Rutile garde leur défaut Tilix, activé |
| `custom-hyperlinks` | ❌ | 5 |

### Actions

| Tilix | État | Lot / remarque |
|---|---|---|
| Fermer, copier (texte/HTML), coller, collage avancé, numéro, signets, marge | ✅ | |
| Split à droite/en bas, naviguer et redimensionner dans les 4 directions | ✅ | Raccourcis par défaut différents |
| Sessions : nouvelle, fermer, renommer, suivante/précédente, 1 à 9 | ✅ | |
| Maximiser, tout sélectionner, synchro de session, sidebar, ouvrir et enregistrer sous | 🟡 | 1 : à la souris seulement |
| Rechercher | 🟡 | 1 : options, suivant/précédent au clavier |
| Synchro par terminal | ✅ | |
| Zoom, plein écran, défilement, lecture seule, reset, enregistrer la sortie, dossier courant, silence, désélectionner, terminal N, suivant/précédent, split auto, session 10, réordonner au clavier, nouvelle fenêtre, coller la sélection | ❌ | 1 |
| Enregistrer la session (sans « sous ») | ❌ | 0 bis |
| `layout`, `title-style`, fenêtre des raccourcis, ouvrir/copier le lien | ❌ | 2 |
| Modifier le profil courant, choisir un profil | ❌ | 1, 2 |
| Mot de passe, choisir un encodage | ❌ | 5 |
| Prompt suivant/précédent, `nautilus-open` | ❌ | 6 |

### Ligne de commande

| Tilix | État | Lot / remarque |
|---|---|---|
| `-w`, `-p`, `-t`, `-x`, `--maximize`, `--minimize`, `--full-screen`, `--new-process`, `--preferences` | ✅ | |
| `-e` | 🟡 | 0 : arguments séparés refusés |
| `-s` | 🟡 | 0 bis : une seule fois, TOML seulement |
| `-a` | 🟡 | 6 : 5 actions seulement |
| `--geometry` | 🟡 | Taille seulement : Wayland interdit la position |
| `--focus-window`, `--window-style` | ❌ | 6 (`-a focus-window` existe) |
| `-q`, `-g` | ➖ | Quake écarté ; `--group` est expérimental dans Tilix |

---

## Hors périmètre

- **Quake mode** : écarté (tension avec le Wayland-first de GTK4). C'est le
  seul usage de Tilix que la 1.0.0 ne remplace pas : le dire clairement dans
  le guide de migration.
- **Désactivation des décorations client (CSD)** : impossible avec
  libadwaita ; redevient possible au lot 9.
- **Changer la couleur de fond en déposant une couleur** sur un terminal :
  usage marginal.

## À trancher

- **Raccourcis par défaut** : ils diffèrent de Tilix (Ctrl+Shift+O y ouvre
  une session, ici il splitte). Proposition : préréglage « Tilix » au choix,
  appliqué par l'import, sans toucher aux raccourcis actuels.
- **Onglets à la place de la sidebar** : option de Tilix, peu coûteuse
  puisque `AdwTabView` est déjà là.
- **Deux défauts pris pour ceux de Tilix** : le focus au survol et la copie
  à la sélection sont **désactivés** dans le schéma Tilix, activés ici
  (`config.rs` et `CLAUDE.md` affirment l'inverse pour le focus). Les garder
  est possible, mais comme un choix de Rutile.

## Vérification de chaque lot

```bash
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings
cargo +stable clippy --all-targets --all-features -- -D warnings
cargo test
```

puis vérification manuelle via `cargo run`, tant que les tests GTK du lot 0
n'existent pas (cf. `CLAUDE.md`). Aucun nouveau module sans GTK n'arrive sans
tests unitaires. Chaque lot met à jour la matrice de parité.
