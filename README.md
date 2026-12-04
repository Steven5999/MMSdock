<p align="center">
  <img src="docs/img/banner.png" alt="MMSdock — plugin OpenDeck pour le Mars Gaming MSD-ONE" width="100%">
</p>

<p align="center">
  <img alt="Version" src="https://img.shields.io/badge/version-1.0.0-white?style=flat-square&labelColor=111">
  <img alt="Licence" src="https://img.shields.io/badge/licence-GPL--3.0-white?style=flat-square&labelColor=111">
  <img alt="OpenDeck" src="https://img.shields.io/badge/pour-OpenDeck-white?style=flat-square&labelColor=111">
  <img alt="Langues" src="https://img.shields.io/badge/langues-FR%20%7C%20EN-white?style=flat-square&labelColor=111">
</p>

<p align="center"><b>Français</b> · <a href="README.en.md">English</a></p>

# MMSdock

**MMSdock** fait fonctionner votre **Mars Gaming MSD-ONE** dans [OpenDeck](https://github.com/ninjadev64/OpenDeck) et lui ajoute tout ce qui manque : horloge, météo, agenda, contrôle du son, macros, GIF animés, fond d'écran sur les 18 touches, effets de lumière, thèmes… le tout réglable depuis **une seule fenêtre**, sans fichier de configuration à éditer.

Un seul plugin à installer. Plus besoin des anciens plugins séparés (audio, météo, horloge, image/GIF, changement de profil, entrée moniteur, ouverture d'application) : ils sont tous intégrés.

---

## Sommaire

- [Installation en 2 minutes](#installation-en-2-minutes)
- [Les 20 actions](#les-20-actions)
- [La fenêtre de réglages](#la-fenêtre-de-réglages)
- [Fond d'écran animé](#fond-décran-animé-sur-les-18-touches)
- [Effets de lumière](#effets-de-lumière)
- [Thèmes](#thèmes)
- [Veille et luminosité](#veille-et-luminosité)
- [Gestes : appui long et double appui](#gestes--appui-long-et-double-appui)
- [Sauvegarde et restauration](#sauvegarde-et-restauration)
- [Mises à jour automatiques](#mises-à-jour-automatiques)
- [Extension navigateur](#extension-navigateur)
- [Langues](#langues)
- [Limites à connaître](#limites-à-connaître)
- [Questions fréquentes](#questions-fréquentes)

---

## Installation en 2 minutes

1. Téléchargez **`MMSdock.plugin.zip`** dans la page [Releases](../../releases/latest).
2. Dans OpenDeck : **Plugins → Install from file** et choisissez ce fichier.
3. Si vous aviez un plugin **AKP153** ou **MGDC**, désinstallez-le (il réclame le même appareil).
4. Si vous utilisiez les anciens plugins séparés (Contrôle Audio, Météo précise, Horloge, Image & GIF, Profile Switcher, Ouvrir une application, Monitor Input Switch), désinstallez-les aussi pour éviter les doublons, puis reposez les actions MMSdock sur vos touches.
5. Branchez le MSD-ONE : il apparaît dans OpenDeck. Glissez les actions de la catégorie **MMSdock** sur vos touches.

**Ouvrir les réglages** : OpenDeck → onglet *Plugins* → engrenage à côté de MMSdock. Une fenêtre s'ouvre, sans barre d'adresse, dans votre navigateur (Brave, Chrome ou Edge).

> Tout est enregistré automatiquement. Aucun bouton « Appliquer » à chercher.

---

## Les 20 actions

<p align="center"><img src="docs/img/actions.png" alt="Les 20 actions MMSdock" width="100%"></p>

### 8 actions MMSdock

| Action | Ce qu'elle fait |
|---|---|
| **Horloge** | Affiche l'heure d'un pays (heure d'été comprise). Format 12 / 24 h, secondes, date, nom du pays, fond uni / dégradé / image, police, taille, gras, italique, contour. |
| **Météo précise** | Météo d'une ville (données Open-Meteo, **gratuit, sans clé**). Un appui change de vue : température, ressenti, vent, humidité, min / max, pluie, puis retour automatique. Unités et actualisation (5 min à 1 h) au choix, images personnalisables par condition. |
| **Agenda** | Prochain événement de votre calendrier avec **décompte** (« 2 h 15 », « 12 min », « En cours »). Fonctionne avec un lien iCal (Google Agenda, Outlook, iCloud, Nextcloud, Proton…) ou un fichier `.ics`, sans compte à relier. Événements récurrents, annulés, fuseaux horaires gérés. Couleur d'alerte sous un seuil réglable. Un appui actualise. |
| **Image / GIF** | Affiche une image ou un **GIF animé** (fichier glissé-déposé, chemin sur votre PC ou lien). Ajustement entier / remplir / étirer, animation activable, raccourci clavier facultatif envoyé à l'appui. |
| **Macro enchaînée** | Une touche lance une **série d'étapes** : raccourcis clavier, ouverture d'applications, attentes. Jusqu'à 50 étapes. Un second appui arrête la macro. Bouton « Enregistrer » pour capturer un raccourci directement au clavier. |
| **Ouvrir une application** | Lance une application, un fichier, une URL ou un lien comme `steam://…`, avec arguments et dossier de travail facultatifs. Le nom peut s'afficher sur la touche. |
| **Ouvrir un profil** | Bascule vers un profil OpenDeck en un appui. |
| **Changer d'entrée moniteur** | Alterne l'entrée de votre écran entre deux sources (par exemple PC en DisplayPort / console en HDMI) via DDC/CI. Boutons pour trouver les bons codes de **votre** écran. |

### 12 actions audio

| Action | Ce qu'elle fait |
|---|---|
| **Volume +** / **Volume −** | Règle le volume. Maintien = répétition ; double appui = montée ou descente continue. |
| **Mute** | Coupe / remet le son, l'icône suit l'état. |
| **Master** | Niveau + mute avec **barres animées** qui suivent le son. Couleurs réglables. |
| **Mute micro** | Coupe / remet le micro par défaut. |
| **Volume fixe** | Règle le volume sur un pourcentage choisi. |
| **Lecture / Pause**, **Piste précédente**, **Piste suivante** | Contrôle du lecteur multimédia. |
| **Titre en cours** | Affiche titre et artiste, **défilant**. |
| **Changer de sortie audio** | Passe d'une sortie à l'autre (haut-parleurs, casque…) parmi celles que vous choisissez. |
| **Paramètres du son** | Ouvre les paramètres de son de Windows. |

**Cible intelligente** : si un navigateur est au premier plan et que l'extension est connectée, le volume de **l'onglet** est réglé ; sinon l'application qui joue du son ; sinon le volume général.

---

## La fenêtre de réglages

Une interface unique, en verre dépoli noir et blanc, avec **10 onglets** : Luminosité, Veille, Fond d'écran, Effets, Touches, Appareil, Apparence, Sauvegarde, Mises à jour, À propos. Navigation aux flèches du clavier, dernier onglet mémorisé, reconnexion automatique si OpenDeck redémarre.

<p align="center"><img src="docs/img/settings-brightness.png" alt="Onglet Luminosité" width="85%"></p>

La page n'est servie **que sur votre ordinateur** (127.0.0.1) : rien n'est exposé sur le réseau.

---

## Fond d'écran animé sur les 18 touches

Choisissez un **GIF animé** (ou une image fixe PNG, JPG, WebP) : il est étalé sur les 18 touches comme **un seul grand écran** (6 × 3).

<p align="center"><img src="docs/img/settings-wallpaper.png" alt="Onglet Fond d'écran" width="85%"></p>

- Ajustement : image entière, écran rempli (recadré) ou rempli (déformé) ; vitesse de 25 % à 400 %.
- Par défaut le fond n'occupe que les **touches vides** ; une option le fait passer aussi sous les touches qui ont une icône.
- Le fichier est copié par MMSdock : le déplacer ou le supprimer ensuite ne change rien.
- Rien n'est affiché pendant la veille ni pendant un effet de lumière.

---

## Effets de lumière

<p align="center"><img src="docs/img/settings-effects.png" alt="Onglet Effets" width="85%"></p>

Un effet au choix pour chaque moment : **allumage**, **extinction** (fermeture d'OpenDeck), **changement de profil** et **réveil de la veille**.

- Formes : fondu, linéaire, serpent, spirale, lignes, pluie, moulin à vent, touche par touche, ou **aléatoire**.
- **10 palettes** (arc-en-ciel, pastel, aurore, coucher de soleil, océan, feu, synthwave, glace, forêt, néon), une couleur unique, ou **votre palette de 2 à 4 couleurs**.
- Traînée lumineuse optionnelle, durée de 0,1 à 2 s.
- Un bouton **Tester** sur chaque effet. Un appui sur une touche interrompt l'effet immédiatement.
- Désactivés par défaut.

---

## Thèmes

### Thème de la page de réglages

<p align="center">
  <img src="docs/img/theme-page-noel.png" alt="Thème Noël" width="49%">
  <img src="docs/img/theme-page-mono.png" alt="Thème Monochrome" width="49%">
</p>

**Liquid glass** (par défaut), **Noël** (sapins, guirlandes, neige qui tombe) et **Monochrome** (à plat, filets fins). Le thème choisi s'applique aussi au panneau de l'extension navigateur.

### Thème d'icônes

<p align="center"><img src="docs/img/icon-themes.png" alt="Thèmes d'icônes" width="100%"></p>

Les icônes des actions et des touches suivent le thème choisi : **Liquid glass**, **Noël**, **Monochrome**… ou **Personnalisé** : vous choisissez fond (transparent, uni ou dégradé), couleur, forme (carré arrondi, carré, rond), bordure, taille, reflet de verre et **style** (Standard, Gras, Fin, Contour, Pixel rétro, Ombre portée, Néon, Cyberpunk), avec des modèles prêts à l'emploi.

<p align="center"><img src="docs/img/settings-theme.png" alt="Onglet Apparence" width="85%"></p>

---

## Veille et luminosité

<p align="center"><img src="docs/img/settings-sleep.png" alt="Onglet Veille" width="85%"></p>

- **Luminosité** : curseur appliqué immédiatement et mémorisé, plus un **planning jour / nuit** automatique (heure de début et niveau pour chaque période).
- **Veille** après 1, 5, 10 ou 30 minutes : éteindre l'écran ou le tamiser, avec une image de veille (logo MMSdock par défaut, ou la vôtre : une touche, répétée, ou étalée sur tout l'écran) ou l'**heure sur tout l'écran**.
- Réveil par appui sur une touche (qui peut ne pas déclencher l'action).
- Option **Écran verrouillé** : l'appareil s'éteint quand Windows est verrouillé et se rallume au déverrouillage.

---

## Gestes : appui long et double appui

<p align="center"><img src="docs/img/settings-keys.png" alt="Onglet Touches" width="85%"></p>

Activez l'**appui long** et/ou le **double appui** : chaque geste ajoute à l'appareil, dans OpenDeck, un bloc de 3 rangées de touches virtuelles où vous posez l'action voulue. Les durées sont réglables. Désactivés par défaut.

---

## Sauvegarde et restauration

<p align="center"><img src="docs/img/settings-backup.png" alt="Onglet Sauvegarde" width="85%"></p>

Un seul fichier `.zip` contient **tout** : profils, images des touches, réglages d'OpenDeck et de ses plugins, et les fichiers d'images / GIF utilisés.

- Aperçu avant restauration, choix de l'appareil de destination, restauration « exacte » en option.
- Une **copie de sécurité automatique** de l'état actuel est faite avant toute restauration.
- Les plugins ne sont pas dans la sauvegarde : la liste est affichée à l'import pour que vous les réinstalliez.
- Après une restauration, quittez complètement OpenDeck (zone de notification → Quitter) puis relancez-le.

---

## Mises à jour automatiques

<p align="center"><img src="docs/img/settings-update.png" alt="Onglet Mises à jour" width="85%"></p>

MMSdock vérifie s'il existe une nouvelle version après l'ouverture d'OpenDeck, puis toutes les 12 h, et propose : **Installer maintenant**, **Plus tard** ou **Ignorer cette version**. Chaque archive est **signée** : une archive modifiée ou signée par quelqu'un d'autre est refusée. Après l'installation, relancez OpenDeck.

---

## Extension navigateur

Fournie avec MMSdock (Brave, Chrome, Edge) : elle permet aux touches audio de régler le volume **de l'onglet** au premier plan, et ajoute un petit panneau (volume, muet, état) aux couleurs du thème choisi. Installation : `chrome://extensions` → mode développeur → *Charger l'extension non empaquetée* → dossier `extension` du plugin (boutons d'aide dans l'onglet *Mises à jour*).

---

## Langues

L'interface est en **français** et **anglais**, choisie automatiquement d'après la langue de Windows, ou à la main dans *Apparence → Langue*.

<p align="center"><img src="docs/img/settings-language.png" alt="Choix de la langue dans Apparence" width="85%"></p>

---

## Appareil et diagnostic

<p align="center"><img src="docs/img/settings-device.png" alt="Onglet Appareil" width="85%"></p>

- **Vitesse d'affichage** : profils *Turbo* (par défaut, changement de profil sans délai), *Équilibré* ou *Qualité maximale*.
- Informations de l'appareil et statistiques en direct.
- **Réinitialiser l'écran du MSD** : remet l'appareil à zéro (utile si un ancien fond d'écran reste affiché).
- Onglet *À propos* : bouton pour copier un diagnostic à joindre à un message de support.

---

## Limites à connaître

- Les actions **audio**, **entrée moniteur**, et l'installation automatique des mises à jour fonctionnent sous **Windows** (10 ou plus récent).
- Le **MSD-ONE de première génération** n'envoie pas le relâchement des touches : l'appui long ne peut pas y fonctionner ; utilisez le double appui, ou les modes « rampe » de Volume + / −.
- L'USB de l'appareil transmet environ **30 images de touche par seconde** : un GIF qui bouge sur tout l'écran peut être saccadé (des images sont sautées pour garder la bonne vitesse). Un GIF avec une grande zone fixe reste fluide.
- Agenda : pas de `BYSETPOS` ni de `RDATE` ; un calendrier de plus de 8 Mo est refusé.
- L'adresse secrète d'un calendrier est enregistrée dans les réglages de la touche, donc dans les sauvegardes : **ne partagez pas un fichier de sauvegarde**.

---

## Questions fréquentes

**Mon appareil n'apparaît pas.** Vérifiez qu'aucun plugin AKP153 ou MGDC n'est installé, puis redémarrez OpenDeck.

**Les icônes d'un nouveau thème ne changent pas.** Cliquez sur *Appliquer aux touches maintenant* puis *Relancer OpenDeck* dans *Apparence*.

**Un ancien fond d'écran s'affiche à l'allumage.** Onglet *Appareil* → *Réinitialiser l'écran du MSD*.

**Où sont mes réglages ?** Dans les réglages globaux d'OpenDeck, donc inclus dans la sauvegarde MMSdock.

---

## Pour les développeurs

Compilation, publication et architecture : [docs/DEVELOPPEMENT.md](docs/DEVELOPPEMENT.md).

## Licence et crédits

Distribué sous licence **GPL-3.0** (voir [LICENSE](LICENSE)). Basé sur [opendeck-akp153](https://github.com/4ndv/opendeck-akp153) d'Andrey Viktorov, via la bibliothèque `mirajazz`. Météo : [Open-Meteo](https://open-meteo.com).
