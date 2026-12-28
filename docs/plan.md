# Plan de travail

**Le seul plan du projet** : on n'en ouvre jamais un second. Où on en est, puis ce qui reste à faire, ce
qui est écarté, et en bas l'historique, une ligne par lot fait. Le hook de début de session affiche les
15 premières lignes de ce fichier.

**État au 2026-12-14** : **v0.6.1 publiée le 2026-12-14** (installateur Windows, AppImage, archives du plugin
Resolve pour Windows et Linux, `checksums.txt`), après un essai à blanc vert sur `master` (run 49289115075) ; run de
publication 49292435554, sommes et attestation vérifiées. Elle ne porte que de l'entretien : `chrono`, non maintenu et
tiré par Slint, remplacé par un substitut sur `jiff` (#207, DEC-74), les correctifs de sécurité des dépendances (#210,
#213), le refus d'un nombre entre guillemets dans une clé numérique de configuration (#219) et les montées de
Dependabot. La v0.6.0 (2026-11-16), première version passée par la page Releases en brouillon (DEC-73), avait apporté
le plugin sous Linux (#201, DEC-69 amendée), les DLL GPU depuis System32 et les fichiers attestés (#192, DEC-70),
`unsafe` interdit hors du plugin (#197). **Alignement sur OpenTuneBox terminé** le 2026-11-13
([archives/plan-alignement-otb.md](archives/plan-alignement-otb.md)). Reste à installer à la main l'archive Linux
publiée. Le plugin attend du matériel pour Studio sous Windows et AMD. Une version suivante seulement sur demande,
par `/publier` (DEC-42). **En cours (2026-12-14)** : le repli NVENC faute de mémoire vidéo, pistes (1) et (3) faites
(DEC-76, L-125) et **vérifiées à la main** sur la RTX 4070 ; la piste (2), resonder sans `-hwaccel cuda` avant de
lâcher l'encodeur matériel, reste à faire.

## Comment s'en servir

- **Une session = un lot = une branche = une PR** avec l'étiquette `merge`. Faire `/clear`, puis demander
  « Lot N de `docs/plan.md` ».
- Chaque lot suit **explorer → planifier → implémenter → vérifier → livrer → consigner**. Planifier =
  présenter le découpage et attendre l'accord de l'utilisateur. Consigner = cocher ici, puis
  [corrections.md](corrections.md), [decisions.md](decisions.md), [lecons.md](lecons.md) et
  [pieges-par-domaine.md](pieges-par-domaine.md) selon le cas.
- **Lots manuels (M)** : l'utilisateur agit (Resolve, un vrai Windows) ; Claude prépare les fichiers de test,
  compare les exports par ffmpeg et consigne dans [tests-manuels.md](tests-manuels.md).
- **Vérifier** : `scripts/check.sh` complet (`/verify`), et la contre-preuve de chaque nouveau test.
  Toute modification de `release.yml` : essai à blanc **avant** fusion (L-114, `gh workflow run release.yml
  --ref <branche>`, sans version).
- **Critère d'arrêt** : si l'hypothèse d'un lot tombe, s'arrêter, consigner ce qui a été vu, revoir le plan.
- **Modèle** : Sonnet pour le mécanique et la documentation, Opus pour la conception et le débogage GPU.
- Avant de commencer sur un poste neuf : `git config core.hooksPath .githooks`, Rust par rustup
  ([environnement.md](environnement.md)), puis `scripts/check.sh`. Couverture (50 %), `cargo audit` et
  `cargo deny` : `make coverage-audit`, ou le job de la CI.

## À faire

### Plugin OpenFX — configurations non essayées (M) · en attente de matériel

Elles ne bloquent pas la livraison (DEC-69) ; le README les dit non essayées.

- [ ] **Resolve Studio** (Windows) : chargement, CUDA, vitesse. Demande une licence ou un poste qui l'a.
- [ ] **Archive Linux de la v0.6.0** : `superview-ofx-v0.6.0-linux-x86_64.zip`, téléchargée depuis la page publiée,
      décompressée dans `/usr/OFX/Plugins` à la place du bundle de développement, effet appliqué.
- [ ] **Resolve gratuit sous Linux** : non essayé ; il ne décode ni le H.264 ni le H.265 (limite de Resolve,
      écrite dans les README). L'AAC n'a pas été vérifié.
- [ ] **AMD** : pas de matériel ; reste « non vérifié », comme AMF pour l'application.
- [ ] À surveiller : deux plantages de Resolve en OpenCL au passage à Deliver, dans le pilote OpenGL de
      NVIDIA, non reproduits ni avec ni sans le plugin, non imputés au plugin.

### Repli NVENC faute de mémoire vidéo — piste (2)

Mesuré le 2026-12-14 (RTX 4070, sortie 5120x2880 10 bits) : décodage CUDA + `hevc_nvenc` 35 i/s pour 2 239 Mio de
VRAM, décodage CPU + `hevc_nvenc` 28 i/s pour 1 347 Mio. Quand l'encodeur matériel refuse la trame faute de mémoire,
la sonde se replie directement sur le processeur (facteur 10) alors que `encode::cascade` possède déjà le palier
intermédiaire. **À faire** : resonder sans `-hwaccel cuda` avant de lâcher l'encodeur matériel. Vaut les 25 %
d'écart entre les deux chemins matériels, pas le facteur 10 — d'où son rang après (1) et (3), faites (DEC-76).
Le repli et la reprise sans redémarrage ont été vérifiés à la main le 2026-12-14
([tests-manuels.md](tests-manuels.md)) ; seule la variante Diagnostic du même test reste à confirmer.

### Application — tests manuels en suspens

Détail dans [tests-manuels.md](tests-manuels.md) : encodeurs AMD (AMF) et Intel QSV (matériel), portail xdg
lent, Linux sans portail ni zenity (champ texte de repli), lien d'installation.

## Écarté

Les arbitrages à ne pas rouvrir sans leur condition sont dans [decisions.md](decisions.md) (table courte dans
AGENTS.md). Écartés en cours de plan :

- **Le plugin dans l'installateur Windows** : téléchargement séparé à la place (DEC-69, 2026-10-28).
- **Un plugin Linux pour Rocky 8** (glibc 2.28) : le plancher reste 2.34, choisi le 2026-11-15 (DEC-69 amendée).
- **Une version du plugin tirée de `SUPERVIEW_VERSION`** : `PluginVersion(1, 0)` reste fixe (DEC-69).

## À savoir

- Un chemin d'entrée non UTF-8 est refusé (`check_video` prend un `&str`, DEC-43).
- L'interface vide l'étiquette « Hardware: … » sur erreur ; un `Prober` doit être durable ; le `temp_dir`
  passé à `check_health` doit être nettoyé.
- winit charge `libxkbcommon-x11` à l'exécution sous X11 (embarquée dans l'AppImage, DEC-47) ; `rfd` a
  besoin de libdbus (portail) ou de zenity.
- Publier une version : demander « publie la version x.y.z » ; l'agent passe par `/publier` (DEC-42).

## Historique

Une ligne par lot ou par chantier fait. Le détail est dans les PR, [corrections.md](corrections.md) et les
plans archivés ; ce tableau dit quand et par quoi chaque chantier est prouvé.

| Chantier | Fait le | Sujet et preuve | Détail |
| --- | --- | --- | --- |
| Portage Go → Rust | 2026-10-20 | Rust + Slint, phases 1 à 8 (#99 à #137) ; Go retiré (DEC-43, DEC-49). Dernière version Go : v0.2.9 | DEC-43 ; `git show b6cd5f8:docs/SUITE.md` |
| 14ᵉ passe d'analyse | 2026-10-20 | F-01 à F-30, Q-04 (`-f mov`, DEC-52), Q-05 (durée non finie, DEC-53) ; #141 à #160, v0.3.1 | [analyse.md](analyse.md) § 3terdecies |
| Refonte de l'interface | 2026-10-22 | Maquette cyan, DEC-56 à DEC-64 (#162 à #171), validée à la main sous Windows et Linux ; v0.4.0 | `~/.claude/plans/encapsulated-cooking-badger.md` |
| Défauts du poste Windows | 2026-10-26 | `h264_d3d12va` sans images B (DEC-67, #175), hooks sans `python3` (L-119, #176), ffmpeg cherché comme le code (L-121) | [corrections.md](corrections.md) |
| OFX Lot 1 (M) | 2026-10-26 | Tests manuels sans code : CUDA contre CPU, parité au pixel (47,4 dB), centrage, *Un-squeeze*, défilement (L-122) | [archives/plan-ofx.md](archives/plan-ofx.md) |
| OFX Lot 2 | 2026-10-26 | Journal du plugin (`journal.rs`, `superview-core::logfile`, DEC-65 amendée), vu dans Resolve | idem |
| OFX Lot 3 | 2026-10-26 | Échec du noyau CUDA mémorisé par contexte (`PerContext`, DEC-66 amendée) | idem |
| OFX Lot 4 | 2026-10-27 | Chemin OpenCL à côté de CUDA : sonde, noyau sur tampons, colle, essai dans Resolve (DEC-68) ; 13,3 i/s en 4K | idem |
| OFX Lot 5, en partie (M) | 2026-10-27 | Export long en `FullySafe` (un seul rendu à la fois sur 21 min) ; OpenCL sur l'Intel UHD | idem ; le reste est **À faire** |
| OFX Lot 6 = Livraison | 2026-10-28 | Archive Windows du plugin à chaque version (DEC-69, #188), README (#189), v0.5.0 publiée et installée à la main | [archives/plan-livraison.md](archives/plan-livraison.md) |
| Audit de sécurité | 2026-11-11 | DLL GPU depuis System32, versions immuables et attestées, permissions de Claude Code (DEC-70, #192) | [corrections.md](corrections.md) |
| Alignement OTB, étape 1 | 2026-11-12 | Documents de `docs/` en minuscules, index `docs/README.md` (#193) | [corrections.md](corrections.md) |
| Alignement OTB, étape 2 | 2026-11-12 | Ce plan unique (fusion de `SUITE`, `PLAN-OFX`, `PLAN-LIVRAISON`), pièges rangés par domaine (DEC-71, #194) | [corrections.md](corrections.md) |
| Alignement OTB, étape 3 | 2026-11-12 | Contrôle automatique de la doc (`docs_guards.rs`), compétence `docs-sync`, section Claude Code de `CLAUDE.md` (#195) | [corrections.md](corrections.md) |
| Alignement OTB, étape 4 | 2026-11-12 | `CONTRIBUTING.md` (absorbe l'ancien `MERGING.md`), modèles d'issue et de PR, étiquettes `RN:` contrôlées par `pr-label.yml`, plus de rubrique `"*"` (DEC-72, #196) | [corrections.md](corrections.md) |
| Alignement OTB, étape 5 | 2026-11-12 | `unsafe` interdit hors du plugin, `deny.toml` (`yanked`, `wildcards`, `bans` en CI), `SECURITY.md` (portée, intégrité), garde-fou qui voit `git -C` et `sh -c` (DEC-70 amendée, #197) | [corrections.md](corrections.md) |
| Alignement OTB, étape 6 | 2026-11-13 | Hygiène CI : job `actionlint` (binaire épinglé par SHA-256), `audit.yml` chaque lundi, Dependabot cargo groupé (lundi, Europe/Paris), `persist-credentials: false`, bundle OFX gardé 7 jours (#198) | [corrections.md](corrections.md) |
| Alignement OTB, étape 7 | 2026-11-13 | Publication sur le modèle de `construire.yml` : brouillon, envoi par chaque build (`gh release upload --clobber`), liste exacte contrôlée, puis publication ; plus d'artefacts de version (DEC-73, #199) | [corrections.md](corrections.md) |
| Plugin sous Linux | 2026-11-15 | Essai dans Resolve Studio 21.1 (Ubuntu 26.04, RTX 4070 : CUDA, OpenCL, lecture 4K, export), archive `superview-ofx-<tag>-linux-x86_64.zip` dans `release.yml`, plancher glibc 2.34 contrôlé (DEC-69 amendée) | [tests-manuels.md](tests-manuels.md) |
| Version v0.6.0 | 2026-11-16 | Essai à blanc sur `master` (run 43842077418), puis publication (run 43849926498) : cinq fichiers, `sha256sum -c` et `gh attestation verify` verts. Première version passée par le brouillon (DEC-73) et avec l'archive Linux du plugin | [page de la version](https://github.com/Canaill51/superview/releases/tag/v0.6.0) |
| Version v0.6.1 | 2026-12-14 | Entretien : essai à blanc sur `master` (run 49289115075), puis publication (run 49292435554) : cinq fichiers, `sha256sum -c` et `gh attestation verify` verts. Substitut de `chrono` (DEC-74), correctifs de sécurité des dépendances, nombre entre guillemets refusé dans une clé numérique | [page de la version](https://github.com/Canaill51/superview/releases/tag/v0.6.1) |
| Remplacement de `chrono` | 2026-11-17 | `chrono` non maintenu (RUSTSEC-2026-0543) rougissait toute PR : substitut local sur `jiff`, `crates/chrono-shim`, mêmes résultats que `chrono` (DEC-74) | [corrections.md](corrections.md) |
| Repli NVENC faute de VRAM | 2026-12-14 | Un refus `out of memory` n'est plus un verdict (`is_memory_refusal`, hors cache, encodeur gardé) et le chemin réellement retenu s'affiche en ambre dans la fenêtre (DEC-76, L-125, #221) ; pistes (1) et (3) sur trois, neuf tests neufs dont huit contre-prouvés, et le repli vérifié à la main sur la RTX 4070 | [corrections.md](corrections.md) |
| Slint 1.19.1 | 2026-12-28 | Montée de 1.18.1 à 1.19.1 sans changement du code de la fenêtre ; vérification complète et audits verts, fenêtre d'accueil (thème sombre, Windows) comparée à l'ancienne, sans différence visible ; essayée à la main sous Windows par l'utilisateur. AppImage à essayer sous Linux (Wayland, presse-papiers) avant la prochaine version. Les avis « non maintenu » de `deny.toml` restent tous nécessaires | [architecture.md](architecture.md) |
