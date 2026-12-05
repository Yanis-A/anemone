# Anemone : installation et réglages

Anemone se place entre ton micro et ton chat vocal. Il nettoie ta voix et la met en avant, ajoute la musique, les pads de sons et des effets, puis envoie le tout à Discord ou au chat vocal d'un jeu, comme un micro ordinaire. Son interface est en français quand Windows l'est. Les nouveautés de chaque version sont dans le [changelog](CHANGELOG.md) (en anglais).

<p align="center">
  <img src="images/cockpit-fr.png" alt="La fenêtre d'Anemone en français : Voix et Rack FX à gauche, la Soundboard au centre, Musique, Mix et Sortie à droite" width="100%">
</p>

## 1. Installer

1. Il te faut **Windows 10 ou 11, en 64 bits**.
2. Installe **VB-Cable**, gratuit, depuis [vb-audio.com/Cable](https://vb-audio.com/Cable/). C'est un câble audio virtuel : Anemone envoie le son dedans, et Discord l'écoute comme un micro. Il n'est pas fourni avec Anemone. Redémarre si son installateur te le demande.
3. Télécharge [`Anemone-windows-x64.zip`](https://github.com/Yanis-A/anemone/releases/latest/download/Anemone-windows-x64.zip), décompresse-le où tu veux et lance `Anemone.exe`. Il n'y a pas d'installateur.

> **« Windows a protégé votre ordinateur » ?** Anemone n'est pas signé, alors SmartScreen peut prévenir au premier lancement. Clique sur **Informations complémentaires**, puis **Exécuter quand même**.

## 2. Régler Anemone

Ouvre le panneau des appareils (l'icône des curseurs, en haut) et vérifie :

- **Entrée** : ton micro (et son canal si l'entrée est stéréo, par exemple « Analogue 1/2 ») ;
- **Sortie** : ton casque ou tes enceintes ;
- **Sortie d'appel** : `CABLE Input (VB-Audio Virtual Cable)`.

## 3. Régler Discord

Ouvre les **Paramètres utilisateur** (la roue dentée, en bas à gauche), puis **Voix et vidéo** :

- **Périphérique d'entrée** : `CABLE Output (VB-Audio Virtual Cable)` ;
- **Périphérique de sortie** : ton casque, comme d'habitude ;
- **Profil d'entrée audio** : **Studio** (audio pur, sans aucun traitement).

Le profil Studio compte beaucoup : Anemone retire déjà le bruit et règle le niveau. Le traitement de Discord par-dessus abîmerait ta voix, la musique et les pads.

Clique sur **Vérifions** pour t'entendre comme les autres t'entendent.

Dans un jeu qui a son propre chat vocal, choisis `CABLE Output` comme micro, et coupe sa suppression de bruit s'il en a une.

## Les effets

Le panneau Rack FX a quatre emplacements, traversés dans l'ordre des chevrons (de 1 à 4) ; glisse une tuile pour la déplacer dans la chaîne, les autres lui font de la place. Un effet en *Bascule* laissé allumé le reste au prochain lancement. Un clic allume ou éteint un effet, et le clic droit choisit l'effet, sa variante, son intensité, son raccourci et son mode : *Bascule* (un appui allume, le suivant éteint) ou *Maintien* (actif tant que tu tiens la touche).

Pour le talkie-walkie du RP : choisis la variante *Walkie* du Lo-fi (elle passe d'elle-même en *Maintien*) et donne-lui un raccourci. Tu parles en tenant la touche, et le « kssht » part quand tu la relâches.

## Tes plugins VST3

Dans le panneau des appareils, section *Plugins (VST3)* : ajoute tes dossiers de plugins (ou coche *Reprendre les dossiers de FL Studio*), puis *Rechercher mes plugins (VST3)*. Ils apparaissent ensuite dans le clic droit d'une tuile du rack, *Effet* › *VST3* ; *Ouvrir l'interface* montre leur fenêtre. Seuls les VST3 sont pris en charge, et les plugins Waves sont écartés.

## Les applis sans réglage de micro

Un onglet de navigateur ou certains jeux prennent le micro de Windows sans demander. Coche *Devenir le micro de Windows quand Anemone tourne* dans le panneau des appareils : tant qu'Anemone tourne, ces applis entendent ta voix traitée. Quand tu le quittes, ton micro revient.

## Carte son à plusieurs entrées

Si ton entrée a deux canaux (par exemple « Analogue 1/2 »), choisis le bon dans *Canal d'entrée* : *1* si ton micro est branché sur l'entrée 1. En cas de souci, le lien *Ouvrir le journal des appareils* montre ce que la carte a vraiment donné.

## Bon à savoir

- **Te couper** : le bouton **ON AIR** en haut d'Anemone (On/Off) coupe tout ce qui part vers l'appel. Il a un raccourci global, qui marche aussi en jeu.
- **T'entendre dans le casque** : active *Entendre ma voix* dans le panneau Sortie.
- **Plus de son sur ton PC après l'installation de VB-Cable ?** Windows prend parfois le câble comme appareil par défaut. Appuie sur Win+R, tape `mmsys.cpl`, puis remets tes enceintes ou ton casque (onglet *Lecture*) et ton micro (onglet *Enregistrement*) comme périphériques par défaut. Ne mets jamais `CABLE Input` comme sortie par défaut : tout le son du PC partirait dans l'appel.
- Fermer la fenêtre laisse Anemone tourner dans la zone de notification, à côté de l'horloge. Les réglages sont gardés dans `%APPDATA%\Anemone\settings.json`.
- **Lancer avec Windows** (panneau des appareils) : Anemone démarre à l'ouverture de session, cachée près de l'horloge. La désactiver dans les *Applications de démarrage* du Gestionnaire des tâches décoche aussi la case.
- **La veille** : quand aucune appli n'écoute le câble, que la fenêtre est cachée et que rien ne joue (musique, pads, *Entendre ma voix*), Anemone arrête son traitement au bout de 10 s et ne consomme presque plus rien ; l'infobulle de l'icône indique *Anemone · veille*. Elle se réveille dès qu'une appli ouvre le micro.

## Référence

La fenêtre parle peu ; tout est ici.

**En-tête**
- Un clic sur **anemone** montre la version, les crédits et *Vérifier les mises à jour*. Au lancement, une fois par jour au plus, Anemone demande à GitHub sa dernière version (une seule requête, rien sur toi ni sur ton PC n'est envoyé). Un point violet près du nom signale une version plus récente ; *Télécharger* ouvre sa page.
- Le compteur de **coupures** compte le son arrivé trop tard depuis le lancement : *Appel* (le son n'est pas arrivé à temps dans le câble), *Musique* (le lecteur n'a pas été nourri à temps), *Débruiteur* (un moment de voix est passé sans débruitage). Quelques-unes par soirée, c'est normal ; il passe en ambre à 3 ou plus en une minute. Si ça grimpe : mode *Performances élevées* de Windows, carte branchée directement sur le PC, applis lourdes fermées, et en dernier recours l'anti-bruit coupé.
- **Dispositions** : *Complète*, *Soundboard* et *Musique*. Chacune garde tes changements (marqués d'une étoile) ; la rechoisir les annule. Un panneau se déplace par sa poignée ; *–* le masque, et le menu des dispositions le réaffiche.
- **ON AIR / COUPÉ** : coupé, plus rien ne part vers Discord ni vers le casque.

**Chemin du son** : micro → voix → Rack FX → mix avec la musique et les pads → limiteur → Discord et casque. L'anti-bruit et les effets ne touchent que ta voix.

**Voix**
- *Clean* : bruit retiré, niveau tenu, rien d'ajouté. *Broadcast* : un son radio plus léger, plus vivant. *Radio* (par défaut) : animateur FM, bas-médiums et nasillard retirés, de l'air, très stable. *Radio+* : plus de compression, de saturation et d'air, un écrêteur doux ; le plus fatigant à l'écoute.
- L'**anti-bruit** (activé par défaut) retire le bruit constant (ventilateur, pièce) avant le reste.
- Vumètres : *Micro* = crête avant traitement, *Voix* = voix traitée, *Comp* = réduction en cours. Le voyant *Parole* s'allume quand Anemone entend la parole ; la musique baisse alors.
- Le conseil de niveau : Anemone rattrape une entrée faible, mais le souffle du préampli monte d'autant ; mieux vaut monter le gain à la source. Un son écrêté ne se répare pas.

**Rack FX**
- *Autotune* : Dur (robot), Doux (naturel), Max ; Chromatique ou une tonalité. *Espace* : Écho, Réverb, Canyon. *Lo-fi* : Téléphone, Mégaphone, Walkie (son « kssht » au relâchement en *Maintien*, à la fin de la parole en *Bascule*). *Démon* : Démon (plus grave, plus sombre), Possédé (une octave en dessous ajoutée).
- Un emplacement VST3 affiche son coût CPU. Un plugin introuvable garde ses réglages jusqu'à ce qu'il soit retrouvé (recherche dans Appareils). Après un arrêt anormal, les VST3 ne se chargent plus jusqu'à ce que tu les recharges depuis le message ou l'icône près de l'horloge. La recherche ouvre chaque plugin dans un processus à part.

**Soundboard**
- Clic sur un pad : il joue. Un fichier déposé dessus remplace son son. Clic droit : volume, raccourci, re-clic (*Relancer* ou *Arrêter*), *Vider*. mp3, wav ou flac de 60 s maximum.
- *Layer* : jusqu'à 16 sons à la fois ; un pad rejoué repart du début. *Cut* : un pad coupe les autres en court fondu.

**Musique**
- Dépose des fichiers en haut (*Jouer maintenant*) ou sur la liste (*Ajouter à la playlist*), ou *+ Ajouter*. Double-clic sur un morceau pour le jouer. Un fichier manquant est sauté.
- *Enchaîner* activé : le morceau suivant suit ; désactivé, la lecture s'arrête et le suivant attend, comme un jingle.
- Clic ou glisser sur la barre pour se déplacer ; ← et → sautent de 5 s. Double-clic sur le volume pour -12 dB.

**Mix et sortie**
- Les presets règlent les trois curseurs (*Personnalisé* sinon). *Baisse* : de combien la musique passe sous ta voix (les pads ne baissent jamais). *Attaque* et *Remontée* : à quelle vitesse. *Limiteur* : la réduction sur tout le mix.
- *Discord* montre la crête envoyée à l'appel. *Casque* monte jusqu'à 0 dB et ne change jamais ce que reçoit Discord.
- Sans VB-Cable, rien ne part vers Discord, mais ton casque marche toujours.

**Raccourcis** : Ctrl ou Alt avec une lettre, un chiffre ou le pavé numérique, ou F1 à F24. Ctrl+Alt seul équivaut à AltGr : ajoute Shift. Clic droit sur une commande (ON AIR, Tout arrêter, lecture, suivant) pour lui donner un raccourci global. Échap annule la saisie d'un raccourci.

Anemone est gratuit. Fait par **Yanis “Yvvid” Arenes**.
