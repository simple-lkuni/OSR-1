# Blop (by Obsimo)

Firmware pour le synthé M-VAVE FM-1 : grilles d'accords jouables à un doigt, rythmes d'accords, kick et
sidechain, glide, reverb. Par Obsimo / OSR Records. Construit sur [fm1-base](https://github.com/charlesvestal/fm1-base)
et [felucca-bsp](https://github.com/hugelton/felucca-bsp).

État : **prototype, jamais testé sur un vrai FM-1.** Le code tourne dans le simulateur et dans le navigateur.

## Commandes

Une seule fonction par commande, sans touche shift.

| Commande | Fonction |
| --- | --- |
| Les 27 touches | Accords de la grille : même nom de note, même accord (Do5 = 8e accord). Blanches = sûrs, noires = épices. Sous le Do4 une octave plus bas, au-dessus du Do5 une octave plus haut |
| SELECT | Grille d'accords (38) |
| ALGORITHM | Rythme des accords (16). OFF : l'accord sonne tant que la touche est enfoncée. Avec un rythme, l'accord continue (latch) : retaper la même touche l'arrête |
| PRESET | Son (32, la famille s'affiche) |
| K1 / K2 / K3 / K4 | Les 4 réglages de la page en cours, toujours affichés en bas de l'écran. Page principale : cutoff, glide, longueur des notes, batterie (niveau ; 0 = pas de batterie) |
| FX | Page FX : delay, tremolo, chorus, reverb |
| SCL | Page ACCORDS : tonalité, voicing, richesse, strum |
| ENV | Page GROOVE : BPM, swing, densité (moins / plus de coups), sidechain on/off |
| LFO | Page BASSE : son (off, sub, rond, acid, reese, pluck, FM), niveau, motif (8), filtre |
| EDIT | Page DÉCOR : bestiole (8), forme des yeux (6), fond (8), accessoire (6) |
| GLO | Page BATTERIE : pattern (10, chacun avec son kit), kick, hi-hat, rim |
| (rappuyer sur une page) | Retour à la page principale |
| HOME | Retour à la page principale. Tenu : l'aide |
| SAVE | Recul : la bestiole dans son bocal, la musique entendue depuis l'extérieur |
| ARP / SEQ / PLAY / REC | La lampe / la boucle (page LOOP, voir plus bas) / boucle lecture/arrêt (HOME + PLAY : l'image seule) / nourrir |
| OCT- / OCT+ | Octave |
| HOME + REC (tenir 3 s) | Retour aux réglages du premier démarrage (compte à rebours ; lâcher avant = rien) |

Au premier démarrage : pas de batterie, pas d'effets, une légère reverb. Quand on monte la batterie, le pattern de départ est KICK ONLY. L'écran du firmware est en anglais. Le sidechain (ON par défaut) pompe sur les
kicks du pattern dès que la batterie est au-dessus de 0, même si le kick lui-même est à 0.

L'écran : une bestiole noire aux yeux lumineux, vue comme une photo d'écran en gros plan (grille de pixels, moiré).
Elle nage vers l'accord (gauche/droite = la touche, haut/bas = la hauteur, avec le glide), gonfle sur les coups du
rythme, se fait écraser par le sidechain, chaque kick envoie une onde. L'eau change de couleur avec les accords.
Cutoff = eau claire ou sombre, reverb = points lumineux, delay = échos. Elle dort quand rien ne joue.

Les réglages se sauvent tout seuls 4 secondes après le dernier changement, quand aucun accord ne joue.

## Boucle (SEQ)

Appuyer sur SEQ ouvre la page LOOP. PLAY lance ou arrête la boucle, depuis n'importe quelle page. Quand elle tourne, elle enregistre les accords joués, calés sur la double-croche la plus proche (overdub : ce qui est déjà là reste, les nouveaux accords s'ajoutent). La boucle fait 4, 8 ou 16 mesures (SELECT ou K3). K1 : boucle on/off. K2 : effacer. K4 : enregistrement on/off. Elle suit le tempo, le swing et l'horloge MIDI. Elle est gardée en mémoire vive : elle disparaît à l'extinction.

## Boucles (LOOP)

Huit boucles de 4, 8 ou 16 mesures. SEQ (appui court) ouvre la page LOOP.

- SEQ maintenu + touche noire 1 à 8 : choisit la boucle à enregistrer et arrête la lecture. PLAY la lance : elle est vide, donc silencieuse, jusqu'à ce que des accords y soient joués (overdub).
- PLAY (appui court) : lance ou arrête la lecture.
- PLAY maintenu + touche noire 1 à 8 : joue cette boucle. À l'arrêt, elle démarre tout de suite ; en lecture, elle prend le relais à la prochaine mesure. En attendant, l'écran affiche NEXT et la touche clignote. Chaque choix s'ajoute au morceau (8 au maximum).
- PLAY maintenu + touche noire 9 : efface le morceau. La lecture continue.
- SAVE maintenu + touche noire 1 à 8 : copie la boucle à enregistrer dans cet emplacement.
- Avec un rythme et les batteries, les batteries continuent pendant toute la boucle, même quand aucun accord ne joue.
- À l'arrêt, SEQ maintenu + touche noire 1 à 8 : un appui court choisit la boucle ; maintenu 400 ms, l'écran demande « CLEAR BANK ? » ; maintenu 900 ms, la boucle est effacée. Relâcher avant 900 ms annule.
- Les touches noires 10 et 11 ne servent à rien ici. Tout reste en mémoire vive : à l'extinction, c'est perdu.

## MIDI vers Ableton

Par le câble USB (le FM-1 n'a pas de sortie MIDI en jack). Les notes partent comme elles sonnent : les 4 notes de
l'accord et la basse, canal 1, avec le rythme, le strum, le latch et le glide (legato : les nouvelles notes partent
avant que les anciennes s'arrêtent, donc un synthé réglé en glide « legato » glisse de l'une à l'autre). La batterie
n'est pas envoyée.

## Synchro MIDI depuis Ableton

Blop suit l'horloge MIDI (MIDI clock) qui arrive par USB : le tempo d'Ableton remplace le BPM (la page GROOVE affiche
« 124 SYNC »), et les rythmes, la basse et la batterie se calent sur ses temps. Quand Ableton s'arrête ou n'envoie plus
d'horloge, Blop continue seul au dernier tempo. Dans Ableton : Préférences → Link/Tempo/MIDI, ligne de sortie de
« Blop FM-1 », cocher **Sync**.

## Fabriquer le firmware

Le plus simple : pousser ce dépôt sur GitHub. Le workflow `.github/workflows/build.yml` télécharge l'outil de
compilation de JieLi et le SDK AC79, lance les tests du simulateur, puis fabrique `build/blop.fwsc`. Le fichier se
récupère dans l'onglet Actions, rubrique « Artifacts ».

En local (Linux x86-64) :

    git clone --recursive <ce dépôt> && cd osr1
    python3 fm1-base/tools/build.py . --host            # simulateur
    build/host/blop_host tests/basic.txt build/host      # tests, captures d'écran, sons
    fm1-base/tools/get_toolchain.sh && fm1-base/bsp/tools/get_sdk.sh
    JIELI_TOOLCHAIN=~/.jieli/toolchain AC79_SDK=~/.jieli/ac79-sdk python3 fm1-base/tools/build.py .
    tools/build_web.sh                                   # version navigateur (Zig)

## Fichiers

- `app.c` : commandes, grilles, écran 240 x 240, réglages
- `dsp/engine.c` : moteur sonore (voix sub / FM / corde pincée, filtre, enveloppes, séquenceur, kick, sidechain,
  chorus, delay, reverb)
- `data.h` : sons, rythmes et grilles, générés depuis le prototype (`node tools/gen_data.mjs`)
- `prototype/` : le prototype navigateur d'origine

## Charge processeur

Firmware réel (`Blop.fwsc`) lancé dans l'émulateur de la puce [fm1-emu](https://github.com/joakimeriksson/fm1-emu)
(horloge émulée à 240 MHz) : **18 à 19 % du temps dans l'interruption audio**, accord tenu (son SIROP), kick et
sidechain compris. Le vrai FM-1 tourne vers 360 MHz. Il reste donc beaucoup de marge (reverb plus riche, plus de voix).
À confirmer sur la machine (`plat_cpu_pct`).

## Télécharger

La dernière version compilée est sur la page **Releases** du dépôt (`Blop.fwsc`, pas encore testée sur un vrai FM-1).

## Licence

OSR-1 est un logiciel libre sous **GPL-3.0-only** (voir `LICENSE`). Le code reste public, chacun peut l'étudier, le
modifier et le redistribuer sous la même licence. Il peut donc reprendre du code d'autres firmwares FM-1 sous GPL
(Felucca, Clipper...) ; chaque emprunt est crédité dans `CREDITS.md`.

Les fichiers de fm1-base et felucca-bsp restent sous MPL-2.0 (compatible avec la GPL).
Le paquet installable contient trois fichiers du SDK AC79 de JieLi (Apache-2.0).
