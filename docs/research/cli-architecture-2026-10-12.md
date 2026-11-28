# Relai — exploration de l’architecture CLI et de l’expérience développeur

Recherche du 12 octobre 2026. Suivi : [issue #16](https://github.com/boussecsou/relai/issues/16). « CLA » est interprété comme CLI, conformément au contexte de lancement local. Ce document propose une architecture ; il ne transforme pas les ADR ouverts en décisions acceptées et n’implémente pas l’application.

## Recommandation

Distribuer **un binaire Rust autonome**. La commande `relai` lance un processus au premier plan, sert une interface embarquée et ouvre le navigateur. Aucun compte, configuration initiale, Rust, Node ou Docker ne sera nécessaire pour utiliser le binaire distribué. Les sources sont ajoutées volontairement ; l’absence de source présente un écran utile, sans fausses sessions injectées silencieusement.

Conserver deux crates, `relai-core` et `relai-cli`. Privilégier `clap`, `serde`, `tokio` et `axum`. Commencer par les fixtures en mémoire et le prototype actuel ; introduire SQLite via `rusqlite` pour les données durables. Pour le frontend de production, Svelte + TypeScript + Vite est le candidat recommandé, sous réserve du premier parcours rendu et de l’aisance des contributeurs. Le premier lot ne dépend pas d’une migration complète du frontend.

« Rapide » doit couvrir quatre dimensions : installation, première vue utile, découverte des commandes et modification du code. Aucune performance de production n’a encore été mesurée. Les recommandations reposent sur des comportements et interfaces documentés, pas un classement universel des meilleurs outils.

## Contraintes et état vérifié

- Rust, lancement local et navigateur sont acceptés dans [ADR-007](../adr/0007-rust-local-browser.md).
- Identité stable, axes d’état indépendants et preuves par réponse sont acceptés dans le [registre ADR](../adr/README.md).
- Collecte, stockage, capacités natives et transitions restent proposés. Le [plan existant](../implementation-plan.md) reste la référence des étapes.
- La [PR #13](https://github.com/boussecsou/relai/pull/13) a été fusionnée le 9 octobre 2026, commit `ee0195c21cffcf6f7d0431c63c740134bf44a8fc`. Le workspace de conception contient toujours ses modifications locales ; cette recherche ne les remplace pas.
- L’interface reste un prototype avec données synthétiques. Le premier adaptateur réel et ses formats ne sont pas choisis par cette recherche.

## Méthode et outils inspirants

Trois recherches parallèles couvrent ergonomie CLI, architecture Rust et distribution. La synthèse recoupe les contraintes du dépôt et les ADR/REL-13 dans Notion. Sources primaires : documentation officielle, bibliothèques maintenues par leurs auteurs, standards et advisory officiel. La consultation des pages actuelles ne prouve ni leurs performances ni l’exhaustivité du marché.

| Référence | Comportement documenté | Application à Relai |
| --- | --- | --- |
| [uv](https://docs.astral.sh/uv/getting-started/installation/) | Installateurs autonomes et binaires précompilés ; plusieurs voies d’installation. | Installation sans toolchain Rust ; une voie recommandée par OS, archive en secours. |
| [GitHub CLI](https://cli.github.com/manual/gh_help_formatting) | JSON explicite sur les commandes compatibles, distinct de l’affichage humain. | JSON stable pour diagnostic et futures lectures ; stdout sans logs parasites. |
| [Accessibilité gh](https://cli.github.com/manual/gh_help_environment) | Désactivation des prompts/spinners ; prompter accessible en preview. | Texte linéaire, aucun wizard/TUI obligatoire, couleurs non indispensables. |
| [just](https://just.systems/man/en/quick-start.html) | Une action par défaut et des recettes découvrables. | `relai` réalise l’action principale ; aide avec exemples, sans imposer just. |
| [mise](https://mise.jdx.dev/getting-started) | Certaines commandes fonctionnent sans activation du shell ; diagnostic et gestion d’outils. | Diagnostic utile et personnalisation facultative ; aucune modification de shell obligatoire. |
| [Cargo](https://doc.rust-lang.org/cargo/commands/cargo.html) | Aide, verbosité et options de reproductibilité documentées. | Flags familiers et parcours contributeur reproductible. |
| [Jupyter Server](https://jupyter-server.readthedocs.io/en/latest/operators/security.html) | Une UI navigateur locale peut employer une authentification par token puis cookie. | Authentification locale transparente à concevoir ; un serveur loopback ne dispense pas de protéger les données. |

Les [Command Line Interface Guidelines](https://clig.dev/) fournissent des recommandations de conception, pas une norme ni un benchmark. Leur application à Relai privilégie aide, erreurs réparables, sorties composables et cycle de vie visible.

## Architecture : alternatives réellement comparées

| Critère | Processus local au premier plan | Service permanent géré par l’OS | Collecteur central et clients séparés |
| --- | --- | --- | --- |
| Accès initial | Une commande | Installation et gestion du service | Plusieurs processus et configuration |
| Cycle de vie | Visible, Ctrl+C | Supervision et logs propres à l’OS | État distribué à diagnostiquer |
| Collecte terminal fermé | Non | Oui, selon configuration du service | Oui, si le serveur tourne |
| Coût multiplateforme | Le plus faible des trois propositions | Intégration Linux/macOS/Windows | Packaging, protocole, déploiement, authentification |
| Plusieurs clients et machines | Pas le besoin initial | Possible extension locale | Adapté à un besoin distant confirmé |

Cette appréciation est une analyse de conception. Choisir le premier plan pour le premier lot. Le terminal reste occupé et sa fermeture arrête la collecte : c’est une limite explicite. Passer au service OS lorsqu’une collecte permanente est demandée ; envisager une topologie distante lorsque plusieurs machines/clients ou une séparation des permissions deviennent nécessaires. Ne pas détacher un processus implicitement au premier lancement.

```mermaid
flowchart LR
    U["Développeur : relai"] --> CLI["relai-cli : commandes, cycle de vie et HTTP local"]
    B["Navigateur : UI embarquée"] <--> CLI
    CLI --> CORE["relai-core : sessions, import et revue"]
    CORE --> SRC["Fixtures puis un adaptateur natif en lecture seule"]
    CORE --> STORE["Mémoire puis SQLite local"]
```

## Commandes et premier lancement

Surface de première tranche proposée, uniquement lorsque chaque capacité est livrée :

```text
relai                        Lance et ouvre la vue locale
relai serve --no-open        Même service, sans ouverture navigateur
relai serve --demo           Fixtures synthétiques dans un état isolé
relai doctor                 Diagnostic sans correction automatique
relai doctor --json          Diagnostic structuré
relai --help                 Aide et exemples
relai --version              Version
relai completions <shell>    Complétion facultative
```

Le mode normal présente les données réellement connues ou l’écran d’ajout d’une source. La première tranche de développement utilise explicitement `--demo`. Ce mode n’importe aucune source personnelle et ne réutilise pas son stockage ; il ne se combine pas à un import réel.

Exemple de sortie proposée :

```text
$ relai
Relai est prêt : http://127.0.0.1:43817
Aucune source connectée. Ajoutez-en une dans l’interface.
Ctrl+C pour arrêter.
```

L’URL ci-dessus illustre le parcours ; le port est attribué par l’OS. Ouvrir le navigateur après disponibilité du serveur, puis collecter progressivement en arrière-plan dans ce même processus. Ne pas attendre un scan complet ou une API externe avant d’afficher la vue. Si le navigateur ne s’ouvre pas, garder le serveur disponible et afficher une URL copiable. La bibliothèque [webbrowser](https://docs.rs/webbrowser/latest/webbrowser/) documente la prise en charge des plateformes ; il reste à tester le parcours réel, notamment WSL et SSH.

La CLI ne duplique pas tout le navigateur. Ajouter `sources list/add` et `sessions list --json` après livraison du premier import, avec exactement les capacités disponibles. Pas de sous-commande de reprise/approbation/terminal tant que sa source réelle n’en possède pas le contrat.

## Accessibilité et configuration

- Aucune invite obligatoire ; hors TTY et avec `--no-input`, une information manquante produit une erreur avec le flag nécessaire. Ne pas ouvrir le navigateur automatiquement dans un contexte non interactif.
- Résultats et JSON sur stdout ; diagnostic et logs sur stderr. Le JSON possède une version de contrat, des codes d’erreur stables et des absences explicites.
- Texte utilisable sans couleurs, spinner, animations, écran alternatif ou lien terminal spécial. Respecter [NO_COLOR](https://no-color.org/) ; un choix explicite de couleur peut prendre priorité.
- Codes proposés : 0 succès, 1 échec runtime/IO, 2 arguments/configuration invalides. Définir et tester aussi le résultat d’un arrêt volontaire.
- Une erreur indique problème, contexte non sensible et prochaine action. Un port explicitement demandé et occupé échoue avec une suggestion ; il ne change pas silencieusement.

Configuration facultative : `flags > RELAI_* > fichier utilisateur > défauts`. Un `--config` explicite remplace la découverte du fichier utilisateur ; `--no-config` ignore les fichiers. Ne pas charger automatiquement une configuration du dépôt courant pour un collecteur personnel. Les chemins de config, données et cache suivent les conventions OS via [directories](https://docs.rs/directories/latest/directories/struct.ProjectDirs.html). `doctor` montre les chemins et la provenance des réglages sans secrets. L’accès aux sources personnelles est volontaire, pas activé par la seule présence d’un fichier de projet.

Le frontend conserve les règles clavier, focus, thèmes, réduction des mouvements et inspecteur du prototype. Le [pattern WAI des dialogues](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/) décrit les attentes clavier/focus. Tester avec lecteurs d’écran ; ni une bibliothèque ni un linter ne prouvent à eux seuls l’accessibilité.

## Stack proposée et alternatives

| Besoin | Recommandation | Motif et alternative |
| --- | --- | --- |
| Arguments | [clap derive](https://docs.rs/clap/latest/clap/_derive/_tutorial/) | Aide et validation issues des mêmes structures ; [lexopt](https://docs.rs/lexopt/latest/lexopt/) ou [pico-args](https://docs.rs/pico-args/latest/pico_args/) demandent davantage de code de présentation. Mesurer le coût clap, sans inventer sa taille. |
| Service local | [Axum](https://docs.rs/axum/latest/axum/) + [Tokio](https://docs.rs/tokio/latest/tokio/) | Routes, concurrence et arrêt coordonné ; [tiny_http](https://docs.rs/tiny_http/latest/tiny_http/) reste une alternative pour une surface strictement bloquante. Pas de framework applicatif général supplémentaire. |
| Contrats | [Serde](https://serde.rs/) + JSON | Fixtures lisibles et DTO dédiés ; le modèle SQL ou natif ne devient pas le contrat UI. |
| Erreurs | [thiserror](https://docs.rs/thiserror/latest/thiserror/) + [anyhow](https://docs.rs/anyhow/latest/anyhow/) à l’entrée CLI | Erreurs métier typées et contexte d’exécution lisible. |
| Logs | [tracing](https://docs.rs/tracing/latest/tracing/) | Diagnostic local structuré ; aucun exporteur de télémétrie requis. |
| Persistance | [rusqlite](https://docs.rs/crate/rusqlite/latest) avec `bundled`, après fixtures | SQLite sans installation séparée chez l’utilisateur. Build natif chez le contributeur ; une transaction locale simple suffit avant ORM. |
| SQL alternatif | [SQLx](https://github.com/transact-rs/sqlx) | À reconsidérer si besoins SQL async/multi-moteur justifiés ; les macros et métadonnées offline ajoutent un cycle de travail. |
| Assets | [include_bytes!](https://doc.rust-lang.org/std/macro.include_bytes.html), puis [rust-embed](https://docs.rs/rust-embed/latest/rust_embed/) si besoin | Binaire autonome ; aucune installation de serveur frontend chez l’utilisateur. |
| Notifications fichiers | [notify](https://docs.rs/notify/latest/notify/), au premier adaptateur concerné | Déclenche une relecture ; réconciliation périodique en secours. Limites documentées selon OS/filesystem. |
| Types web | [ts-rs](https://docs.rs/ts-rs/latest/ts_rs/) si frontend TypeScript | Génération de DTO en développement ; compatibilité Serde partielle à vérifier avec des fixtures de contrat. Aucun framework RPC nécessaire. |

### Frontend : avancer sans bloquer le cœur

| Option | Avantage pour Relai | Coût et décision proposée |
| --- | --- | --- |
| Prototype actuel, puis modules TypeScript | Premier lancement réel sans réécrire l’UI ; proximité avec HTML/CSS existants. | État, rendu et accessibilité doivent être structurés manuellement. Garder le prototype comme référence, pas comme stockage métier. |
| Svelte + TypeScript + Vite | Syntaxe proche du HTML, compilation et avertissements d’accessibilité documentés. | Concepts Svelte à apprendre ; build Node pour les contributeurs frontend. Candidat recommandé pour la vraie UI, à valider sur lecteur + inspecteur. |
| React + TypeScript + Vite | Documentation et outils pour une SPA indépendante du backend Rust. | Choix complémentaires d’état/routage ; pertinent si les contributeurs maîtrisent déjà React. Ne pas prétendre que React est intrinsèquement lent. |

Sources : [compilateur Svelte](https://svelte.dev/docs/svelte/svelte-compiler), [warnings d’accessibilité](https://svelte.dev/docs/svelte/compiler-warnings), [TypeScript Svelte](https://svelte.dev/docs/svelte/typescript), [SPA React](https://react.dev/learn/build-a-react-app-from-scratch), [build statique Vite](https://vite.dev/guide/static-deploy.html). Vite fournit les assets construits ; le binaire Rust les sert en production. Ne pas introduire SSR, SvelteKit/Next, serveur Node ou application desktop sans besoin produit. Aucun benchmark de ces options sur Relai n’a été réalisé.

## Modules, interfaces et invariants

```text
crates/relai-core/src/
  model.rs       Sessions, messages, réponses, preuves et axes d’état
  review.rs      Dispositions utilisateur
  ingest.rs      Normalisation, identité et réconciliation
  sources/       Fixtures puis premier outil réel
  store.rs       Mémoire puis SQLite, transactions métier
crates/relai-cli/src/
  args.rs        Commandes et aide
  lifecycle.rs   Verrou, signaux et arrêt
  http.rs        DTO, lectures et authentification locale
  assets.rs      Interface embarquée
  main.rs        Assemblage
fixtures/        Cas synthétiques et formats de parser
web/             Seulement au moment de l’UI de production
```

`relai-cli` dépend de `relai-core`. Le cœur ignore Axum, le DOM et les arguments du terminal. Sa logique de revue et déduplication reste testable sans serveur. Une interface de source expose ses capacités, la découverte et la lecture par lot/curseur ; elle cache les formats natifs. Introduire un adapter parce qu’une fixture et une source réelle varient effectivement à cette seam, pas pour prévoir tous les plugins futurs.

Préserver les invariants du domaine : identité indépendante du titre, réponse et preuve associées, exécution distincte de la revue/vérification, absence explicite, historique distinct d’un état vivant. La clé candidate `(type de source, instance de source, identifiant natif)` doit être éprouvée avec le premier outil ; ne pas la proclamer universelle. L’utilisateur continue dans son outil natif.

Pour une source fichiers : lots bornés, réimport idempotent, curseur validé avec la transaction, lignes partielles en attente, rotation/troncature reconnues. Une notification peut être perdue ; elle ne remplace pas la source ni une réconciliation. Ces règles sont proposées, leur pertinence dépend du format réel choisi.

## Stockage, événements et cycle de vie

Les fixtures et exports restent JSON. La persistance des décisions utilisateur justifie SQLite avant un premier usage durable. Garder un seul propriétaire des écritures et des transactions bornées. Les opérations SQLite/fichiers bloquantes tournent hors handlers async : thread dédié pour un worker durable, `spawn_blocking` pour du travail ponctuel. [Tokio](https://docs.rs/tokio/latest/tokio/task/fn.spawn_blocking.html) documente les limites d’annulation des tâches bloquantes.

N’activer [WAL](https://www.sqlite.org/wal.html) qu’en cas de besoin de concurrence mesuré ; la base reste locale, pas sur un partage réseau. Prévoir migrations de schéma, reprise après crash et absence d’écrasement d’une base plus récente. Ne pas inventer une politique de rétention ni conserver toute donnée indéfiniment.

Transport initial : petites lectures HTTP et révision/ETag. Comparer polling adaptatif et SSE sur la source réelle. Le polling ralentit en onglet caché et relit au retour ; les erreurs appliquent un backoff borné. SSE est une bonne évolution pour les invalidations serveur vers navigateur, suivies d’une relecture canonique ; reconnexion/restart doivent recharger un snapshot. [Standard EventSource](https://html.spec.whatwg.org/multipage/server-sent-events.html), [Axum SSE](https://docs.rs/axum/latest/axum/response/sse/). WebSocket n’a pas de justification initiale sans échange duplex continu.

Un verrou OS par répertoire de données protège le propriétaire du collecteur. Une seconde invocation vérifie identité d’instance, version de protocole et santé authentifiée avant d’ouvrir la vue existante. PID ou port seul ne prouve pas l’identité. Métadonnées runtime séparées du fichier verrou ; aucune suppression/recréation du verrou pendant possession ni destruction d’un PID arbitraire. [File::try_lock](https://doc.rust-lang.org/std/fs/struct.File.html#method.try_lock) est stable depuis Rust 1.89 ; le MSRV sera fixé avec les dépendances retenues.

Arrêt : annuler imports/watchers/streams, cesser les nouvelles requêtes, terminer les transactions engagées et libérer le verrou. L’arrêt gracieux HTTP doit aussi faire sortir les flux longs. [Axum Serve](https://docs.rs/axum/latest/axum/serve/struct.Serve.html), [CancellationToken](https://docs.rs/tokio-util/latest/tokio_util/sync/struct.CancellationToken.html). Tester les chemins Windows/macOS/Linux, permissions et chemins contenant espaces/non-ASCII.

## Protection adaptée aux données privées

Le serveur écoute `127.0.0.1`, avec Host attendu strict, contrôle d’Origin lorsque présent, aucune CORS permissive et authentification de session navigateur avant lecture privée. Un [advisory officiel MCP](https://github.com/modelcontextprotocol/python-sdk/security/advisories/GHSA-9h52-p55h-vw2f) documente un risque DNS rebinding sur un serveur local : loopback seul ne suffit pas.

Le bootstrap doit ouvrir la vue sans copier de secret manuellement, retirer tout secret du parcours URL après échange et éviter sa journalisation. Prévoir cookie/session et protection des mutations ; une CLI authentifiée peut ne pas avoir d’Origin. Servir seulement les assets connus et rendre les messages comme contenu non fiable échappé. Ne pas exposer arbitrairement les fichiers du compte. Ce mécanisme ne constitue pas une sandbox contre un processus hostile disposant des mêmes droits utilisateur.

## Distribution et contribution

Distribuer des archives précompilées et une voie d’installation simple par OS. [cargo-dist](https://axodotdev.github.io/cargo-dist/book/reference/config.html) est recommandé pour construire les releases et installateurs shell/PowerShell et une formule Homebrew ; conserver l’archive comme secours. Les commandes d’installation Relai ne doivent être publiées qu’après disponibilité réelle des artefacts et du nom de package. Une suggestion `brew install relai` serait aujourd’hui une promesse non vérifiée.

| Voie | Position proposée | Limite à traiter |
| --- | --- | --- |
| Archives GitHub Releases | Socle initial pour Linux/macOS/Windows | Choix d’architecture et PATH manuels ; checksums et instructions testées. |
| Installateurs cargo-dist | Parcours simple initial shell et PowerShell | Respect du PATH, permissions et environnement proxy ; vérifier les scripts générés. |
| Homebrew, tap propre | Option familière pour les utilisateurs déjà équipés | Formule et maintenance du tap ; ne pas imposer l’installation de Homebrew. |
| [cargo-binstall](https://github.com/cargo-bins/cargo-binstall) | Option pour utilisateurs Rust, avec métadonnées d’artefacts | Des stratégies de secours peuvent compiler ou utiliser un tiers ; documenter la voie choisie. |
| [cargo install](https://doc.rust-lang.org/cargo/commands/cargo-install.html) | Contribution et installation depuis les sources | Toolchain, compilation et dépendances natives ; éviter comme seule installation. |
| [WinGet](https://learn.microsoft.com/en-us/windows/package-manager/package/) / Scoop | Lot suivant si demandé | Manifests et publication séparés ; aucune disponibilité Relai actuelle présumée. |

`cargo install --locked` reste une voie source pour développeurs Rust, pas le parcours par défaut. Ne pas imposer npm/uv comme wrapper d’un binaire Rust. Les signatures/notarisation, checksums, compatibilité OS et désinstallation doivent être documentés au moment de la release ; le choix d’un générateur ne prouve pas que ces opérations sont faites.

Matrice initiale proposée : Linux x86_64 musl, macOS arm64 et x86_64, Windows x86_64 MSVC. Vérifier musl et les dépendances natives avec les artefacts finaux ; ajouter Linux/Windows ARM selon les utilisateurs visés. La [référence dist](https://axodotdev.github.io/cargo-dist/book/reference/config.html) décrit les cibles et réglages de build. Les [installateurs documentés](https://axodotdev.github.io/cargo-dist/book/installers/index.html) ne permettent pas de supposer la génération automatique de WinGet/PyPI.

Une somme SHA-256 détecte une corruption sans prouver seule l’identité du producteur. Les [attestations GitHub](https://docs.github.com/en/actions/how-tos/secure-your-work/use-artifact-attestations/use-artifact-attestations) sont une option de provenance à vérifier selon visibilité/plan. La [sécurité dist](https://axodotdev.github.io/cargo-dist/book/supplychain-security/index.html) ne suffit pas à promettre signature et notarisation macOS automatiques ; une signature Windows nécessite elle aussi une identité et une configuration. Faire une mise à jour explicite par canal d’installation avant d’ajouter un auto-updater.

Le parcours contributeur proposé pour le premier lot est `cargo run -p relai-cli -- --demo`. Rust/Cargo suffisent pour le cœur et la démo de référence ; compiler SQLite embarqué demande les outils natifs correspondants. La contribution frontend de production ajoute Node et un seul gestionnaire de paquets verrouillé. Le build Cargo ne doit pas télécharger ou lancer silencieusement npm ; publier les assets construits avec la release/crate si `cargo install` est supporté.

Conserver Make comme accès aux checks existants. Ajouter les checks Rust lors de l’implémentation : fmt, Clippy et tests de contrat. Cargo-nextest, mise ou just sont des améliorations facultatives, jamais une étape obligatoire pour lancer une fixture. Un workspace partage un [Cargo.lock](https://doc.rust-lang.org/stable/book/ch14-03-cargo-workspaces.html) ; fixer toolchain, MSRV et lockfiles au début de l’implémentation plutôt que copier des versions supposées actuelles dans cette recherche.

Documenter les équivalents Cargo sans Make pour Windows : `cargo fmt --all -- --check`, `cargo clippy --workspace --all-targets -- -D warnings`, `cargo test --workspace --locked`. Ajouter [cargo-deny](https://embarkstudios.github.io/cargo-deny/checks/index.html) en CI pour advisories, licences et sources ; [nextest](https://nexte.st/docs/running/) reste facultatif et ne remplace pas les doctests. Une commande ciblée doit permettre de vérifier un adaptateur sans credentials ni toute l’application.

## Mesurer la rapidité et vérifier l’usage

Objectifs de travail proposés, à confirmer sur machines et OS nommés :

| Mesure | Cible initiale proposée | Méthode |
| --- | --- | --- |
| `--help` / `--version` | p95 sous 100 ms | Binaire release, sans init de serveur/DB |
| Serveur prêt | p95 sous 1 s à froid, 500 ms à chaud | Processus créé jusqu’à santé HTTP, 30 essais au minimum |
| Première vue utile | p95 sous 2 s, navigateur déjà lancé | Navigation vers affichage utilisable ; mesurer démarrage navigateur séparément |
| Installation → première vue | Sous 2 minutes en test utilisateur | Réseau et machine documentés ; temps de téléchargement séparé |
| RSS, CPU idle, taille binaire | Fixer les budgets après première mesure | Inclure DB/assets ; RSS du navigateur séparée |
| Import et fraîcheur | Budget issu du premier corpus réel | Vide/1 000/100 000 sessions synthétiques, dégradations et reprises |

Ces chiffres ne sont ni acquis ni issus d’un benchmark tiers. Les très grands corpus sont des stress tests, pas une assertion sur le volume typique des sessions natives. Mesurer aussi compilation propre/incrémentale et l’effort d’un premier correctif par un contributeur.

Tests indispensables au contrat : identité après renommage/réimport, snapshots propres aux réponses, parser partiel/malformé, persistance et redémarrage, erreurs stdout/stderr/JSON, hors TTY, navigateur absent, verrou/instance obsolète, port occupé, arrêt pendant import, Host/Origin/session incorrects. [assert_cmd](https://docs.rs/assert_cmd/latest/assert_cmd/) peut tester le binaire ; les tests du cœur traversent la même interface que l’application. L’UI vérifie lecteur/inspecteur, navigation et focus sur desktop/mobile et lecteurs d’écran.

## Prochaine tranche proposée

1. Examiner cette recommandation ; conserver ADR-003/004/005 proposés tant que leurs choix ne sont pas acceptés.
2. Créer deux crates et le format de fixtures ; servir le prototype via `relai serve --demo`, fermeture propre et diagnostic.
3. Mesurer lancement, mémoire et première vue ; éprouver le contrat de revue/identité.
4. Choisir une seule source native et vérifier ses formats/capacités actuels ; implémenter sa lecture volontaire et la protection des données privées.
5. Introduire persistance SQLite et migrations, puis comparer polling/SSE et valider le frontend réel sur lecteur + inspecteur.
6. Préparer une première release précompilée testée par des développeurs nouveaux au projet.

Les skills appliqués sont `research`, `codebase-design` et `notioner`. Les décisions restent lisibles dans les ADR existants ; les résultats et liens sont consignés dans Notion. La recherche ne crée ni backend, ni connecteur, ni release.
