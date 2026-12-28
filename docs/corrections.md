# Superview — Journal des corrections appliquées

> **Journal vivant** : une entrée par correction, ajoutée après CHAQUE correction appliquée
> au code (procédure et gabarit : [lecons.md § 1](lecons.md)). Il était le § 3 de
> lecons.md ; il en a été sorti pour que la lecture des règles (§ 2) ne traîne pas
> 2 000 lignes d'historique. Texte inchangé. Les renvois « LECONS § 3 » désignent ce fichier (l'archive pour les entrées d'avant le 2026-10-17).
> **Go et Fyne.** Les noms de ce journal (`common/`, `internal/common/`, `cmd/superview/`, `gui_*.go`, `appState`, `go test`, `-race`…) décrivent le code Go retiré (DEC-49) : ils ne sont pas réécrits (DEC-55). Pour relire un fichier cité : `git show v0.2.9:<chemin>`, avec `common/` = `internal/common/` et `gui_*.go` = `cmd/superview/` (`common.go` y est découpé en huit fichiers, DEC-36) ; les numéros de ligne cités sont ceux du commit analysé, pas de v0.2.9.
> Pour savoir si une correction a déjà été tentée : `grep -n "<mot>" docs/corrections.md docs/archives/corrections-ere-go.md`.

## 3. Corrections appliquées

### [2026-12-14] Un refus de la sonde faute de mémoire vidéo n'est plus un verdict, et le repli s'affiche

| | |
| --- | --- |
| **Constat** | une conversion 4:3 → 16:9 d'un 4K prenait beaucoup plus longtemps qu'avant, ce que Cédric a d'abord pris pour une régression de la v0.6.1. Mesuré sur sa RTX 4070 (12 Gio), source 3840x2880 10 bits 59,94 i/s, sortie 5120x2880 : décodage CUDA + `hevc_nvenc` 35 i/s (2 239 Mio de VRAM), décodage CPU + `hevc_nvenc` 28 i/s (1 347 Mio), tout CPU 3,5 i/s — **facteur 10**, 116 s de vidéo passant de 3 min 20 à 33 min |
| **Cause** | pas la v0.6.1 : `git diff v0.6.0..v0.6.1` ne touche ni `hardware`, ni `probe`, ni `encode`. `Prober::verify_encoder_for_output` sonde l'encodeur à la taille de sortie réelle ; sous 1,2 à 1,4 Gio de mémoire vidéo libre (seuil relevé par paliers le 2026-12-14 : 1 438 Mio passent, 1 201 Mio refusent), `hevc_nvenc` rend `CreateInputBuffer failed: out of memory (10)` et la sonde se replie sur `libx265`. Les 2 239 Mio du tableau sont ce que *tient* la conversion en décodage CUDA, pas le seuil de la sonde. Le verdict était mémorisé par le `ProbeCache` du `Prober` du processus, par couple (encodeur, taille), et n'était jamais réexaminé tant que la fenêtre restait ouverte : seuls `forget_tools()` (rafraîchissement du Diagnostic) ou un redémarrage l'oubliaient. Le repli ne se lisait que dans une ligne `WARN`. Fausse piste écartée en chemin : `-surfaces`, dont l'automatique de ffmpeg est déjà plus sobre (forcé à 32 : +700 Mio, −6 % de débit) |
| **Fichiers** | `crates/superview-core/src/hardware.rs` (`HardwareLine`, `plan_for_encoder`, `describe_path_after_refusal`), `probe.rs` (`is_memory_refusal`, cache et `apply_encoder_probe`, `describe_verified_hardware_plan` rendant une `HardwareLine`), `pipeline.rs` (`PipelineUi::show_hardware_path`) ; `crates/superview-app/src/{app,engine,state}.rs`, `ui/{theme,main}.slint` (l'ambre `Theme.warning`) ; DEC-76, L-125, `docs/{contrats,architecture,hardware-support}.md`, les deux README, `docs/plan.md` |
| **PR** | fix/nvenc-vram-fallback |
| **Vérification** | `scripts/check.sh` vert avec `SUPERVIEW_REQUIRE_FFMPEG=1`. Neuf tests neufs, dont huit **contre-prouvés** — le neuvième vérifie `is_memory_refusal` elle-même, qu'on ne contre-prouverait qu'en réécrivant la fonction qu'il teste : le filtre de `apply_encoder_probe`, la branche du Diagnostic et celle du cache retirés tour à tour rougissent les trois tests de `probe` ; sans l'appel à `show_hardware_path`, les deux tests de `pipeline` rougissent ; sans `view.hardware_warning`, sans `sink.hardware` et sans `set_hardware_warning` dans `apply_view`, les trois tests de la fenêtre rougissent. **Vérifié à la main le 2026-12-14** sur la RTX 4070 de l'utilisateur, protocole et occupeur de mémoire vidéo dans [tests-manuels.md](tests-manuels.md) : carte remplie à 1 Gio libre, ligne *Hardware* ambre avec les mots d'ffmpeg ; mémoire rendue puis deux bascules d'*un-squeeze*, retour à `hevc_nvenc` + décodage CUDA sans redémarrage. Reste à confirmer la variante Diagnostic (balayage 256x256 sous ~135 Mio libres) |

### [2026-12-14] `serde-saphyr` 3.0 : un nombre entre guillemets n'est plus un entier

| | |
| --- | --- |
| **Constat** | sur #217 (Dependabot : `serde-saphyr` 2.2.0 → 3.0.0), les trois jobs Rust échouent sur le même test, `config::tests::decimals_in_integer_fields_are_refused` : `assertion failed: load_str("min_bitrate: \"5\"\n").is_ok()` |
| **Cause** | changement cassant voulu de la 3.0 (annoncé dès la rc.1, issue amont #284) : « Quoted and block scalars are strings unless explicitly typed ». Un champ entier refuse donc `"5"` ; `!!int "5"` dit le contraire, et aucune option ne rétablit l'ancien comportement. Le test figeait la tolérance héritée de `serde-saphyr` 2.x, que l'en-tête de `config.rs` et DEC-43 listaient comme une **divergence voulue avec yaml.v3** : la 3.0 la supprime, donc le nouveau comportement est celui de la v0.2.9. Le `superview.yaml` livré ne met de guillemets autour d'aucun nombre (`shipped_file_still_loads` reste vert) ; seul un fichier d'utilisateur écrivant `min_bitrate: "102400"` est refusé, en nommant la clé. La 3.0 porte trois autres ruptures, sans effet ici : `!int`/`!str` → `!!int`/`!!str`, tags refusés sur les noms de champs, `underscored_numbers_as_strings: true` → `allow_numeric_underscores: false` (Superview ne passe aucune option) |
| **Fichiers** | `crates/superview-core/Cargo.toml` (plancher `3.0.0`), `Cargo.lock` (`serde-saphyr` 3.1.0, `granit-parser` 3.1.0) ; `config/tests.rs` : la ligne `"5"` sort de `decimals_in_integer_fields_are_refused` et devient `a_quoted_number_is_refused_in_an_integer_field`, qui vérifie que l'erreur nomme la clé et que `!!int "5"` vaut 5 ; en-tête de `config.rs` (une divergence de moins), DEC-43 amendée, les deux README (une phrase sur les guillemets), `docs/corrections.md` |
| **PR** | deps/serde-saphyr-3 |
| **Vérification** | `scripts/check.sh` vert avec `SUPERVIEW_REQUIRE_FFMPEG=1`. **Contre-preuve** du nouveau test : avec `serde-saphyr` 2.2.0 remis (`--precise`), il rougit sur `unwrap_err()` ; il est donc bien ce qui tient le comportement de la 3.0, et non une tautologie |

### [2026-12-14] `owned_ttf_parser` et `serde` retirées : l'audit rougissait `master` et #216

| | |
| --- | --- |
| **Constat** | sur #216 (Dependabot : `serde` 1.0.230, `jiff` 1.1.1), le job *Rust coverage and audit* échoue sur `owned_ttf_parser` 0.25.1, qui n'est dans aucune des deux mises à jour ; `master` est rouge pour la même raison depuis le yank, postérieur à son dernier audit vert du 2026-12-07 |
| **Cause** | `cargo deny` refuse les versions retirées (*yanked*) : `owned_ttf_parser` 0.25.0 et 0.25.1 (tirée par `slint` → `winit` → `sctk-adwaita` → `ab_glyph`) et `serde` 1.0.229, apportée par #214 le 2026-12-07. Monter `owned_ttf_parser` seul ne suffit pas : 0.25.2 a privatisé le champ `face` de `ttf_parser::Face` dans une version **correctif**, et `ab_glyph` 0.2.32 ne compile plus (`error[E0616]: field 'face' of struct 'PreParsedSubtables' is private`). `ab_glyph` 0.2.33, parue le 2026-12-11, s'y adapte ; `sctk-adwaita` la prend sans bouger (`ab_glyph = "^0.2"`), donc sans toucher à Slint |
| **Fichiers** | `Cargo.lock` seul (`cargo update -p owned_ttf_parser -p ab_glyph -p serde -p jiff` : 0.25.3, 0.2.33, 1.0.230, 1.1.1, rien d'autre) ; `docs/corrections.md`. Pas de plancher dans un `Cargo.toml` : aucune de ces crates n'est une dépendance directe |
| **PR** | deps/owned-ttf-parser |
| **Vérification** | `cargo deny check advisories bans licenses sources` vert, `scripts/check.sh` vert avec `SUPERVIEW_REQUIRE_FFMPEG=1` ; `cargo audit` n'est pas installé sur ce poste, c'est le job *Rust coverage and audit* de la PR qui le dit, puis #216 devenue sans objet |

### [2026-12-28] `zbus` 5.19.1, `field-offset` retirée, `rustix` 1.1.7 : l'audit hebdomadaire rougissait `master` et #223

| | |
| --- | --- |
| **Constat** | l'audit du 2026-12-28 (run 52308898848) échoue sur `cargo audit`, et avec lui #223 (Dependabot : `thiserror`), qui n'y touche pas. `cargo deny`, placé après, n'a pas tourné : il aurait échoué aussi, sur une autre crate |
| **Cause** | `cargo audit` : RUSTSEC-2026-0724 (2026-12-26, gravité 5,5) dans `zbus` 5.19.0, tirée par `i-slint-backend-winit` sous Linux. `cargo deny` : `field-offset` 0.3.6 retirée de crates.io, tirée par Slint (`const-field-offset`). En plus, sans bloquer : RUSTSEC-2026-0486 (*unsound*) dans `rustix` 1.1.5, corrigé en 1.1.6 |
| **Fichiers** | `Cargo.lock` seul pour les versions : `zbus` et `zbus_macros` 5.19.1, `field-offset` 0.3.8, `rustix` 1.1.7, `libc` 0.2.192 ; `deny.toml` (commentaire) ; `docs/corrections.md` |
| **PR** | fix/audit-zbus-field-offset |
| **Crates non maintenues** | les sept avis restants (`bincode`, `paste`, `pin-utils`, `ttf-parser`, `zbus_names`, `zvariant`, `zvariant_derive`) n'ont pas de version corrigée à prendre ; ils sont tirés par Slint, sauf `paste` (fork `ofx`), et Slint 1.19.1, essayé, les garde tous |
| **Vérification** | `cargo audit` 0.22.2 et `cargo deny` 0.20.2, les versions de la CI : rouges avant, verts après ; format, clippy et tests de tout le workspace verts sous Windows (ffmpeg, CUDA et OpenCL exigés). `zbus` et `rustix` ne servent que sous Linux : c'est la CI de la PR qui les compile |

### [2026-12-07] `serde_json` 1.0.157, `pin-project-lite` et `sha2` retirées : l'audit rougissait `master` et #212

| | |
| --- | --- |
| **Constat** | sur #212 (Dependabot : `jiff`, `fs4`, `sha2`), le job *Rust coverage and audit* échoue sur une crate retirée qui n'est dans aucune des trois mises à jour ; l'audit hebdomadaire de `master` est rouge depuis le 2026-11-30, et celui du 2026-12-07 relève en plus deux vulnérabilités |
| **Cause** | `cargo deny` refuse les versions retirées (*yanked*) : `pin-project-lite` 0.2.17 (tirée par `zbus`, `futures`, `tracing` via Slint) et `sha2` 0.11.2 (apportée par #211, fusionnée le même jour). `cargo audit` refuse `serde_json` 1.0.154 : RUSTSEC-2026-0649 (`RawValue` désérialisé depuis une `Map` sans validation) et RUSTSEC-2026-0650 (débordement de pile sur une entrée non fiable), corrigés en 1.0.157. Avis parus après l'audit vert du 2026-11-23 ; la base n'est pas épinglée, à dessein |
| **Fichiers** | `Cargo.lock` (`cargo update -p serde_json -p pin-project-lite -p sha2` : 1.0.157, 0.2.19, 0.11.3, rien d'autre) ; plancher `serde_json = "1.0.157"` dans les `Cargo.toml` de `superview-app`, `superview-core` et `superview-harness`, pour qu'aucun lockfile ne redescende sous le correctif ; `docs/corrections.md` |
| **PR** | fix/yanked-and-serde-json |
| **Vérification** | `cargo deny check advisories bans licenses sources` vert, `scripts/check.sh` vert (725 tests, ffmpeg requis, aucun saut) ; `cargo audit` n'est pas installé sur ce poste : c'est le job *Rust coverage and audit* de la PR qui dit les avis levés, puis #212 une fois rebasée |

### [2026-11-23] `url` 2.5.9 : RUSTSEC-2026-0592 rougissait toutes les PR

| | |
| --- | --- |
| **Constat** | sur #209 (Dependabot : `jiff`, `ctrlc`, `serde-saphyr`), le job *Rust coverage and audit* échoue : `cargo audit` relève une vulnérabilité qui n'est dans aucune des trois mises à jour ; `master` la porte aussi |
| **Cause** | RUSTSEC-2026-0592 : débordement de pile dans `Url::origin()` sur des URL `blob:` imbriquées, dans `url` 2.5.8, tiré par `i-slint-compiler` et `webbrowser` (Slint 1.18.1). Avis paru après le dernier audit hebdomadaire vert (2026-11-16) ; la base d'avis n'est pas épinglée, à dessein |
| **Fichiers** | `Cargo.lock` (`cargo update -p url --precise 2.5.9`, qui monte aussi `form_urlencoded` 1.2.3) ; `docs/corrections.md` |
| **PR** | fix/url-rustsec |
| **Vérification** | `cargo deny check` vert ; `cargo audit` n'est pas installé sur ce poste : c'est le job *Rust coverage and audit* de la PR qui dit l'avis levé, puis #209 une fois rebasée |

### [2026-11-17] Dependabot ne demande plus l'étiquette `ci`, qui n'existe pas

| | |
| --- | --- |
| **Constat** | sur #203 (actions GitHub), Dependabot commente « The following labels could not be found: `ci` » ; il le refait à chaque PR des actions, chaque lundi |
| **Cause** | `.github/dependabot.yml` demandait `dependencies` et `ci` pour l'écosystème `github-actions`, mais le dépôt n'a jamais eu d'étiquette `ci`. Aucun workflow ni `.github/release.yml` ne la lit : les notes rangent ces PR par `dependencies`. Écarté : créer l'étiquette, réglage du dépôt invisible depuis le code, sans usage |
| **Fichiers** | `.github/dependabot.yml` ; `docs/corrections.md` |
| **PR** | ci/dependabot-labels |
| **Vérification** | `gh label list` : `dependencies` existe, `ci` non. Effet visible à la prochaine PR des actions GitHub (lundi) : plus de commentaire d'avertissement |

### [2026-11-17] `chrono`, non maintenu, remplacé par un substitut local écrit sur `jiff` (DEC-74)

| | |
| --- | --- |
| **Constat** | les quatre PR de Dependabot du 2026-11-17 (#203 à #206) rouges sur *Rust coverage and audit*, étape `cargo deny` : `error[unmaintained]: chrono is unmaintained`, RUSTSEC-2026-0543, « No safe upgrade is available ». #203 ne touche qu'une action GitHub : la cause n'est pas dans les PR. `master` était vert la veille (audit planifié du 2026-11-16) |
| **Cause** | avis entré dans la base RustSec entre le 2026-11-16 et le 17 ; `chrono` vient de `i-slint-core` (fonctionnalité `std`, obligatoire), encore présent dans Slint 1.19.0, pour le seul `DatePicker`. Écarté : un `ignore` dans `deny.toml` (refusé par l'utilisateur, qui ne veut pas garder une crate non maintenue), une demande à Slint (hors de notre dépôt, par choix) |
| **Fichiers** | `crates/chrono-shim/` (nouveau, paquet `chrono` 0.4.99 sur `jiff` 1.0, tests) ; `Cargo.toml` (`[patch.crates-io]`) ; `Cargo.lock` ; `AGENTS.md` ; `docs/decisions.md` (DEC-74) ; `docs/architecture.md` ; `docs/environnement.md` ; `docs/plan.md` |
| **PR** | deps/replace-chrono |
| **Vérification** | le code de `date_time.rs` de Slint exécuté sur le vrai `chrono` 0.4.45 et sur le substitut : 38 879 appels, aucun écart de −9999 à 9999 (`%x` et `%-x` alignés en route). `cargo deny --locked check advisories bans licenses sources` vert ; sans la ligne de patch, rouge sur RUSTSEC-2026-0543. Contre-preuves des tests du crate : `%x` laissé à `jiff`, `%-x` accepté, dimanche compté 0, signe des jours inversé : chacune rougit. Deux contre-preuves d'abord muettes : `month_offset` de Slint ramène dimanche à 0 (d'où un test direct de `number_from_monday`), et `since` sans unité compte déjà en jours |

### [2026-11-15] Le plugin Resolve est aussi publié pour Linux, plancher glibc 2.34 contrôlé (DEC-69 amendée)

| | |
| --- | --- |
| **Constat** | Le plugin n'était livré qu'en archive Windows : DEC-69 attendait un essai de Resolve sous Linux, que personne n'avait le matériel pour faire |
| **Cause** | condition de réouverture de DEC-69 remplie : Resolve Studio 21.1 sous Ubuntu 26.04, RTX 4070, a chargé le bundle et rendu en CUDA et en OpenCL (`docs/tests-manuels.md`). Le code du plugin était déjà portable (`libcuda.so.1`, `libOpenCL.so.1` chargés à l'exécution) : rien n'y change |
| **Fichiers** | `.github/workflows/release.yml` (job `build-ofx-linux`, ligne *Downloads*, liste exacte de quatre fichiers dans `publish`, `notify`) ; `packaging/ofx/check_bundle_zip.sh` (plateforme lue dans le nom, exports par `objdump -T` sous Linux, plancher `GLIBC_FLOOR=2.34`) ; `.github/workflows/rust.yml` (commentaire) ; `README.md`, `README_FR.md` ; `RELEASING.md` ; `AGENTS.md` ; `THIRD_PARTY_NOTICES.md` ; `.claude/skills/publier/SKILL.md` ; `docs/decisions.md` (DEC-69) ; `docs/hardware-support.md` ; `docs/architecture.md` ; `docs/environnement.md` ; `docs/tests-manuels.md` ; `docs/plan.md` |
| **PR** | ofx-linux-archive |
| **Vérification** | `SUPERVIEW_REQUIRE_CUDA=1 SUPERVIEW_REQUIRE_OPENCL=1 cargo test -p superview-ofx` vert sur la RTX 4070. `check_bundle_zip.sh` vert sur le zip Linux local (glibc demandée : 2.34). Contre-preuves : plancher abaissé à 2.33, bibliothèque sans exports (`libgcc_s` renommée), dossier `Win64` dans une archive Linux, nom sans plateforme : chacune rougit. La branche Windows du script (sortie de `llvm-readobj` relue par `sed`) n'a pas d'`llvm-readobj` ici : éprouvée par l'essai à blanc de `release.yml` sur la branche |

### [2026-11-13] Les fichiers d'une version passent par la page Releases en brouillon, plus par les artefacts (alignement sur OpenTuneBox, étape 7, DEC-73)

| | |
| --- | --- |
| **Constat** | `release.yml` passait les trois livrables par `upload-artifact` (90 jours) puis `download-artifact` vers `create-release` : un quota d'artefacts plein bloque une version ; un essai à blanc gardait ses fichiers 90 jours ; un brouillon `draft=true` poussait une étiquette que la règle d'étiquettes interdit ensuite de supprimer |
| **Cause** | septième et dernière étape du plan d'alignement sur OpenTuneBox (`construire.yml` : brouillon, `gh release upload --clobber`, contrôle de la liste, publication) |
| **Fichiers** | `.github/workflows/release.yml` (job `draft` : notes = *Downloads* + `generate-notes`, brouillon créé ou repris et vidé ; builds en `contents: write`, `persist-credentials: false`, jeton dans la seule étape d'envoi, essai à blanc en `retention-days: 1` ; `create-release` devient `publish` : liste exacte des trois fichiers, `checksums.txt` et attestation sur les fichiers retéléchargés du brouillon, étiquette annotée sauf `draft=true`, `gh release edit --draft=false --latest`/`--prerelease` ; `softprops/action-gh-release` retiré ; `notify` lit `draft` et `publish`) ; `RELEASING.md` ; `.claude/skills/publier/SKILL.md` (brouillon repris, `sha256sum -c` des fichiers publiés) ; `docs/decisions.md` (DEC-73) ; `docs/analyse.md` (E-24 annoté) ; `docs/plan.md` |
| **PR** | ci/release-draft-upload (#199) |
| **Vérification** | `actionlint` 1.7.12 (shellcheck compris) vert. Contre-preuve : un `needs.create-release` resté dans `notify` est signalé. Essai à blanc sur la branche (run 43349266755) : builds verts, `draft` et `publish` sautés, artefacts expirant au bout d'un jour. Essai `version=0.5.1`, `prerelease=true`, `draft=true` (run 43405938037) : brouillon préversion `RC-0.5.1` sur `7f4d863`, exactement les quatre fichiers, aucune étiquette `RC-0.5.1` créée, `sha256sum -c` et `gh attestation verify` verts sur les trois livrables retéléchargés, notes = *Downloads* + #192 et #197 depuis v0.5.0 (les `RN: ignore` exclues) ; brouillon supprimé ensuite. Non essayés : la reprise d'un brouillon laissé par un passage raté, l'étiquette poussée et la publication publique, qui ne tournent qu'à une vraie version (`/publier`) |

### [2026-11-13] `pr-label.yml` lit les étiquettes au moment du passage, plus dans l'événement (DEC-72 amendée)

| | |
| --- | --- |
| **Constat** | à l'ouverture de #198, le passage « opened » de *PR label* a échoué (« found 0 », `LABELS: []`, run 43342023224) alors que `RN: ignore` était posée deux secondes après ; le passage suivant était vert, mais l'échec restait dans l'historique |
| **Cause** | le script lisait `github.event.pull_request.labels`, figé à l'émission de l'événement ; `gh pr create --label` crée la PR puis pose l'étiquette par un second appel, donc l'événement d'ouverture ne la voit jamais |
| **Fichiers** | `.github/workflows/pr-label.yml` (`gh api repos/$REPO/issues/$PR/labels` au début du script, `set -euo pipefail`, `permissions: pull-requests: read`) ; `CONTRIBUTING.md` ; `docs/decisions.md` (DEC-72 amendée) |
| **PR** | ci-hygiene (#198) |
| **Vérification** | `actionlint` vert. Le script extrait du workflow, lancé en local contre l'API : #198 (`RN: ignore`) et #197 (`RN: security`) passent, #189 (seulement `merge`) échoue (« found 0 »), une PR inexistante échoue (l'API en erreur n'est pas lue comme « aucune étiquette »). La contre-preuve de l'ancien comportement est le run 43342023224 lui-même. Non prouvé avant la prochaine ouverture de PR : que le passage « opened » d'une PR créée avec `--label` soit vert |

### [2026-11-13] Hygiène CI : `actionlint` sur les workflows, audit des dépendances chaque lundi, Dependabot cargo groupé (alignement sur OpenTuneBox, étape 6)

| | |
| --- | --- |
| **Constat** | aucun contrôle ne relisait les workflows eux-mêmes (expressions `${{ }}`, paramètres des actions, scripts `run:`) ; une faille publiée contre `Cargo.lock` n'était vue qu'à la PR suivante ; Dependabot cargo ouvrait une PR par crate, sans jour ni plafond ; les checkouts de `rust.yml` et `lint.yml` laissaient le jeton dans `.git/config` sans rien pousser ; le bundle OFX de `rust.yml` restait 90 jours |
| **Cause** | sixième des sept étapes du plan d'alignement sur OpenTuneBox (`tests.yml` : job `actionlint` ; `audit.yml` ; `dependabot.yml`) |
| **Fichiers** | `.github/workflows/lint.yml` (job `actionlint` 1.7.12, SHA-256 vérifié ; `persist-credentials: false`) ; `.github/workflows/audit.yml` (neuf : `cargo audit` et `cargo deny`, lundi 5 h UTC et à la demande, `contents: read`) ; `.github/dependabot.yml` (cargo : lundi 6 h Europe/Paris, 5 PR au plus, mineures et correctifs groupés, préfixe `chore`) ; `.github/workflows/rust.yml` (`persist-credentials: false`, `retention-days: 7` sur le bundle OFX) ; `.github/workflows/release.yml` (`# shellcheck disable=SC2016` motivé : les backticks y sont du Markdown imprimé) ; `RELEASING.md` (*Manual pins*), `docs/architecture.md`, `docs/contrats.md`, `docs/plan.md` ; `CONTRIBUTING.md` et le ruleset `master` du dépôt (réglage, pas un fichier) : *Workflows pass actionlint* ajouté aux contrôles exigés, à la demande de Cédric |
| **PR** | ci-hygiene (#198) |
| **Vérification** | `actionlint` 1.7.12 en local sur les six workflows : seuls signalements avant correction, cinq SC2016 (faux positifs) dans `release.yml` ; vert après. Contre-preuve : sans la directive, `actionlint` sort en 1 ; un `${{ github.nope }}` dans `audit.yml` est signalé (`property "nope" is not defined`). `audit.yml` et `dependabot.yml` ne s'essaient qu'une fois fusionnés (déclenchement à la main, puis la PR Dependabot du lundi) |

### [2026-11-12] `unsafe` interdit hors du plugin, `cargo deny` sur les crates retirées et les versions `*`, `SECURITY.md` complété, garde-fou qui voit `git -C` et `sh -c` (alignement sur OpenTuneBox, étape 5, DEC-70 amendée)

| | |
| --- | --- |
| **Constat** | rien n'empêchait d'ajouter du code `unsafe` à l'application, au cœur ou au banc, qui lisent des fichiers venus d'ailleurs ; `deny.toml` laissait passer une crate retirée de crates.io et une version `*` (pas de `[bans]`, et la CI ne lançait pas `bans`) ; `SECURITY.md` ne disait ni la portée ni comment vérifier un téléchargement ; `garde-fou.sh` ne reconnaissait le push forcé et `reset --hard` qu'écrits tels quels en début de texte, et `settings.json` ne voit que le début de la commande : `git -C x push -f`, `git -c a=b push origin +master` ou `git -C x tag v1` passaient |
| **Cause** | cinquième des sept étapes du plan d'alignement sur OpenTuneBox (`deny.toml`, `unsafe_code = "deny"`, `guard-git.sh`) |
| **Fichiers** | `Cargo.toml` (`[workspace.lints.rust] unsafe_code = "deny"`) ; `crates/superview-ofx/src/lib.rs` et `tests/{cuda,opencl,exports}.rs` (`#![allow(unsafe_code)]` motivé) ; `deny.toml` (`yanked = "deny"`, `[bans]` : `wildcards = "deny"`, `allow-wildcard-paths`, `multiple-versions = "allow"`) ; `.github/workflows/rust.yml` et `Makefile` (`cargo deny … bans …`) ; `SECURITY.md` (*Scope*, *Integrity of the downloads*) ; `.claude/hooks/garde-fou.sh` (git cherché partout, options globales comprises : push forcé, `reset --hard`, `tag`) ; `.claude/settings.json` (`gh pr merge *` et `gh workflow run *` en `ask`) ; `scripts/checks/hooks.sh` (9 cas) ; `AGENTS.md`, `CLAUDE.md`, `docs/architecture.md`, `docs/contrats.md`, `docs/decisions.md` (DEC-70 amendée), `docs/plan.md` |
| **PR** | security/deny-unsafe-guards |
| **Vérification** | `scripts/check.sh` complet vert. `cargo deny --locked check advisories bans licenses sources` vert ; contre-preuve : `serde_json = "*"` dans le banc fait échouer `bans` (`error[wildcard]`). Contre-preuve du lint : un `unsafe {}` dans `superview-core` fait échouer clippy (« usage of an `unsafe` block »). Contre-preuve des hooks : avec l'ancien `garde-fou.sh`, cinq des nouveaux cas de `hooks.sh` rougissent (le cas `sh -c` passait déjà, le texte y figurant tel quel) ; seize commandes essayées à la main, dont six qui doivent passer (push ordinaire, `-f` hors du push, `reset --soft`, branche contenant `tag`, `fetch --tags`). Le garde a aussi bloqué, pendant le travail, une commande de test qui contenait les motifs dans un heredoc : faux positif attendu et documenté |

### [2026-11-12] `CONTRIBUTING.md`, modèles d'issue et de PR, étiquettes `RN:` obligatoires pour les notes de version (alignement sur OpenTuneBox, étape 4, DEC-72)

| | |
| --- | --- |
| **Constat** | pas de `CONTRIBUTING.md` ni de modèle d'issue ou de PR : un rapport de bogue arrivait sans version, GPU, Diagnostic ni journal ; les notes de version rangeaient tout sous *Changes* par la rubrique fourre-tout `"*"`, une PR de CI au même rang qu'un correctif ; la procédure de fusion vivait à part, dans `docs/MERGING.md` |
| **Cause** | quatrième des sept étapes du plan d'alignement sur OpenTuneBox (`CONTRIBUTING.md`, `etiquette-pr.yml`, modèles) |
| **Fichiers** | `CONTRIBUTING.md` (neuf, anglais : signaler un problème, branches `type/short-description`, vérification, doc dans le même commit, titre en phrase, tableau des étiquettes `RN:`, § *Merging* = tout `docs/MERGING.md`, supprimé) ; `.github/PULL_REQUEST_TEMPLATE.md`, `.github/ISSUE_TEMPLATE/{bug,feature,config}.yml` (le bogue demande version, système, GPU et pilote, Diagnostic, journal de l'application ou du plugin) ; `.github/release.yml` (rubriques *New features*, *Improvements*, *Fixes*, *Dependencies*, `RN: ignore` exclue, plus de `"*"`) ; `.github/workflows/pr-label.yml` (neuf : `permissions: {}`, sans checkout, titre et étiquettes par `env:`, concurrence par PR sans annulation, une seule `RN:` connue, Dependabot exempté, titre-nom-de-branche refusé) ; `repo_guards.rs` (mêmes étiquettes dans le workflow, `release.yml` et `CONTRIBUTING.md`, aucun fourre-tout) ; `merge-on-label.yml` (commentaire et `RULE_URL` vers `CONTRIBUTING.md#merging`) ; `AGENTS.md` (ligne `"*"` du tableau remplacée, *Landing a change*) ; `RELEASING.md` (*The notes write themselves*) ; les deux README (renvoi vers `CONTRIBUTING.md`) ; compétence `publier` (PR fusionnées sans étiquette) ; `decisions.md` (DEC-72, DEC-25 partie `"*"` remplacée, liens de DEC-24 et DEC-35) ; `architecture.md`, `docs/README.md`, `plan.md` |
| **PR** | docs/contributing-rn-labels |
| **Vérification** | `the_release_note_labels_agree_everywhere` et sa contre-preuve sur cas fabriqués ; contre-preuve sur le vrai dépôt : `RN: refactor` retirée de `release.yml`, `"*"` remise, `RN: docs` ajoutée au workflow, `RN: security` retirée de `CONTRIBUTING.md` : le test rougit à chaque fois sur la bonne ligne, puis reverdit. Le script du workflow, extrait et lancé sur dix cas (sans étiquette, `merge` seule, deux `RN:`, `RN:` inconnue, titre `docs/…`, Dependabot avec et sans étiquette, titre contenant `$(…)`) : codes attendus ; `shellcheck` propre. Sur GitHub, à faire par l'utilisateur : créer les 7 étiquettes, étiqueter #190, #191 (`RN: ignore`) et #192 (`RN: security`), exiger le contrôle `pr-label` dans la règle de `master`. `scripts/check.sh` complet (`/verify`) |

### [2026-11-12] Un contrôle automatique de la doc, la compétence `docs-sync` et une section Claude Code dans `CLAUDE.md` (alignement sur OpenTuneBox, étape 3)

| | |
| --- | --- |
| **Constat** | rien ne vérifiait la doc : l'index de `decisions.md` avait perdu DEC-65 à DEC-68 sans que personne le voie, `architecture.md` citait `scripts/nvenc-driver-floor.sh` (le fichier est sous `.github/scripts/`), et aucune liste ne disait quels documents relire après tel changement ; le paragraphe `.claude/` d'AGENTS.md décrivait un outil que les autres agents ignorent |
| **Cause** | la cohérence reposait sur la relecture ; troisième des sept étapes du plan d'alignement sur OpenTuneBox (`rust/otb-dev/tests/docs.rs` et sa compétence `docs-sync`) |
| **Fichiers** | `crates/superview-app/src/docs_guards.rs` (neuf, déclaré dans `main.rs` comme `repo_guards.rs`) : liens relatifs et leurs titres, chemins cités entre backticks (et `chemin.rs:élément`, hors journaux historiques ; liste blanche commentée des fichiers supprimés cités exprès), index de `docs/`, numéros `DEC`, `L` et constats donnés une fois, index de `decisions.md` complet, chaque leçon dans `pieges-par-domaine.md`, chaque numéro cité défini ; `repo_guards.rs` (`github_slug` retire emoji et tirets cadratins comme GitHub, titres en double suffixés `-1`) ; `.claude/skills/docs-sync/SKILL.md` (neuf) ; `CLAUDE.md` (section *Specific to Claude Code*, reprise d'AGENTS.md) ; `AGENTS.md` ; `docs/decisions.md` (index DEC-65 à DEC-68) ; `architecture.md`, `contrats.md`, `plan.md` |
| **PR** | docs/docs-sync |
| **Vérification** | les 12 tests de `docs_guards` passent, dont 5 contre-preuves sur cas fabriqués ; chaque contrôle sur fichiers porte un plancher (liens, extraits de code, citations, entrées lues) pour ne pas passer à vide. Contre-preuve sur le vrai dépôt, d'un coup : lien vers `docs/contrat.md`, ancre `#dec-99`, chemin et élément Rust inexistants, un numéro de leçon inexistant, `### DEC-01` en double, ligne DEC-65 retirée de l'index, L-117 retirée de `pieges-par-domaine.md`, `docs/nouveau.md` non indexé : les 7 contrôles rougissent, chacun sur sa faute, puis reverdissent une fois les fichiers rétablis. `scripts/check.sh` complet (`/verify`) |

### [2026-11-12] Un seul plan, `docs/plan.md`, et les pièges rangés par domaine (alignement sur OpenTuneBox, étape 2, DEC-71)

| | |
| --- | --- |
| **Constat** | trois documents disaient où on en était (`SUITE.md`, `PLAN-OFX.md`, `PLAN-LIVRAISON.md`) et se renvoyaient l'un à l'autre ; `PIEGES.md` rangeait 122 leçons par date, et `pieges/` ne tenait qu'une fiche, doublon de L-115 ; `/publier` renvoyait encore à une compétence `/piege` qui n'existe pas |
| **Cause** | chaque plan a été ouvert à côté du précédent au lieu de s'y ajouter ; deuxième des sept étapes du plan d'alignement sur OpenTuneBox |
| **Fichiers** | `docs/plan.md` (neuf : état, à faire, écarté, à savoir, historique) ; `git mv` des deux plans vers `docs/archives/plan-ofx.md` et `plan-livraison.md` (bandeau, liens corrigés) ; `docs/pieges-par-domaine.md` (neuf) ; `SUITE.md`, `PIEGES.md` et `pieges/` supprimés ; `.claude/hooks/debut-session.sh` ; `scripts/checks/hooks.sh` (test du hook) ; `.claude/skills/publier/SKILL.md` ; `AGENTS.md` (règle du plan unique) ; `docs/README.md`, `architecture.md`, `contrats.md`, `decisions.md` (DEC-71, DEC-40 amendée, DEC-70 ajoutée à l'index où elle manquait), renvois « Lot N » de `decisions`, `lecons`, `corrections`, `tests-manuels` |
| **PR** | docs/single-plan |
| **Vérification** | chaque numéro `L-xxx` de l'ancien index figure une fois et une seule dans `pieges-par-domaine.md` (`diff` des deux listes triées, vide). Nouveau test de `hooks.sh` : la tête affichée par le hook est celle de `plan.md` et contient « **État au » ; contre-preuves : hook remis sur `SUITE.md`, puis l'état poussé sous la ligne 15, rouges tous deux. `git grep -nE 'SUITE\.md\|PLAN-OFX\|PLAN-LIVRAISON\|PIEGES\.md\|docs/pieges/'` ne donne plus que des citations historiques (journaux datés, DEC-40, DEC-71). `scripts/check.sh` complet (`/verify`) |

### [2026-11-12] Documents de `docs/` en minuscules, et un index (alignement sur OpenTuneBox, étape 1)

| | |
| --- | --- |
| **Constat** | les noms de `docs/` étaient en MAJUSCULES et aucun index ne disait quel document sert à quoi, alors qu'OpenTuneBox nomme ses documents en minuscules derrière un `docs/README.md` |
| **Cause** | convention héritée, jamais revue ; première des sept étapes du plan d'alignement sur OpenTuneBox approuvé le 2026-11-12 |
| **Fichiers** | `git mv` de `architecture`, `decisions`, `lecons`, `analyse`, `corrections`, `contrats`, `environnement`, `tests-manuels` et des deux archives ; liens corrigés par un seul `sed` sur les fichiers suivis (`CLAUDE.md` et son import `@docs/architecture.md`, `AGENTS.md`, les deux README, `nvenc-driver-floor.sh`, `release.yml`, `rust.sh`, commentaires de `hardware.rs`, `tools.rs`, `opencl.rs`, `window_tests.rs`, tous les journaux) ; `docs/README.md` (neuf) ; `architecture.md` (Arborescence), `AGENTS.md` (*Recording what you learn*). `SUITE`, `PLAN-*`, `PIEGES` et `MERGING` attendent les étapes 2 et 4 |
| **PR** | docs/lowercase-doc-names |
| **Vérification** | `git grep -nE '(ARCHITECTURE\|DECISIONS\|LECONS\|ANALYSE\|CORRECTIONS\|CONTRATS\|ENVIRONNEMENT\|TESTS-MANUELS)\.md\|ANALYSE-passes\|CORRECTIONS-ere'` vide ; aucune citation historique (`git show …:docs/X.md`) n'existait, le `sed` global ne réécrit donc aucun chemin d'un ancien commit. `scripts/check.sh` complet (`/verify`). Aucun test nouveau, donc pas de contre-preuve ; le test de cohérence de la doc vient à l'étape 3 |

### [2026-11-11] Audit de sécurité : pilotes GPU depuis System32, versions immuables et attestées, permissions de Claude Code (DEC-70)

| | |
| --- | --- |
| **Constat** | audit demandé par l'utilisateur (GitHub, Claude Code, code). Voir DEC-70 pour le détail : étiquettes non protégées (règle à `include` vide), versions modifiables après publication, DLL GPU chargées par leur seul nom, `gh api` en écriture autorisé sans question à Claude. En chemin : `cargo deny` échouait aussi sur `master`, à cause d'avis parus après la dernière CI (RUSTSEC-2026-0433, `pulldown-cmark` 0.13.5 ; RUSTSEC-2026-0441, `pin-utils` non maintenu ; `async-executor` et `clipboard-win` retirés de crates.io) |
| **Cause** | une règle GitHub sans cible ne protège rien et ne le dit pas ; `Library::new` suit l'ordre de recherche par défaut de Windows ; les motifs de permission de Claude Code sont des préfixes, si bien qu'un refus sur `gh api -X DELETE` ne couvre pas `gh api <chemin> -X DELETE` |
| **Fichiers** | `crates/superview-ofx/src/gpu.rs` (`load_driver_library`, test Windows), `cuda.rs`, `opencl.rs` ; `.github/workflows/release.yml` (attestation, préversion en brouillon), `rust.yml` et `Makefile` (`cargo deny … sources`) ; `deny.toml` (`[sources]`, exception motivée pour RUSTSEC-2026-0441) ; `Cargo.lock` (`pulldown-cmark` 0.13.6, `async-executor` 1.14.1, `clipboard-win` 5.4.3) ; `.claude/settings.json` ; `README.md`, `README_FR.md`, `RELEASING.md`. Hors dépôt, par l'API : règle d'étiquettes, versions immuables, permissions d'Actions |
| **PR** | security-hardening |
| **Vérification** | `scripts/check.sh` vert. Clippy croisé `--target x86_64-pc-windows-msvc` sur `superview-ofx` (`--all-targets`), avec contre-épreuves : un symbole faux dans la branche Windows, puis dans le test, fait échouer la compilation. `cargo deny check advisories licenses sources` vert ; contre-épreuve : avec `allow-git = []`, l'échec `source-not-allowed` apparaît. Le test Windows a d'abord échoué en CI, à cause du test lui-même : il chargeait la copie par l'ordre par défaut puis, la gardant en mémoire, par `load_driver_library`, et Windows rend un module déjà chargé sous le même nom quels que soient les drapeaux de recherche. Le chargement « pilote » passe donc en premier. Non vérifiable ici, l'attestation et la publication des préversions (prochaine version), Resolve (à la main) |

### [2026-10-28] `pulldown-cmark` 0.13.5 : RUSTSEC-2026-0414 bloquait toute version

| | |
| --- | --- |
| **Constat** | l'essai à blanc du Lot 1 de `archives/plan-livraison.md` a échoué au job `test` de `release.yml`, à l'étape *Audit the dependencies* : `cargo audit` relève une vulnérabilité, aucune version ne pouvait partir, même depuis `master` |
| **Cause** | RUSTSEC-2026-0414 (2026-10-18, gravité 7,5) : croissance exponentielle des événements avec `ENABLE_WIKILINKS` dans `pulldown-cmark` 0.13.4, tiré par `i-slint-common` 1.18.1 ; la base d'avis n'est pas épinglée, à dessein (`release.yml`, commentaire de l'étape) |
| **Fichiers** | `Cargo.lock` (`cargo update -p pulldown-cmark --precise 0.13.5`, rien d'autre ne bouge) |
| **PR** | fix/pulldown-cmark-rustsec |
| **Vérification** | `scripts/check.sh` vert ; `cargo audit` n'est pas installé sur ce poste : c'est le job *Rust coverage and audit* de la PR, puis l'essai à blanc du Lot 1, qui disent l'avis levé |

### [2026-10-27] Le plugin Resolve rend en OpenCL quand Resolve est réglé sur OpenCL (Lot 4c de `archives/plan-ofx.md`)

| | |
| --- | --- |
| **Constat** | le noyau OpenCL du Lot 4b n'était appelé par rien : en mode OpenCL, Resolve faisait tout en CPU (9 à 10 i/s en 4K) |
| **Cause** | `Describe` n'annonçait que CUDA et `Render` ne lisait que `CudaEnabled` |
| **Fichiers** | `crates/superview-ofx/src/plugin.rs` (`Describe` annonce OpenCL, `render_on_opencl`, `GpuWarp<W>`, `DeviceFrame` commun aux deux chemins GPU), `src/journal.rs` (`RenderPath::OpenCl`, `first_failure(path)` remplace `first_cuda_failure`), `AGENTS.md`, `docs/decisions.md` (DEC-68, DEC-66 amendée), `docs/architecture.md`, `docs/archives/plan-ofx.md`, `docs/SUITE.md` |
| **PR** | ofx/opencl-glue |
| **Vérification** | `/verify` plus `SUPERVIEW_REQUIRE_OPENCL=1 SUPERVIEW_REQUIRE_CUDA=1` : tout vert, `tests/opencl.rs` et `tests/cuda.rs` compris · contre-preuves : un drapeau d'échec partagé par CUDA et OpenCL rougit `only_the_first_failure_of_each_gpu_path_is_reported` ; un drapeau de premier rendu partagé rougit `each_path_is_reported_once_per_instance` · bundle construit (`build_bundle.sh`) · **dans Resolve** (Lot 4d, `tests-manuels.md`) : journal « OpenCL », export égal à CUDA à l'écart de Resolve près, 13 i/s comme le témoin ; le journal ne dit plus « frames render on the CPU » quand seul CUDA manque · **non testé** : AMD, Linux, l'Intel UHD dans Resolve (grisée par Resolve en présence de la RTX ; noyau vérifié par `tests/opencl.rs`) |

### [2026-10-26] Un noyau OpenCL pour le plugin Resolve, pas encore relié à l'hôte (Lot 4b de `archives/plan-ofx.md`)

| | |
| --- | --- |
| **Constat** | sans chemin OpenCL, le plugin rend en CPU sur AMD et Intel, et sur NVIDIA quand Resolve est réglé sur OpenCL (9 à 10 i/s en 4K, sonde du Lot 4a) |
| **Cause** | seul CUDA était écrit (DEC-66) |
| **Fichiers** | `crates/superview-ofx/src/opencl.rs` (chargeur, noyau OpenCL C sur tampons, `check_buffer`, `Warp`, aides de test), `src/gpu.rs` (`PerContext` sorti de `cuda.rs`, message sans « CUDA »), `src/cuda.rs`, `src/plugin.rs`, `src/lib.rs`, `tests/opencl.rs`, `AGENTS.md`, `docs/environnement.md`, `docs/architecture.md`, `docs/decisions.md` (DEC-66, nom de `PerContext`), `docs/archives/plan-ofx.md`, `docs/SUITE.md` |
| **PR** | ofx-opencl-module |
| **Vérification** | `/verify`, plus `SUPERVIEW_REQUIRE_OPENCL=1 SUPERVIEW_REQUIRE_CUDA=1` : `tests/opencl.rs` vert sur la RTX 3050 Ti **et** l'Intel UHD · contre-preuves : un noyau qui lit `x` au lieu de `map[x]` rougit le test pixel sur les deux appareils (seul le cas identité passe, comme il se doit) ; `check_buffer` sans `first_row` rougit `a_band_needs_the_rows_below_it_too` ; `PerContext` qui ne mémorise plus l'échec rougit `a_kernel_that_failed_is_not_loaded_again_in_the_same_context` · non testé : l'échec de compilation (pas d'injection possible, chemin du journal de compilation), AMD (aucun matériel), Linux (Lot 5) |

### [2026-10-26] Un test de la cascade VAAPI échouait quand le dossier de session tirait « qp » (L-123)

| | |
| --- | --- |
| **Constat** | `a_driver_that_refuses_both_modes_leaves_the_cpu_encoder_a_bitrate` a échoué sur la CI Linux de #181, une PR de documentation : la commande d'encodage contenait `/superview-qpPNs1/x.pgm` |
| **Cause** | l'absence de `-qp` était vérifiée par sous-chaîne sur toute la ligne, chemins compris ; le nom aléatoire du dossier de session la contient environ une fois sur 3 800 |
| **Fichiers** | `crates/superview-core/tests/pipeline_constant_quality.rs` (`has_flag`, test `a_flag_inside_a_path_is_not_a_flag`), `docs/lecons.md` (L-123), `docs/PIEGES.md` |
| **PR** | fix/flaky-qp-substring |
| **Vérification** | le fichier est Unix seulement : passé par la CI Linux, pas sur le poste Windows · contre-preuve compilée à part avec `rustc` : sur la ligne de l'échec, `contains` rougit les assertions du nouveau test, `has_flag` les passe |

### [2026-10-26] Un noyau CUDA qui ne se charge pas n'est plus recompilé à chaque trame (DEC-66 amendée)

| | |
| --- | --- |
| **Constat** | sur une carte antérieure à `sm_50` ou un pilote trop ancien pour le PTX 6.0, `Warp::new` échouait à chaque trame CUDA : le plugin recompilait le PTX pour rien avant que Resolve refasse la trame en CPU |
| **Cause** | un échec laissait l'état GPU de l'instance vide, donc « à charger » à la trame suivante |
| **Fichiers** | `crates/superview-ofx/src/cuda.rs` (`PerContext`, `Warp::context` retiré), `plugin.rs`, `docs/decisions.md` (DEC-66), `docs/archives/plan-ofx.md` (Lot 3), `docs/SUITE.md` |
| **PR** | fix/ofx-cuda-kernel-once |
| **Vérification** | `/verify`, plus `SUPERVIEW_REQUIRE_CUDA=1` sur la RTX 3050 Ti · contre-preuves : l'échec non mémorisé, le contexte ignoré, l'ancien noyau gardé pendant le chargement du nouveau ; chacune rougit son test. Non vérifié sur une vraie carte pré-Maxwell (aucune à disposition) |

### [2026-10-26] Le plugin Resolve a un journal (DEC-65 amendée)

| | |
| --- | --- |
| **Constat** | aucun logger n'était installé dans le plugin : ses erreurs n'allaient nulle part, et un utilisateur sans NVIDIA ne pouvait pas savoir qu'il tournait en CPU, ni pourquoi CUDA n'était pas annoncé ; un échec CUDA était un `error!` à chaque trame |
| **Cause** | prototype (DEC-65) ; et, trouvé en ouvrant le fork, `ofx::registry` journalise **chaque message de l'hôte au niveau info** : un logger naïf aurait écrit plusieurs lignes par trame |
| **Fichiers** | `crates/superview-ofx/src/journal.rs` (neuf), `plugin.rs`, `cuda.rs` (`Driver::load_error`), `superview-core/src/logfile.rs` (`FileLogger`, `format_line`, `format_utc` venus de `superview-app/src/journal.rs`), `tests/journal.rs` et `tests/journal_unwritable.rs` (neufs) |
| **PR** | feat/ofx-journal |
| **Vérification** | `/verify` · contre-preuves : `PathLog` qui signale toujours, l'échec CUDA toujours signalé, le fork admis à info, `install` sans `OnceLock`, sans plafond, et une ouverture qui panique font chacune rougir leur test · vu dans Resolve en CUDA et en OpenCL (`docs/tests-manuels.md`, *Journal*) |

### [2026-10-26] Les vérifications trouvent ffmpeg dans `SUPERVIEW_FFMPEG_DIR`, comme les tests

| | |
| --- | --- |
| **Constat** | sur le poste Windows de l'utilisateur, `scripts/check.sh` complet échouait avant les tests : « ffmpeg et ffprobe sont requis » ; il fallait mettre le dossier de ffmpeg dans le `PATH` à la main pour chaque commit |
| **Cause** | le pré-contrôle de `scripts/checks/rust.sh` ne cherchait que dans le `PATH` (`command -v`), alors que les tests passent par `ToolResolver`, qui lit d'abord `SUPERVIEW_FFMPEG_DIR` ; mesuré : sans ffmpeg dans le `PATH`, la suite passe (0 échec) |
| **Fichiers** | `scripts/lib/outils.sh` (nouveau), `scripts/checks/rust.sh`, `scripts/checks/outils.sh` (nouveau), `.github/workflows/lint.yml` (job `ffmpeg-lookup`), `docs/architecture.md` |
| **PR** | fix/check-ffmpeg-dir |
| **Règle** | L-121 : le pré-contrôle reprend l'ordre de recherche du code ; son test vide le `PATH` |
| **Vérification** | `bash scripts/checks/outils.sh` ✅ (5 cas) · contre-preuves : l'ancienne recherche (`PATH` seul), la recherche sans test d'absolu, et sans repli sur le `PATH` font chacune rougir leur cas ✅ ; un premier cas muet (sous-shell qui perdait l'échec) corrigé avant · `scripts/check.sh` complet sur ce poste, ffmpeg absent du `PATH` ✅ |

### [2026-10-26] Les hooks Claude Code lisent leur entrée sans `python3`

| | |
| --- | --- |
| **Constat** | sur le poste Windows de l'utilisateur, aucun des trois hooks de `.claude/hooks` n'agissait : le garde-fou laissait passer `git reset --hard`, la vérification rapide après un Edit ne se lançait jamais, le garde-fou anti-boucle du hook de fin ne se déclenchait jamais |
| **Cause** | ils lisaient le JSON par `python3 … 2>/dev/null` ; sous Windows, `python3` est le raccourci du Microsoft Store, qui échoue (code 49), et un champ vide passait pour une réponse |
| **Fichiers** | `.claude/hooks/json.sh` (nouveau, Perl et `JSON::PP`), `garde-fou.sh`, `apres-modif.sh` (aussi : un chemin Windows sous `\.claude\` est sauté comme `/.claude/`), `avant-fin.sh`, `scripts/checks/hooks.sh` (nouveau), `.github/workflows/lint.yml` (job `claude-hooks`), `docs/environnement.md` |
| **PR** | fix/hooks-sans-python |
| **Règle** | L-119 : une entrée illisible fait échouer le hook du côté sûr ; le test retire l'outil absent ailleurs |
| **Vérification** | `bash scripts/checks/hooks.sh` ✅ (11 cas, `python3` remplacé par un faux qui rend 49) · contre-preuve : les hooks de `master` remis, 7 cas rougissent ✅ ; deux cas étaient muets et ont été corrigés (l'anti-boucle passait parce que le faux `check.sh` rendait 0, il rend 1 ; le motif `\.claude\` retiré rougit son cas ✅) · en vrai : sur ce poste, l'Edit qui retirait ce motif a déclenché `apres-modif.sh`, qui a lancé `check.sh --fast` — la première fois depuis que le hook existe |

### [2026-10-26] `h264_d3d12va` et `hevc_d3d12va` encodent sans images B ; la sonde envoie huit trames (DEC-67)

| | |
| --- | --- |
| **Constat** | sur le poste Windows de l'utilisateur (RTX 3050 Ti, pilote 617.42), `h264_d3d12va` passait la sonde puis chaque vraie conversion se repliait sur `libx264` ; `a_device_frame_encoder_runs_the_whole_pipeline` rouge |
| **Cause** | double : D3D12 avec les images B que ffmpeg demande par défaut encode deux trames et échoue à la troisième (H.264 et HEVC) ; la sonde n'en envoyait qu'une (`d=0.04`), donc ne pouvait pas le voir |
| **Essais écartés** | `-async_depth 1`, `-rc_mode CBR/VBR/CQP`, `-profile main`, `-coder cavlc`, `-me_precision` : tous échouent à la 3ᵉ trame ; `-g 1` passe mais n'encode que des images I |
| **Fichiers** | `crates/superview-core/src/encode/args.rs` (`-bf 0`), `src/encode/args/tests.rs`, `src/probe.rs` (`PROBE_DURATION`), `src/probe/tests.rs`, `tests/recorded_probe_args.rs`, `tests/recorded_encode_args.rs`, README.md et README_FR.md (« quelques images »), `docs/contrats.md`, `docs/decisions.md` (DEC-67, DEC-05 amendée) |
| **PR** | #175 |
| **Règle** | L-120 : la sonde reproduit ce qui distingue la conversion de son début |
| **Vérification** | sur ce poste, `SUPERVIEW_REQUIRE_FFMPEG=1 cargo test --test real_ffmpeg a_device_frame` ✅ (`using h264_d3d12va`) · contre-preuve `-bf 0` retiré : `d3d12_encoders_are_asked_for_no_b_frames` et les deux fixtures rougissent ✅, la sonde refuse `h264_d3d12va` au démarrage avec `Encode failed` et le test de bout en bout se saute (muet, attendu, DEC-67) · contre-preuve sonde à une trame : d'abord **muette** (l'écart de fixture recopiait `PROBE_DURATION`), corrigée en littéral et par `the_probe_sends_enough_frames_to_reach_a_reference_frame` ; les deux rougissent ✅ |

### [2026-10-25] Le plugin Resolve lit en temps réel : rendu CUDA et `FullySafe` (DEC-66)

| | |
| --- | --- |
| **Constat** | dans Resolve 21.1.1 gratuit (RTX 3050 Ti Laptop 4 Go), un clip 2,7K H.264 en timeline 4K lisait à environ 30 i/s sans l'effet, 6 à 10 avec |
| **Cause** | double : un effet CPU seul fait descendre et remonter chaque trame (133 Mo) entre la carte et la mémoire, environ 150 ms par trame hors du plugin ; et avec `InstanceSafe` Resolve reste sur un chemin lent même une fois ces copies supprimées |
| **Essais écartés** | seize fils CPU : le calcul passe de 18 à 14 ms (borné par la mémoire) et la lecture **baisse** (le décodage de l'hôte manque de cœurs) ; deux fils gardés pour le repli. Le CUDA seul : plugin à 0,06 ms par trame, lecture à 8 i/s |
| **Fichiers** | `crates/superview-ofx/src/cuda.rs` (nouveau), `src/plugin.rs`, `src/lib.rs`, `tests/cuda.rs` (nouveau), `Cargo.toml` (`libloading`, `ofx_sys`), `docs/decisions.md` (DEC-66, DEC-65 amendée), `docs/tests-manuels.md`, `docs/environnement.md`, `AGENTS.md` |
| **PR** | pas encore ouverte (branche `feat/ofx-plugin`) |
| **Règle** | L-118 : mesurer le plugin *et* le rythme de l'hôte ; quand le plugin ne pèse plus, chercher dans ce qu'il déclare |
| **Vérification** | `SUPERVIEW_REQUIRE_CUDA=1 cargo test -p superview-ofx` ✅ (13 tests) · contre-preuve : un noyau qui lit `x` au lieu de `map[x]` fait rougir `the_gpu_warp_gives_the_pixels_of_the_cpu_warp` ✅ · à la main dans Resolve : 29,97 i/s en 4K, export 4K de `DJI_0221.MP4` comparé à l'application, 38 à 41 dB contre 19 à 25 pour un étirement simple, aucune bande ✅ · `scripts/check.sh` complet ❌ sur ce poste, pour deux raisons sans lien : ffmpeg hors du `PATH`, et `a_device_frame_encoder_runs_the_whole_pipeline` (`h264_d3d12va` passe la sonde mais échoue en vraie conversion, à traiter à part) |

### [2026-10-22] Polices de la maquette embarquées et capture du README remplacée (DEC-63, refonte de l'interface, PR 7)

| | |
| --- | --- |
| **Constat** | la fenêtre était composée dans la police du système, la maquette en IBM Plex Sans et Sora ; `.github/sample-gui.png` montrait encore la fenêtre d'avant la refonte |
| **Cause** | dernière étape du plan de la refonte, non encore faite |
| **Fichiers** | `ui/fonts/` (5 polices, 2 licences), `ui/main.slint`, `THIRD_PARTY_NOTICES.md`, `src/repo_guards.rs`, `.github/sample-gui.png`, README.md et README_FR.md (arborescence), `docs/decisions.md` (DEC-63) |
| **Règle** | une police embarquée est une dépendance redistribuée : sa licence voyage avec chaque copie, et un test le vérifie |
| **Vérification** | contre-preuve : la licence retirée des notices fait rougir `every_embedded_font_has_its_licence_in_the_shipped_notices` ; capture Xvfb (`ffmpeg -f x11grab -draw_mouse 0`) montrant les deux polices ; `scripts/check.sh` ; essai à la main par l'utilisateur avant la PR |

### [2026-10-22] L'identifiant de la fenêtre n'est plus un pseudo : `superview` (DEC-64)

| | |
| --- | --- |
| **Constat** | sous Kubuntu (KDE, Wayland) avec Gear Lever : l'icône de la fenêtre n'est pas celle de l'application, et un lanceur épinglé à la barre des tâches ne démarre plus l'application ; sous Windows l'icône est bonne. L'utilisateur ne veut pas son identifiant dans l'application |
| **Cause** | l'identifiant de la fenêtre, `com.canaill51.superview`, ne correspond à aucun `.desktop` : Gear Lever écrit `superview.desktop`. KWin n'associe la fenêtre qu'à un fichier du même nom que l'identifiant |
| **Essai écarté** | `StartupWMClass` dans le `.desktop` : déjà mesuré sans effet sous Wayland (archives Go, 2026-10-14) ; retiré avant le commit |
| **Fichiers** | `src/main.rs` et `packaging/linux/build_appimage.sh` (`APP_ID`), `docs/decisions.md` (DEC-64), `docs/tests-manuels.md` |
| **Vérification** | `scripts/check.sh` ; à la main : l'application lancée par `cargo run` annonce `superview` et doit montrer la bonne icône grâce au `superview.desktop` de Gear Lever déjà présent, puis une AppImage reconstruite, intégrée par Gear Lever et épinglée |

### [2026-10-22] Aperçu vivant de la distorsion (DEC-62, refonte de l'interface, PR 6)

| | |
| --- | --- |
| **Constat** | la colonne gauche était vide sous « Output file » ; la maquette y montre la grille de la source et celle de la sortie |
| **Cause** | fonction prévue au plan de la refonte, non encore faite |
| **Fichiers** | `superview-core/src/pgm.rs` (`source_x_for_output_x` extraite de `write_maps`), `superview-app/src/preview.rs` (nouveau), `src/app.rs` (`apply_preview`), `ui/main.slint`, `src/app_tests.rs`, `src/window_tests.rs`, `docs/decisions.md` (DEC-62), README.md et README_FR.md |
| **Règle** | quand une valeur dérive d'une formule du cœur, l'afficher par la fonction du cœur et non par une copie : l'extraction est prouvée par les empreintes dorées (inchangées) et par un test qui compare la fonction à chaque échantillon de la carte écrite |
| **Essai** | un test d'application a trouvé un défaut : la case un-squeeze est liée en double sens, donc `get_squeeze() != view.squeeze` était déjà faux quand `apply_view` comparait et l'aperçu ne changeait jamais ; la fenêtre retient désormais le mode dessiné. Une capture Xvfb en mode un-squeeze a montré la grille source de 312 px comprimée dans une boîte de 236 px : la boîte suit maintenant la taille de l'image, et deux grilles 16:9 de 312 px ne tenant pas (562 px dans 560), ce mode en dessine deux de 270×152 |
| **Vérification** | contre-preuves : signe de la formule inversé → `widening_stretches_the_edges_and_keeps_the_ends` rougit ; condition d'`apply_view` d'origine → `the_distortion_preview_follows_the_squeeze_switch` rougit ; écart de 400 px entre les grilles → le test de disposition rougit ; captures Xvfb en Dark et en Light, modes élargir et un-squeeze ; `scripts/check.sh` |

### [2026-10-21] La fenêtre suit la maquette cyan validée (DEC-61, refonte de l'interface, PR d'alignement)

| | |
| --- | --- |
| **Constat** | à l'essai, l'utilisateur voit une fenêtre différente de la maquette : barre de six boutons en haut, titre en double, carte de conversion sans pastille ni pourcentage, colonne droite de même fond que la gauche |
| **Cause** | le plan de la refonte avait gardé la barre de boutons « en haut, centrée » sans la comparer à la maquette |
| **Fichiers** | `ui/main.slint` (disposition), `ui/components.slint` (`Pill`, fond des boutons, étiquette de la barre), `src/window_tests.rs`, `docs/decisions.md` (DEC-61) |
| **Règle** | avant d'écrire la disposition d'une maquette validée, relire la maquette elle-même et pas le plan qui la résume ; une remarque de l'utilisateur sur l'écart se traite par le texte de la maquette |
| **Relecture** | la ligne Hardware est plafonnée à trois lignes (`height: min(preferred, 48px)` : un `max-height` seul perdait contre la hauteur minimale du texte replié) et le test prend le pire cas réel (préfixe + deux raisons de `PROBE_REASON_BUDGET`) ; bouton désactivé sans fond ; texte de la pastille testé ; vocabulaire « toolbar » retiré des tests |
| **Essai à la main** | un vide visible sous la ligne Hardware : les espacements dépassaient ceux de la maquette (étiquette à 12 px de son champ au lieu de 6, ligne du pourcentage plus haute) ; refaits à l'identique, fenêtre 570 px au lieu de 620, textes variables plafonnés, étiquette « Input format » retirée |
| **Vérification** | `the_buttons_and_the_settings_sit_where_the_mockup_puts_them` (place de chaque bouton) et `the_right_column_fits_with_the_longest_texts` (rouge à 560 puis 600 px : mesuré) ; captures Xvfb en Dark et en Light ; essai à la main par l'utilisateur avant la PR ; `scripts/check.sh` |

### [2026-10-21] Vignette et ligne de spécifications du fichier d'entrée (DEC-60, refonte de l'interface, PR 5)

| | |
| --- | --- |
| **Constat** | la carte du fichier avait un cadre vide et ne disait rien du fichier |
| **Cause** | aucun module du cœur ne décodait une image ; `process.rs` ne capture que du texte |
| **Fichiers** | `superview-core/src/thumbnail.rs` (+ `thumbnail/tests.rs`, `tests/real_ffmpeg.rs`), `superview-app/src/{engine,app,state,format}.rs`, `ui/main.slint`, tests d'application et de format, `docs/decisions.md` (DEC-60), README.md et README_FR.md |
| **Règle** | un travail d'arrière-plan qui répond à un choix de l'utilisateur porte la génération du choix et se jette s'il arrive après le suivant ; une image facultative n'ouvre jamais de popup |
| **Relecture** | le fil de vignette possède un dossier et un processus : il est attendu à la fermeture (l'en-tête d'`app.rs` le dit) ; `thumbnail_time` testé, et sa version d'origine laissait passer NaN (`clamp` le conserve) ; chemin de sortie préfixé `file:` |
| **Essai à la main** | durée « 1m55.991s » arrondie à la seconde ; boutons grisés (le principal, le segment choisi) lisibles : fond de surface et texte atténué au lieu d'une opacité de 50 % |
| **Vérification** | rouges chacun avec le défaut réintroduit (mesuré) : annulation non transmise (`a_cancelled_thumbnail_starts_nothing_and_leaves_nothing`), `pad` retiré (`a_thumbnail_is_a_real_frame_fitted_in_the_card`), `-f mov` retiré (test des arguments), génération comparée par `<=` (test d'état et scénario « thumbnail stale »), cadre non vidé (« thumbnail replaced by a failure »), fil non attendu à la fermeture (« thumbnail shutdown ») ; extraction réelle sous ffmpeg (`SUPERVIEW_REQUIRE_FFMPEG=1`), annulation sans processus ni dossier laissés ; `scripts/check.sh` |

### [2026-10-21] Fenêtre 1000×520 : carte du fichier, qualité en segments, interrupteur (DEC-59, refonte de l'interface, PR 4)

| | |
| --- | --- |
| **Constat** | une fenêtre de 860×332 aux contrôles Slint par défaut ; un popup Error à message long dont le bouton OK sortait de la fenêtre |
| **Cause** | pas de composant maison pour la qualité et l'option un-squeeze ; le texte du popup n'avait ni défilement ni plafond |
| **Fichiers** | `ui/components.slint` (`SegmentedControl`, `Switch`), `ui/main.slint` (deux colonnes, carte du fichier, popup Error défilant), `src/window_tests.rs` (disposition, segments, carte, long message), `docs/decisions.md` (DEC-59) |
| **Règle** | un composant remplaçant un widget garde ses libellés accessibles uniques : la carte du fichier a le sien (« Input video ») pour ne pas doubler « Choose input file » ; un test de débordement se prouve avec l'ancien code (OK à y=2773 sans défilement, mesuré) |
| **Relecture** | l'action d'accessibilité des segments, de l'interrupteur et de la carte respecte `enabled` ; anneau de focus (Tab les atteint) ; « cochez » devient « activez » dans les deux README |
| **Vérification** | `a_long_error_scrolls_and_keeps_its_button_in_the_window` rouge sans le `ScrollView` ; `the_file_card_chooses_the_input` rouge si la carte ignore `enabled` ; `a_locked_control_ignores_the_accessible_action` rouge sans la garde `enabled` ni celle du segment déjà choisi ; `the_right_column_fits_with_the_longest_texts` rouge avec une fenêtre plus basse ; captures Xvfb en Dark et Light, et du popup Error avec 30 lignes ; `scripts/check.sh` |

### [2026-10-21] Barre de progression rouge, verte et lissée (DEC-58, refonte de l'interface, PR 3)

| | |
| --- | --- |
| **Constat** | une barre Slint d'un seul aspect, qui avançait par à-coups |
| **Cause** | `ProgressIndicator` n'a ni couleur d'état ni animation réglables |
| **Fichiers** | `ui/components.slint` (`BarState`, `ProgressBar`), `ui/main.slint`, `src/state.rs` (`BarState`, transitions), `src/app.rs` (`apply_view`), `src/state/tests.rs`, `src/window_tests.rs`, `src/app_tests.rs`, `docs/decisions.md` (DEC-58) |
| **Règle** | un état d'affichage se fixe là où l'état métier change déjà, pas dans la colle ; un test de couleur compare tous les états entre eux, pas un seul |
| **Vérification** | rouges chacun avec le défaut réintroduit (mesuré) : Done remplacé par Idle (`the_bar_turns_done_on_success`, `a_new_input_resets_the_bar`) ; Stopped retiré de l'échec (test d'état et scénario d'échec) ; arms Idle et Stopped intervertis dans `apply_view` (scénarios d'`app_tests.rs`) ; rôle `progress-indicator` retiré (`the_bar_changes_colour_with_its_state`) ; `scripts/check.sh` |
| **Relecture** | la barre garde son rôle accessible et sa valeur (le `ProgressIndicator` les avait) ; DEC-58 précise que seul un nouveau fichier d'entrée remet la barre à zéro |

### [2026-10-21] Menu Theme et palette cyan (DEC-57, refonte de l'interface, PR 2)

| | |
| --- | --- |
| **Constat** | thème sombre forcé, couleurs en dur (`#5aa9ff`, `#a8a8a8`, `#ff7070`, voile) dans `main.slint`, aucune couleur d'accent |
| **Cause** | `Palette` de Slint est en lecture seule : l'accent et le thème clair n'étaient pas réglables sans global propre |
| **Fichiers** | `ui/theme.slint` et `ui/components.slint` (nouveaux), `ui/main.slint` (menu Theme, `AppButton`, `Card`, couleurs par `Theme`), `src/prefs.rs` (`theme`, `THEMES`), `src/state.rs` (`theme_changed`), `src/app.rs`, `src/window_tests.rs`, `docs/decisions.md` (DEC-57), README.md et README_FR.md |
| **Règle** | un composant maison garde le rôle et le libellé accessibles du widget qu'il remplace, sinon les tests de fenêtre ne le trouvent plus (le texte interne en `accessible-role: none`, sinon le libellé existe deux fois) ; un nouveau modèle de menu sélectionne son premier élément : fixer le choix après |
| **Relecture** | le premier clic souris était perdu : un `FocusScope` pleine taille au-dessus du `TouchArea` prenait l'appui pour le focus (corrigé : largeur 0, comme le `Button` de Slint ; `an_active_button_answers_the_first_mouse_click`, rouge avant) ; accent clair foncé à `#0a7385` (contraste ≥ 4,5:1 avec le blanc) ; `Palette.color-scheme` vérifié (`scheme-dark`) ; Entrée ignorée sur un bouton désactivé |
| **Vérification** | `the_theme_menu_switches_the_colours` rouge sans `Theme.name = root.theme`, `the_theme_defaults_to_dark_and_an_unknown_one_becomes_dark` rouge sans le filtre de `sanitized` (mesuré) ; captures Xvfb en Light et en Dark ; `scripts/check.sh` |

### [2026-10-21] Fenêtre 860×332 : réglages à gauche, panneau de conversion à droite (DEC-56, étude d'interface, PR 1)

| | |
| --- | --- |
| **Constat** | fenêtre de 980×470 aux menus étirés, valeurs loin de leurs libellés, Status, Results et Hardware au-dessus de la barre |
| **Cause** | une seule colonne pour tout, sans largeur propre aux menus |
| **Fichiers** | `superview-app/ui/main.slint` (en-tête sur une ligne, `GridLayout` à gauche avec Hardware dessous, panneau à droite, 860×332), `src/window_tests.rs` (tailles, `the_conversion_panel_sits_beside_the_settings`), `docs/decisions.md` (DEC-56, DEC-54 remplacée), `docs/architecture.md` |
| **Règle** | une disposition se prouve par les positions des éléments, pas par les textes ; l'ajustement des textes à la vraie police se juge sur une capture |
| **Vérification** | le nouveau test rouge sur l'ancienne mise en page (« a menu ends at x=968, past the panel that starts at x=12 »), vert ensuite ; capture sous Xvfb à 860×332 ; `scripts/check.sh` |

### [2026-10-21] Les journaux gardent Go dans leur texte, archivés plutôt que réécrits (DEC-55, plan « traces de Go », PR 5)

| | |
| --- | --- |
| **Constat** | les journaux mêlaient plus de 2 000 lignes d'histoire Go au vivant ; leurs bandeaux disaient que `internal/common/` existait ; 22 liens pointaient vers des fichiers supprimés ; 7 lignes de `PIEGES.md` parlaient d'outils disparus |
| **Cause** | DEC-49 avait laissé les journaux « pas réécrits » sans les situer |
| **Fichiers** | bandeau « Go et Fyne » dans `LECONS`, `ANALYSE`, `CORRECTIONS`, `DECISIONS`, `archives/analyse-passes-3-a-13` (`CONTRATS` en avait déjà un) ; les entrées d'avant le 2026-10-17 déplacées dans `archives/corrections-ere-go.md` (titre-renvoi laissé ici, liens relatifs ajustés) ; `PIEGES.md` : section « Historique (Go) » ; liens vers `cmd/`, `internal/` remplacés par du texte ; DEC-55 |
| **Règle** | on archive, on ne réécrit pas : le contenu d'une entrée ne change jamais, seule sa place |
| **Vérification** | script de liens relatifs sur tous les `.md` : 0 cassé (22 avant) ; les entrées archivées ne diffèrent de l'original que par 40 liens relatifs (38 lignes) (`../` ajouté) ; `scripts/check.sh` |

### [2026-10-21] Les noms hérités de Go sont renommés (plan « traces de Go », PR 4)

| | |
| --- | --- |
| **Constat** | `parse_go_float`, une quinzaine de tests (`*_match_the_go_oracle`, `the_constants_are_gos`…), les fichiers `tests/parity_*.rs`, le dossier `fixtures/parity/` et quatre `reason` de `allow(clippy::too_many_arguments)` portaient le nom de Go |
| **Cause** | Go retiré en DEC-49 sans repasser sur les noms |
| **Fichiers** | `parse_go_float` → `parse_ffprobe_float` ; `parity_*.rs` → `recorded_*.rs` (`parity_oracle.rs` → `recorded_pgm_specs.rs`) ; `fixtures/parity/` → `fixtures/recorded/` (`git mv`, contenu gelé inchangé) ; `parity_video` → `recorded_video` ; tests renommés sans « go » ; AGENTS, ARCHITECTURE, CONTRATS (chemins) |
| **Règle** | un nom décrit le comportement ou dit « enregistré » / « v0.2.9 », jamais « Go » ; les `// Go: TestParity_*` et « oracle Go » restent (généalogie des fixtures). Les journaux gardent les anciens noms (PR 5) |
| **Vérification** | la liste des tests (`cargo test -- --list`) avant et après : 646 des deux côtés, seuls des noms changent (21 lignes, fichiers de tests compris) ; `scripts/check.sh` vert ; contre-épreuve : un octet changé dans une fixture fait rougir son test |

### [2026-10-21] Les commentaires du code Rust ne renvoient plus à Go (plan « traces de Go », PR 3)

| | |
| --- | --- |
| **Constat** | ~720 lignes de commentaires (66 fichiers) citaient des fonctions ou des tests Go (« (Go: `fn`) », « Port of … », « Deliberate differences from the Go code ») |
| **Cause** | Go retiré en DEC-49 sans repasser sur les commentaires |
| **Fichiers** | les `.rs` et `main.slint` des trois crates ; commentaires seulement, aucun code, aucune chaîne, aucun identifiant |
| **Règle** | retirer le renvoi, garder le pourquoi ; restent les fixtures enregistrées par l'oracle Go, les écarts voulus avec la v0.2.9 (DEC-43, 45, 52, 53) et les règles de `strconv.ParseFloat` suivies par `parse_go_float` |
| **Reste (PR 4)** | identifiants et chaînes : `parse_go_float`, `*_match_the_go_*`, `the_constants_are_gos`, `validate_bitrate_messages_are_gos`, `reason = "…Go…"` des `allow(clippy::too_many_arguments)`, `"errors.Is looks through %w"`, « LookPath » dans `tools/tests.rs` ; les `// Go: TestParity_*` des tests de parité sont gardés (fixtures enregistrées par l'oracle Go) |
| **Vérification** | `git diff -U0 -- crates/ \| grep '^[-+]' \| grep -vE '^(\+\+\+\|---)' \| grep -vE '^[-+]\s*(//\|#\[doc)'` vide ; `scripts/check.sh` vert |

### [2026-10-21] Les docs vivantes ne parlent plus de Go que par une phrase d'histoire (plan « traces de Go », PR 2)

| | |
| --- | --- |
| **Constat** | AGENTS, ARCHITECTURE, ENVIRONNEMENT, SUITE, RELEASING et des commentaires de `Cargo.toml`, `main.slint`, `build*.rs`, `rust.yml` racontaient encore Go (21 lignes de SUITE pour le portage, « Go carried them… », renvois à `gui_main.go`) |
| **Cause** | Go retiré en DEC-49 sans repasser sur la prose |
| **Fichiers** | les fichiers ci-dessus ; SUITE.md : l'historique du portage condensé en 3 lignes (résumé par phase dans DEC-43 ; journal complet : `git show b6cd5f8:docs/SUITE.md`) |
| **Règle** | une seule phrase d'histoire (« Go + Fyne jusqu'à la v0.2.9 ; retiré en DEC-49 ; `git show v0.2.9:<chemin>` ») ; les textes utiles restent (fixtures gelées = spécification, `powi(2)`, tableau des décisions) reformulés sans « Go » |
| **Vérification** | `scripts/check.sh` ; `git grep -n -E "\bGo\b\|Fyne"` sur ces fichiers ne rend que l'unique phrase d'histoire de chaque fichier touché, les fixtures citées comme telles et les deux commentaires de `build_support.rs` et `main.slint` |

### [2026-10-21] Le workspace Cargo remonte de `rust/` à la racine (plan « traces de Go », PR 1)

| | |
| --- | --- |
| **Constat** | `rust/` n'existait que parce que le code Go occupait la racine ; Go retiré (DEC-49), le dossier ne servait plus qu'à allonger chaque chemin et chaque commande |
| **Cause** | héritage de la cohabitation Go/Rust pendant le port |
| **Fichiers** | `git mv` de `Cargo.toml`, `Cargo.lock`, `crates/`, `deny.toml`, `rust-toolchain.toml` ; chemins relatifs de `build.rs`, `main.rs`, `repo_guards.rs`, `config/tests.rs` (`../../..` → `../..`) ; `rust.yml` et `release.yml` (`working-directory`, `workspaces`, `target/`, `lcov.info`) ; `dependabot.yml` (`directory: "/"`, sinon les mises à jour cargo s'arrêtaient sans erreur) ; `Makefile`, `scripts/checks/rust.sh`, `build_appimage.sh`, `.gitignore`, docs vivantes (les journaux gardent `rust/`, c'est l'histoire) |
| **PR** | Move the Cargo workspace from rust/ to the repository root |
| **Vérification** | `cargo clean` puis `scripts/check.sh` vert (un `target/` déplacé garde les anciens `CARGO_MANIFEST_DIR` : le test de parité ne trouvait plus sa fixture avant le `clean`) ; essai à blanc de `release.yml` à faire AVANT fusion (L-114) |

### [2026-10-21] La fenêtre reprend sa taille fixe (DEC-54, remplace DEC-51)

| | |
| --- | --- |
| **Constat** | essai de l'application par l'utilisateur : la fenêtre redimensionnable de DEC-51 « bouge », il préfère la taille fixe |
| **Cause** | choix de la 14ᵉ passe (F-27) pour les petits écrans, désormais écarté |
| **Fichiers** | `superview-app/ui/main.slint` (`min-` = `max-` à 980×470), `src/repo_guards.rs` (garde `the_window_has_one_size_so_it_cannot_be_resized`), `src/window_tests.rs` (`the_window_fits_its_smallest_size` retiré), `decisions.md` (DEC-54, DEC-51 *Remplacée*, DEC-32), `architecture.md` |
| **PR** | Return the window to its fixed size |
| **Vérification** | contre-preuve : le garde est rouge sur le `main.slint` de `master` (« sets no window max-width »), vert après. Un premier essai par `set_size` dans `window_tests.rs` ne prouvait rien : le backend de test ne clampe pas, le test restait rouge même avec le correctif ; abandonné. **Test retiré par décision** : `the_window_fits_its_smallest_size`, sans objet sans minimum. À la main : fenêtre non redimensionnable à vérifier sous KDE/Wayland (winit applique min = max). **Limite** : écran de 910×512 logiques ou moins, fenêtre coupée (DEC-51 le corrigeait) |

### [2026-10-21] Documentation remise d'aplomb avec le code après les sessions 1 à 9 de la 14ᵉ passe

| | |
| --- | --- |
| **Constat** | audit de tous les `.md` vivants confronté au code, aux workflows et à `git log` : `cargo deny` absent de CONTRATS, ARCHITECTURE et du `Makefile` ; binaire « non strippé » de 24,8 Mo (DEC-50 : 18,4 Mo) ; recherche d'ffmpeg sans `SUPERVIEW_FFMPEG_DIR` ; `XDG_CONFIG_HOME` absent des README ; `0.43 GB` pour 0.42 ; `✅` pour `[OK]` ; « 473 crates » pour 463 ; skill `/publier` qui cherchait des runs `Test` et `Lint` inexistants (`Rust` et `Lint & Code Quality`) ; `SUITE.md` contradictoire (sessions en futur et au passé, ordre 9-8-7-6-1…5, phase 8 « à porter » alors que Go est retiré, « pas de champ texte de secours » alors que `dialogs.rs` en a un) ; DEC-50 absente de l'index, DEC-04 non amendée par DEC-41, DEC-35 citant `test.yml` ; L-115 et la fiche `pieges/` renvoyant à un test Go supprimé ; `AGENTS.md` citant L-114 pour l'environnement injecté ; dependabot « quotidien » et `gomod` dans RELEASING et `.github/release.yml` |
| **Cause** | chaque PR de la 14ᵉ passe mettait à jour le code et son entrée de journal, pas les documents de synthèse qui les citent ; la prose Go du retrait (DEC-49) n'avait pas été balayée dans les pointeurs vers des tests |
| **Fichiers** | `AGENTS.md`, `README.md`/`README_FR.md` (dont la taille de l'installateur), `RELEASING.md`, `THIRD_PARTY_NOTICES.md`, `docs/{ARCHITECTURE,CONTRATS,DECISIONS,ENVIRONNEMENT,LECONS,PIEGES,SUITE,TESTS-MANUELS}.md`, `docs/pieges/2026-10-14-tube-coupe-sortie-outil.md`, `.claude/skills/publier/SKILL.md`, `Makefile`, `scripts/checks/rust.sh`, `.github/release.yml` et un commentaire de `.github/workflows/release.yml` |
| **PR** | Bring the documentation back in line with the code after the fourteenth pass |
| **Vérification** | chaque écart a été constaté dans le code avant d'être corrigé (preuve citée par l'audit) ; 463 recompté par `cargo tree -p superview-app -e normal --target all` ; `scripts/check.sh` vert ; aucun code Rust touché. **Leçon L-117** écrite (environnement injecté), que `AGENTS.md` citait sous un mauvais numéro. **Volontairement laissés** : les liens vers `cmd/` et `internal/` des journaux historiques (`analyse.md`, `archives/`), qui décrivent l'état d'avant DEC-49. **Essai à blanc (L-114)** : `release.yml` lancé sur la branche sans version (run 39573847465, commit `d9790e9`), vert : tests, builds Windows et Linux, `Create GitHub Release` sautée. Le même run a mesuré l'installateur Windows (artefact de 57 Mio) : « environ 95 Mo » devient « environ 60 Mo » dans les deux README |

### [2026-10-20] Entrée lue comme du MP4 et durée non finie refusée (Q-04 et Q-05, session 9)

| | |
| --- | --- |
| **Constat** | ffprobe et ffmpeg devinaient le format de l'entrée d'après son contenu : un « .mp4 » contenant un script `ffconcat` était lu et menait à un autre fichier local. Une durée `inf` ou `nan` passait `validate` (le `<= 0` de Go ne les attrape pas) : `inf` demandait 8 TB d'espace libre, `NaN` annulait le contrôle d'espace |
| **Cause** | pas de `-f` devant `-i` ; `duration_float <= 0.0` seul |
| **Fichiers** | `superview-core/src/video.rs` (`-f mov` dans `check_video_command`, `is_finite` dans `validate`), `encode/args.rs` (`-f mov` avant l'entrée source seule), `tests/parity_encode_args.rs` (`with_forced_demuxer`), `probe/tests.rs` (`-f` propre à la conversion), `video/tests.rs` ; DEC-52, DEC-53, `contrats.md`, `AGENTS.md` |
| **PR** | Read the input as MP4 only and refuse a duration that is not a finite number |
| **Vérification** | contre-preuve rouge, cinq tests avant le correctif : l'argv d'ffprobe, `check_video_refuses_a_concat_script_named_mp4` (le script était accepté), la parité des 237 cas (`-f mov` absent), `validate_duration_limits` et `a_duration_of_inf_or_nan_in_ffprobes_json_is_refused` ; verts après. À la main avec `superview-harness convert` : un vrai MP4 se convertit, le script concat est refusé sans fichier de sortie. **Tests modifiés par décision** : `validate_duration_limits` (« NaN passe » devient « NaN, inf, -inf refusés »), l'argv attendu d'ffprobe, la comparaison sonde/conversion (`-f` propre à la conversion). **Fixture gelée non touchée** : l'écart est dans `with_forced_demuxer`. **Limite** : un MKV renommé en .mp4, converti avant, est maintenant refusé |

### [2026-10-20] Dépôt et CI : délais des jobs, `cargo-deny`, couverture publiée (F-28 à F-30, session 8)

| | |
| --- | --- |
| **Constat** | aucun `timeout-minutes` (défaut GitHub : 360 min) ; les cinq crates non maintenus n'étaient acceptés nulle part ; les licences n'étaient pas vérifiées contre GPL-3.0-or-later ; `THIRD_PARTY_NOTICES.md` annonçait 471 crates ; le seuil de couverture ne laissait aucune trace |
| **Cause** | jamais ajoutés ; `cargo audit` ne fait que des avertissements sur « non maintenu » et le commentaire de `rust.yml` renvoyait à un `audit.toml` absent |
| **Fichiers** | `.github/workflows/rust.yml` (60 min par job, étape `cargo deny`, artefact `lcov` de 30 jours), `lint.yml` (15 min), `rust/deny.toml` (nouveau), `Makefile` (`coverage-audit`), `docs/environnement.md`, `AGENTS.md`, `THIRD_PARTY_NOTICES.md` (473 crates). `release.yml` n'est pas touché (essai à blanc obligatoire, L-114) |
| **PR** | Bound the CI jobs in time, check advisories and licences with cargo-deny and keep the coverage report |
| **Vérification** | contre-preuve rouge : sans l'`ignore` de `ttf-parser`, `advisories FAILED` (« `ttf-parser` is unmaintained ») ; sans `Zlib` dans `allow`, `licenses FAILED` ; verts après. **Quatre exceptions seulement** (`ttf-parser`, `zvariant`, `zbus_names`, `zvariant_derive`) : `bincode` n'est dans `Cargo.lock` que par une dépendance optionnelle inactive, `cargo-deny` ne la voit pas. Toutes viennent du backend `winit` de Slint (1.18.1, la dernière) ; à rouvrir à chaque mise à jour de Slint (zbus 6 absorbe zvariant, `skrifa` remplace `ttf-parser`). **Piège** : `cargo-deny` 0.18.4 ne lit pas les scores CVSS 4.0 de la base d'avis (« unsupported CVSS version: 4.0 »), d'où 0.20.2. **Limite** : l'étape `cargo llvm-cov report --lcov` et l'artefact ne tournent qu'en CI ; leur première exécution est celle de cette PR |

### [2026-10-20] Interface de confort : « Cancelling... » stable, question Quit périmée, menu de qualité, Échap et Entrée, fenêtre redimensionnable (F-23 à F-27, session 7)

| | |
| --- | --- |
| **Constat** | une progression déjà en file remettait « Transforming... » sur « Cancelling... » ; la question « Cancel and quit » restait à l'écran quand la conversion finissait et le Done passait derrière ; la liste des profils de qualité existait en double (Slint et `prefs::QUALITY_PROFILES`) ; les dialogues ne répondaient pas au clavier ; la fenêtre était fixe à 980×470 px logiques, plus large qu'un 1366×768 à 150 % (910×512) |
| **Cause** | `WindowSink` ne regardait que `is_encoding()` ; `Popups::close` ne purgeait le `Quit` que derrière un autre popup ; modèle codé en dur dans `main.slint` ; le `FocusScope` de `Modal` n'avait pas de `key-pressed` ; `min-width == max-width` |
| **Fichiers** | `superview-app/src/state.rs` (`cancelling`, `shows_progress`), `app.rs` (`Popups::drop_quit`, appelé par `complete`, `set_quality_profiles`), `ui/main.slint` (propriété `quality-profiles`, callbacks `confirmed`/`dismissed` de `Modal`, `preferred-*` 980×470 et minimum 760×440, plus de maximum ; DEC-51 remplace la taille fixe de DEC-32), le `FocusScope` de `Modal` est le parent de la carte (une touche refusée par un bouton ou un champ remonte), `path-entry` répond à Échap |
| **PR** | Make the window resizable, answer dialogs to Escape and Enter and keep Cancelling and the quit question honest |
| **Vérification** | contre-preuve rouge pour chacun : `a_late_progress_does_not_overwrite_cancelling` (« Transforming... 60% » à la place de « Cancelling... »), `the_quit_question_goes_when_the_conversion_ends` (le Done n'arrive jamais), `the_quality_menu_is_the_rust_list` (propriété vide, et la fenêtre nue perdait « Balanced » : un nouveau modèle sélectionne sa première entrée, d'où l'ordre profils puis choix dans `wire` et `shown()`), `modals_answer_to_escape_and_enter` (handler neutralisé : « Enter did not close the dialog ») ; verts après. **Test modifié, par décision de F-24** : `popups_wait_their_turn` épinglait « le Done attend derrière la question » ; il attend maintenant que le Done prenne sa place. Entrée ne répond jamais à Overwrite ni à Quit (questions destructives : seul Échap, qui vaut « No »). **Limite** : `the_window_fits_its_smallest_size` tourne sur le backend de test, sans police, donc sans vraie mesure des textes renvoyés à la ligne ; la fenêtre à 910×512 n'a pas été vue sous xvfb |

### [2026-10-20] Petites corrections du cœur : limite cgroup, bitrates négatifs, recherche d'outils, permissions du journal (F-19 à F-22, session 6, PR B)

| | |
| --- | --- |
| **Constat** | la limite mémoire d'un cgroup n'était lue qu'à la racine (un `MemoryMax` d'unité ou de slice systemd était ignoré) ; `min_bitrate`/`max_bitrate` négatifs étaient acceptés sans avertissement ; l'override, la copie embarquée et les chemins Windows acceptaient un fichier sans bit exécutable et un `SUPERVIEW_FFMPEG_DIR` relatif ; un journal ou son dossier déjà existants gardaient leur mode large ; un échec de création du fichier de travail était étiqueté `encoding` |
| **Cause** | `available_memory_bytes` ne lisait que `/sys/fs/cgroup/memory.max` ; pas de normalisation des bitrates ; `usable_tool_file` n'exigeait que « pas un dossier » ; `mode()` ne s'applique qu'à la création |
| **Fichiers** | `superview-core/src/memory.rs` (`cgroup_limit_files` lit `/proc/self/cgroup`, `available_memory_bytes_under` prend le minimum de la racine à l'unité), `config.rs` (`normalize_bitrate`), `tools.rs` (`usable_tool_file` = `is_executable_file`, override relatif ignoré avec avertissement), `logfile.rs` (`tighten_permissions`), `pipeline.rs` (étiquette `partial_output`) |
| **PR** | Small core fixes: cgroup limits of parent units, negative bitrates, tool lookup and log permissions |
| **Vérification** | contre-preuve rouge pour chacun : `a_limit_on_a_parent_cgroup_caps_the_available_memory`, `negative_bitrates_are_treated_as_unset`, `a_tool_file_without_the_execute_bit_is_not_used`, `a_relative_override_directory_is_ignored`, `an_existing_loose_log_is_made_private` ; verts après. Les stand-ins Windows de `write_tool` (tests de la recherche winget/scoop, exécutés aussi sous Unix) reçoivent le bit exécutable : l'objet des tests (le raccourci `Links` l'emporte, etc.) est inchangé. **Non fait, par décision** : retirer `#[source]` de `SessionError` et `FailedAfterOutput` — `creation_failure_is_a_session_error_with_its_cause` et `the_stop_messages_match_the_go_text` épinglent `source().is_some()` (contrat `Unwrap` de Go), et le seul parcours de la chaîne du produit (`is_missing_ffmpeg_error`) cherche, il n'affiche pas ; aucun double affichage réel. **Sans test** : l'étiquette `partial_output` (l'échec de `new_partial_output_path` après une validation réussie ne se provoque pas sans root ni injection) |

### [2026-10-20] Sécurité et robustesse : chemin résolu transmis, `/dev` protégé, délai sur ffprobe et `ffmpeg -version`, attente bornée après la fin d'un processus (F-15 à F-18, session 6, PR A)

| | |
| --- | --- |
| **Constat** | ffprobe et ffmpeg recevaient le lien symbolique et non la cible validée ; une sortie `/dev/sda` passait en root ; ffprobe, `ffmpeg -version`, `-encoders` et `-hwaccels` n'avaient aucun délai (un partage réseau figé bloquait le fil) ; `run_with_deadline` attendait sans borne un processus terminé seul dont un petit-fils tenait le tube |
| **Cause** | `is_valid_input_path` ne rendait rien ; `/dev` absent de la liste ; `combined_output` et `split_output` sans délai ; `done_rx.recv()` dans la branche « terminé seul » |
| **Fichiers** | `superview-core/src/security.rs` (rend le `PathBuf` résolu, `/dev`), `pipeline.rs` (le chemin résolu va à `check_video` donc à l'argv), `process.rs` (`combined_output_within`, `split_output_within`, `READER_GRACE` dans les deux branches), `tools.rs` (`TOOL_QUERY_TIMEOUT` 30 s, `ToolResolver::query_timeout`), `video.rs`, `health.rs` (+ `trim_end` : le `\r` de `ffprobe -version`, part de F-22) |
| **PR** | Pass the resolved input path to ffmpeg, protect /dev and time-box ffprobe and ffmpeg queries |
| **Vérification** | contre-preuve rouge pour chacun : `the_tools_get_the_resolved_input_not_the_symlink` (pipeline remis sur `c.input`), `run_with_deadline_does_not_wait_for_a_child_that_keeps_the_pipe` (6 s au lieu de < 4 s), `check_video_gives_up_on_an_ffprobe_that_never_answers`, `a_hung_ffprobe_makes_its_check_fail`, `an_ffmpeg_query_that_never_answers_is_an_error` (30 s au lieu de ~1 s quand le délai est retiré), `dev_is_protected_and_run_media_is_not`, `the_ffprobe_version_line_has_no_carriage_return` ; verts après. Le délai est injecté (`with_query_timeout`, 1 s en test), aucun `sleep` long. **Écart au plan** : `/run` n'est pas protégé, il contient `/run/media/<user>/` (disques amovibles) ; `/proc` et `/sys` l'étaient déjà |

### [2026-10-20] Interface : sonde, Diagnostic et conversion sérialisés ; question Overwrite figée ; hook de panic (F-11 à F-14, session 5)

| | |
| --- | --- |
| **Constat** | la sonde de démarrage pouvait finir pendant un encodage et lancer une vérification GPU à côté (E-14) ; le Diagnostic ne grisait ni Start ni lui-même (deux rapports au double clic, une conversion lancée pendant le rapport) ; un sélecteur de sortie encore ouvert pendant la question « Overwrite » changeait la cible, et « Yes » écrasait un fichier dont on n'avait pas parlé ; un panic non rattrapé disparaissait sans trace dans le journal |
| **Cause** | `set_encoder_probe` et `verify_hardware_in_background` ne regardaient pas `encoding` ; `can_start` ignorait le Diagnostic ; `PopupKind::Overwrite` ne portait pas les fichiers de la question ; aucun `set_hook` |
| **Fichiers** | `superview-app/src/state.rs` (`pending_probe` appliqué par `finish_encoding`, qui garde le résumé du run ; `diagnosing`, `begin_diagnostic`, `finish_diagnostic`), `app.rs` (`Overwrite { input, output }`, `overwrite_yes`), `journal.rs` + `main.rs` (`panic_line`, `install_panic_hook`) |
| **PR** | Keep the start-up probe and the Diagnostic from running beside a conversion, freeze the Overwrite question on its files and log panics |
| **Vérification** | contre-preuve rouge avant chaque correctif : `a_startup_probe_that_lands_during_a_conversion_waits_for_its_end` (2 vérifications pendant l'encodage), `the_diagnostic_and_a_conversion_do_not_overlap` (« Start stayed available » ; « two reports were run » quand on retire la garde `diagnosing` de `begin_diagnostic`), `the_overwrite_question_is_about_the_files_it_was_asked_on` (conversion lancée sur b.mp4), `a_panic_line_names_the_thread_the_place_and_the_message` (rouge par mutation du format) ; verts après. Deux scénarios existants (`a_quit_question_that_waited…`, `a_dialog_queued_behind_the_report…`) lançaient Diagnostic et Start ensemble : ils attendent maintenant le rapport avant Start, leur objet (la file de popups) est inchangé. L'installation du hook, globale au processus, n'est pas testée |

### [2026-10-20] Sonde et cascade : preset de l'aperçu, annulation, cause du repli, échec de lancement (F-07 à F-10, session 4)

| | |
| --- | --- |
| **Constat** | l'aperçu matériel sondait avec un preset vide quand la conversion sonde avec celui du profil : deux lancements d'ffmpeg là où un seul répond ; Annuler n'atteignait pas la vérification à la taille de sortie (jusqu'à deux délais de sonde) ; « falling back to CPU decode » et « retrying with CPU encoder » ne disaient pas pourquoi ; un ffmpeg impossible à lancer était mis en cache comme un refus définitif du pilote |
| **Cause** | `describe_verified_hardware_plan` codait `""` ; `pipeline.rs` passait `None` comme annulation ; les `Err(_)` de la cascade jetaient l'erreur ; `probe_encoder_for_size_cached` ne distinguait pas « refusé » de « jamais lancé » |
| **Fichiers** | `superview-core/src/probe.rs` (paramètre `preset`, `probe_asked` renvoie si ffmpeg a été lancé), `pipeline.rs`, `encode/cascade.rs`, `superview-app/src/state.rs` (`VerificationRequest.quality`, un changement de profil relance la vérification), `engine.rs` (preset via `resolve_start_settings`) |
| **PR** | Verify the hardware preview with the conversion's preset, let Cancel reach the probe and log why a fallback happened |
| **Vérification** | contre-preuve rouge avant le correctif : `the_preview_and_the_conversion_share_one_question_to_the_driver` (2 lancements au lieu de 1), `cancel_reaches_the_verification_of_the_hardware_encoder` (15 s au lieu de < 5 s), `an_ffmpeg_that_cannot_be_started_is_not_cached` (cache non vide), `cascade_logs` (« no cause on … ») ; verts après. Le test d'état `the_verification_is_requested_only_when_it_can_be_answered` couvre le profil. Signature de `describe_verified_hardware_plan` changée : aucune mention en Markdown à mettre à jour |

### [2026-10-20] I/O capturée bornée : stderr de ffmpeg, stdout d'ffprobe à part, lignes de journal entières (F-04, F-05, F-06, session 3)

| | |
| --- | --- |
| **Constat** | le stderr de ffmpeg s'accumulait sans plafond puis partait en entier dans l'erreur, le journal et la popup ; `check_video` analysait stdout et stderr mélangés comme du JSON (un avertissement d'ffprobe cassait l'analyse) ; `writeln!` faisait deux `write`, et deux fils pouvaient coller leurs lignes |
| **Cause** | deux fils lecteurs dupliqués (`run.rs`, `process.rs`) qui poussaient dans un `Vec` ; `combined_output` hérité de `CombinedOutput` en Go ; verrou pris à chaque `write` du `writeln!` |
| **Fichiers** | `superview-core/src/process.rs` (`CappedBuffer`, `spawn_collector`, `split_output`, `CAPTURE_CAP` = 64 Kio à chaque bout, marqueur `[... n bytes dropped ...]`), `encode/run.rs`, `video.rs`, `logfile.rs` (`write_line`), `superview-app/src/journal.rs` |
| **PR** | Bound ffmpeg's captured stderr, parse ffprobe's stdout alone and keep log lines whole |
| **Vérification** | contre-preuve rouge avant le correctif : `cargo test -p superview-core --lib -- a_large_stderr check_video_parses` (2 rouges), `cargo test -p superview-app lines_logged` (« torn line: "" », 3 fois sur 3) ; verts après. **Deux tests existants changent de contrat, volontairement** : `run_with_deadline_reads_more_output_than_a_pipe_holds` exigeait 4 000 000 octets, il exige maintenant les deux bouts et le décompte exact des octets perdus ; `a_large_stderr_does_not_block_ffmpeg` (≥ 4 Mo) devient `…_and_is_bounded` (10 Mo en entrée, < 200 Kio en sortie, début et fin présents). Les deux gardent « ne bloque pas le processus ». `check_video_reports_a_failing_ffprobe_with_its_output` inchangé et vert |

### [2026-10-20] Profil release et cartes PGM non forcées sur le disque (F-02, F-03, session 2)

| | |
| --- | --- |
| **Constat** | pas de `[profile.release]` (binaire de 28,9 Mo) ; `generate_pgm` appelait `sync_all` sur 66 à 113 Mo de fichiers que seul le ffmpeg suivant lit |
| **Cause** | réglages par défaut de cargo jamais revus ; `sync_all` posé pour « voir » l'erreur de fermeture, que `BufWriter::into_inner` (qui vide le tampon) rapporte déjà |
| **Fichiers** | `rust/Cargo.toml`, `superview-core/src/pgm.rs`, `RELEASING.md`, DEC-50 |
| **PR** | Shrink the release binary with LTO and symbol stripping |
| **Vérification** | `cargo build --release` : 18 391 752 octets (28,9 Mo avant), marqueur `SUPERVIEW-BUILD` lisible ; `tests/pgm_golden.rs` inchangé et vert. Pas de test de contre-preuve : l'effet est une taille et une latence, pas un comportement |

### [2026-10-20] Les tests inline des gros modules vivent dans `tests.rs` (F-01, session 1)

| | |
| --- | --- |
| **Constat** | `state.rs` (2 387 lignes), `probe.rs`, `pipeline.rs`, `cascade.rs`… : les blocs `mod tests` faisaient de 60 à 97 % du fichier, lire le code coûtait la lecture des tests |
| **Cause** | tout était né en ligne, sans seuil de taille |
| **Fichiers** | 24 modules de `superview-core/src` et `superview-app/src` : le corps de `mod tests { … }` est devenu `<module>/tests.rs`, le fichier garde `#[cfg(test)] mod tests;` ; aucun code hors tests touché |
| **PR** | Move the inline tests of the large modules into tests.rs files |
| **Vérification** | `cargo test --workspace` : 443 (core) + 137 (app) avant et après, mêmes binaires d'intégration, zéro `ignored` de plus ; texte déplacé identique au blanc et à la virgule finale près (comparaison par empreinte) ; `scripts/check.sh` vert. Pas de contre-preuve rouge : refactor mécanique, le critère est l'égalité du compte |

### [2026-10-20] Retrait de Go (phase 8, DEC-49)

| | |
| --- | --- |
| **Constat** | depuis RC-0.3.0 le produit est le binaire Rust + Slint ; le code Go, ses CI et sa prose ne servaient plus qu'à tromper un lecteur (`go build`, `internal/common/`, Fyne) |
| **Cause** | le portage (DEC-43) devait finir par le retrait de Go, après un dernier GO |
| **Fichiers** | #136 (gardes Go portés en Rust, job *Rust coverage and audit*), #137 (code Go et jobs CI Go supprimés, icône sous `rust/crates/superview-app/ui/`), 8.3 : `AGENTS.md`, `docs/{ARCHITECTURE,CONTRATS,ENVIRONNEMENT,SUITE,PIEGES,DECISIONS}.md`, README, RELEASING, THIRD_PARTY_NOTICES |
| **PR** | #136, #137, docs/phase8-prose |
| **Vérification** | `scripts/check.sh` vert ; balayage `grep -rnE "go (build|test|vet)|gofmt|golangci|[Ff]yne|internal/common|cmd/superview"` : seules des mentions historiques explicites restent ; les journaux (`corrections.md`, `lecons.md`, `analyse.md`, `archives/`) sont inchangés. Dernière version Go : v0.2.9 |

### [2026-10-20] Le Diagnostic ne montre plus les lignes `libva info:` à la place de l'erreur (Rust)

**Constaté** — Essai de `RC-0.3.0` sur un portable Tiger Lake : le refus de `h264_qsv` s'affichait « libva info: VA-API version 1.23.0; libva info: Trying to open …; libva info: Found init function … », la vraie erreur coupée par la limite de trois lignes de `summarize_probe_failure`.
**Correction** — Les lignes qui commencent par `libva info:` sont ignorées avant de garder les trois premières ; `libva error:` reste. Écart voulu avec Go (DEC-48, amendement). Test `libva_information_lines_do_not_crowd_out_the_error` (le refus QSV réel, le marqueur CQP derrière trois lignes de bruit, une ligne `libva error:` conservée, une sortie entièrement faite de bruit) ; contre-preuves : sans le filtre le test est rouge sur le message ci-dessus, un filtre trop large (`libva `) l'est sur la ligne d'erreur conservée.

### [2026-10-19] DEC-48 : un pilote VAAPI qui n'accepte que CQP est utilisé en qualité constante (Rust)

| | |
| --- | --- |
| **Constat** | E-01, option (b) : un Intel VAAPI sans firmware HuC (`supported modes: CQP`) était refusé par la sonde et la conversion retombait sur le processeur, alors que `-rc_mode CQP -qp N` produit un MP4 valide (mesuré le 2026-10-19) |
| **Cause** | la sonde et la conversion ne savaient demander qu'un débit |
| **Fichiers** | `rust/crates/superview-core/src/{encode/args.rs,encode/cascade.rs,probe.rs,pipeline.rs}`, `rust/crates/superview-core/tests/{parity_encode_args.rs,parity_probe_args.rs,cascade_logs.rs,pipeline_constant_quality.rs (neuf)}`, `rust/crates/superview-app/src/report.rs`, DEC-48, `docs/{CONTRATS,hardware-support,ANALYSE,TESTS-MANUELS}.md` |
| **PR** | feat/rust-vaapi-constant-quality |
| **Vérification** | oracles Go `encode_args.json` (237 cas) et `probe_args.json` verts sans régénération ; tests d'argv, de question identique (rejoué en CQP), de détection (VAAPI seulement, raison exacte), de pipeline (CQP puis repli CPU en débit), du Diagnostic ; contre-épreuve de 13 défauts réintroduits |

### [2026-10-18] Phase 6, PR 6.4 : de vrais sélecteurs de fichiers, l'icône de la fenêtre et la checklist manuelle

| | |
| --- | --- |
| **Constat** | les sélecteurs de la fenêtre Rust étaient ceux d'essai (rfd seul) : sans portail ni zenity, sous KDE avec kdialog seulement, le bouton ne faisait rien ; la fenêtre n'avait pas d'icône |
| **Cause** | rfd renvoie `None` pour une annulation comme pour l'absence de tout sélecteur, et ne connaît pas kdialog |
| **Fichiers** | `rust/crates/superview-app/{src/dialogs.rs (neuf),src/app.rs,src/host.rs,src/app_tests.rs,src/window_tests.rs,ui/main.slint,build.rs}`, `docs/tests-manuels.md` (neuf), DEC-43 |
| **PR** | feat/rust-pickers |
| **Vérification** | tests unitaires de `dialogs.rs` (seuil 299/300 ms, ordre, arguments, code 1 = annulé, recherche dans `PATH`) et 4 scénarios de fenêtre (champ texte entrée, sortie, annulation, file de popups) ; contre-épreuve de 27 défauts réintroduits, tous rougis. Icône vérifiée sous Xvfb (`_NET_WM_ICON` 1024x1024), sans test automatique. Non vérifié : portail réel, kdialog réel, Windows réel (voir la checklist) |

### [2026-10-17] Phase 6, PR 6.2 : la vraie fenêtre Slint, sans câblage

| | |
| --- | --- |
| **Constat** | le port Rust n'avait que la fenêtre d'essai (un bouton, un champ) |
| **Cause** | la fenêtre complète (libellés Go verbatim, barre de 6 boutons centrée, popups) restait à écrire |
| **Fichiers** | `rust/crates/superview-app/{ui/main.slint,src/window_tests.rs,build.rs}`, `main.rs` (test renommé `window_scenarios`) |
| **PR** | feat/rust-ui-window |
| **Vérification** | contre-épreuve de chaque test ; relecture : liaisons `in-out` (case et listes), modale qui verrouille aussi le clavier, une seule popup à la fois (enum `Popup`). Non prouvé : le `TouchArea` de la modale seul, `char-wrap`, le rendu réel (pas de Xvfb) |

### [2026-10-17] Phase 6, PR 6.1 : la logique de la fenêtre portée en Rust, sans fenêtre

| | |
| --- | --- |
| **Constat** | `appState` et les fonctions de `gui_main.go` n'existaient que sous Fyne ; le port Rust n'avait que la fenêtre d'essai |
| **Cause** | la logique (états, textes, préférences) était liée aux widgets, donc intestable sans eux |
| **Fichiers** | `rust/crates/superview-app/src/{state,format,prefs}.rs` (neufs), `main.rs`, `selection.rs` supprimé |
| **PR** | feat/rust-gui-state |
| **Vérification** | 92 tests ; contre-épreuve faite pour chaque groupe (génération non avancée, préférence écrasée par un repli, Diagnostic hors de la liste verrouillée, `done` non libéré sur panique, etc.) · écarts voulus avec Go dans DEC-43 et DEC-46 |

### [2026-10-14 et avant] Corrections de l'ère Go — archivées
Les entrées du 2026-09-04 au 2026-10-14 (U-01 à U-14, M-01 à M-06, E-01 à E-27, P-, N-, B-, R-05, passes 2, 3 et 13, DEC-36, DEC-41…) sont dans [archives/corrections-ere-go.md](archives/corrections-ere-go.md), texte inchangé (DEC-55).
