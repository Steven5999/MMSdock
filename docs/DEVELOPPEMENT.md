# MMSdock – notes pour le développeur

> Document technique (compilation, publication, architecture). La présentation destinée aux utilisateurs est dans le [README](../README.md).

Plugin OpenDeck pour le Mars Gaming MSD-ONE (0b00:1000 et 0b00:1005).
Basé sur opendeck-akp153 (GPL-3.0) via la bibliothèque mirajazz.

## Installation
1. OpenDeck → Plugins → Install from file → `opendeck-msdone.plugin.zip`
2. Linux : copier `40-opendeck-msdone.rules` dans /etc/udev/rules.d/, puis
   `sudo udevadm control --reload-rules`, rebrancher l'appareil, relancer OpenDeck.
3. Désinstaller les plugins AKP153 / MGDC s'ils sont installés (ils réclament le même appareil).

## Modifier
- `src/mappings.rs` : IDs USB, taille des images, protocole, nombre de touches
- `src/inputs.rs` : correspondance des touches
- `manifest.json` : nom, UUID, DeviceNamespace (2 caractères, unique)
Build : `cargo build --release`

## Compilation avec fenêtre de progression
Double-clique sur `BUILD-VISUEL.bat` : barre d'avancement, temps écoulé et journal en direct.
`INSTALLER-MMSdock.bat` fait la même chose en mode texte.

## Mises à jour automatiques
MMSdock se met à jour depuis **GitHub Releases** (dépôt privé), chaque archive étant **signée** (Ed25519) : une archive non signée, modifiée ou signée par quelqu'un d'autre est refusée.
- **Publier** (sur le PC où tu compiles) : double-clique sur `PUBLIER-MMSdock.bat`. Il compile, signe et envoie directement la version sur GitHub (rien n'est copié dans OpenDeck).
  Avant chaque publication, augmente la version, **identique** dans `Cargo.toml` et `manifest.json`. La première section de `PROGRES.md` devient le texte des nouveautés.
  La première fois, il s'occupe de tout : GitHub CLI, connexion, dépôt privé, clé de signature (`%APPDATA%\MMSdock-publish\signing.key` : **à sauvegarder**, sans elle les copies déjà installées ne pourront plus se mettre à jour).
- **Recevoir** : 20 s après l'ouverture d'OpenDeck (puis toutes les 12 h), une fenêtre propose la nouvelle version (nouveautés, date) : *Installer maintenant*, *Plus tard*, *Ignorer cette version*.
  Réglages de MMSdock, onglet « Mises à jour » : vérifier à la demande et installer. Le dépôt est intégré à la compilation et le jeton se règle depuis `MMSdock.bat`.
  Le jeton reste dans `%LOCALAPPDATA%\MMSdock\update.json` (jamais dans les réglages d'OpenDeck ni dans les sauvegardes).
- Après l'installation : quitter complètement OpenDeck (zone de notification › Quitter) puis le relancer.
- Première mise en place : `PUBLIER-MMSdock.bat`, puis `BUILD-VISUEL.bat` pour installer cette version sur le PC ; ensuite uniquement `PUBLIER-MMSdock.bat`.

## Réglages
Dans OpenDeck, onglet Plugins, clique sur l'engrenage à côté de MMSdock : une fenêtre s'ouvre SANS barre d'adresse (Brave, Chrome ou Edge en mode application ; sinon onglet du navigateur par défaut, adresse réduite à `/`), avec le logo MMSdock en favicon (luminosité avec curseur
et planning jour/nuit ; veille, effets et gestes sont actifs). Les réglages sont enregistrés automatiquement
dans les réglages globaux d'OpenDeck. La page est servie par le plugin, uniquement sur cet ordinateur (127.0.0.1) ; le jeton d'accès est échangé contre un cookie de session, jamais affiché. `MMSDOCK_BROWSER` (chemin d'un .exe) force le navigateur utilisé.
Confort : navigation aux flèches entre onglets, dernier onglet retenu, enregistrement immédiat si la fenêtre se ferme, reconnexion automatique si le plugin redémarre, relecture des réglages au retour sur la fenêtre.
(Veille, effets, horloge et gestes d'appui long / double appui sont actifs. Chaque geste activé ajoute 3 rangées de touches virtuelles à l'appareil dans OpenDeck.)

## Langues
Les pages (Réglages, fenêtre de mise à jour, propriétés des touches) suivent la langue du système : français, sinon anglais.
Les textes sont traduits par `assets/i18n.js` (dictionnaire `LANGS.en`) ; pour ajouter une langue, copier ce bloc et traduire les valeurs.
Pour tester : ajouter `?lang=en` à l'adresse de la page Réglages (`?lang=auto` pour revenir à la détection automatique).

## Sauvegarde et restauration
Onglet « Sauvegarde » des réglages : **Enregistrer la sauvegarde** crée un seul fichier `.zip` avec tous les profils, les images des touches, le profil
sélectionné, les réglages d'OpenDeck et de ses plugins (dont MMSdock : luminosité, veille, effets, gestes) et les fichiers d'images / GIF que les touches
« Image / GIF » (mode « chemin ») et l'image de veille lisent sur le disque. Après une réinstallation : installer OpenDeck + MMSdock, puis **Importer** le
fichier. Les fichiers externes sont recopiés dans `<dossier OpenDeck>/mmsdock-files/` et les chemins réécrits.
- Aperçu avant de restaurer, choix de l'appareil de destination (si l'identifiant a changé), option « restaurer aussi les réglages », option « restauration
  exacte » (supprime d'abord les profils actuels de l'appareil).
- L'état actuel est copié dans `<dossier OpenDeck>/mmsdock-backups/avant-restauration-*.zip` avant toute écriture (5 copies gardées).
- Les plugins ne sont PAS dans la sauvegarde (la liste est affichée à l'import : à réinstaller dans OpenDeck).
- OpenDeck garde ses profils en mémoire : après l'import, quitter complètement OpenDeck (zone de notification > Quitter) puis le relancer.
- Dossier d'OpenDeck : déduit de l'emplacement du plugin ; `MMSDOCK_OPENDECK_DIR` force un autre dossier.
- OpenDeck propose aussi sa propre sauvegarde (Paramètres), qui inclut en plus les plugins ; celle de MMSdock ajoute les fichiers d'images externes,
  le choix de l'appareil et l'aperçu.

## Tests
Il n'y a plus d'onglet « Tests » : chaque test est dans l'onglet qu'il concerne. « Luminosité » : rampe (10 % / 100 %), fondu éteint/allumé, retour au niveau réglé.
« Veille » : mettre en veille / réveiller. « Effets » : un bouton « Tester » par effet (joue l'effet avec sa forme, sa durée et sa couleur réglées) et
« Essayer une animation de lumière » (sept formes). Aucun réglage n'est modifié.

## Veille
Onglet « Veille » des réglages : délai d'inactivité (Jamais, 1, 5, 10, 30 min), mode (éteindre ou tamiser), image de veille (logo MMSdock par défaut,
ou ton image : une touche, répétée sur toutes les touches, ou découpée sur tout l'écran) et réveil par une touche. Le bouton « Mettre en veille maintenant »
endort l'appareil tout de suite. L'image de veille ne s'affiche qu'en mode « Tamiser ». L'option « Horloge » affiche l'heure (HH:MM) sur tout l'écran,
mise à jour à chaque minute pleine.

## Effets
Onglet « Effets » des réglages : un effet au choix (Désactivé par défaut, sept animations de lumière colorées, Aléatoire) et une durée
(0,1 à 2 s) pour chaque moment : allumage (branchement, démarrage du plugin), extinction (fermeture d'OpenDeck), changement de profil
et réveil de la veille.
- Les anciens fondus (Fondu, Vague, Ondulation, Balayage, Éparpillé) ont été retirés. Un réglage qui les utilisait encore devient « Aléatoire ».
- Animations de lumière (« Lumière : linéaire, serpent, spirale, lignes, pluie, moulin à vent, touche par touche ») : une tête lumineuse parcourt
  les touches ; chaque touche s'allume dans une couleur de la palette choisie (arc-en-ciel, pastel, aurore, coucher de soleil, océan, feu,
  synthwave, glace, forêt, néon), une couleur unique, ou une palette personnalisée de 2 à 4 couleurs que tu choisis (fondues de l'une à l'autre) ; un aperçu
  en dégradé s'affiche sous le réglage. Puis l'icône apparaît. La case « Traînée lumineuse » allonge l'estompage de la couleur.
  À l'extinction, la couleur s'allume sur l'icône puis s'éteint. « Aléatoire » tire une des sept animations.
- Un appui sur une touche ou une nouvelle image d'OpenDeck interrompt l'effet : l'affichage final apparaît aussitôt.
- Le changement de profil est reconnu quand au moins 6 touches changent d'un coup (un changement de page compte aussi).
- L'extinction se joue quand OpenDeck se ferme proprement ; un câble débranché ne peut pas être animé.
- Réglage de la vitesse selon l'USB : variable d'environnement MMSDOCK_FX_FRAME_MS (20 à 500, défaut 40) ; MMSDOCK_PERF=1 affiche
  la durée réelle de chaque effet.

## Vitesse d'affichage (changement de profil sans délai)
Les icônes partent vers l'appareil au fil de l'eau : dès qu'une icône est prête elle est envoyée, sans attendre que OpenDeck ait envoyé toutes les
autres ; un seul ordre final fait apparaître l'ensemble d'un coup. Onglet « Appareil » des réglages : profil « Turbo » (défaut, icônes plus légères,
environ 25 % de paquets USB en moins), « Équilibré » ou « Qualité maximale » (ancien réglage). Si un effet est actif pour le changement de profil, les
icônes sont gardées jusqu'à la fin pour être jouées avec l'effet (tous les effets sont désactivés par défaut).
MMSDOCK_PERF=1 affiche, pour chaque rafale, le temps entre la première image reçue et la fin de l'envoi.

## Changer d'entrée moniteur (DDC/CI)
Ancien plugin « Monitor Input Switch », maintenant intégré (action « Changer d'entrée moniteur » dans la catégorie MMSdock). Désinstalle l'ancien plugin
`com.exemple.monitorinput` pour éviter un doublon. Glisse l'action sur une touche : un appui alterne l'entrée du moniteur entre A et B (ex. PC en DisplayPort / PS5 en HDMI).
Dans l'inspecteur : titre, couleur et code d'entrée (VCP 0x60) de chaque côté, index du moniteur (-1 = tous), boutons « Lister » et « Lire l'entrée actuelle »
pour trouver les bons codes de TON écran. Windows uniquement. Les réglages de l'ancien plugin restent valables.
Plus rapide que l'ancienne version : appel direct à Windows (plus de PowerShell), 3 essais automatiques si l'écran ne répond pas, état relu au réveil de Windows.

## Météo précise
Ancien plugin « Météo précise », maintenant intégré (action « Météo précise »). Désinstalle l'ancien plugin `com.user.meteo` pour éviter un doublon.
Données Open-Meteo (gratuit, sans clé). Ville, unités, vue principale, actualisation (5 min à 1 h), style du texte et images personnalisées par condition :
tout se règle dans l'inspecteur, comme avant. Un appui change de vue (température, ressenti, vent, humidité, min/max, pluie) puis revient après 8 s.
Point orange = données anciennes (connexion perdue). Une seule tâche de fond pour toutes les touches, requêtes partagées entre touches de la même ville,
actualisation automatique 3 s après le réveil de Windows.

## Ouvrir une application
Ancien plugin « Ouvrir une application », maintenant intégré (désinstalle l'ancien `com.utilisateur.openapp`). Lance une application, un fichier, une URL ou un protocole
(steam://...) ; arguments et dossier de travail facultatifs ; option pour afficher le nom sur la touche. Appel direct de Windows (plus de cmd.exe), arguments jamais
interprétés par un shell.

## Horloge
Ancien plugin Stream Deck « Horloge » (`com.user.horloge`), maintenant intégré (action « Horloge » dans la catégorie MMSdock). Désinstalle l'ancien plugin pour éviter un doublon.
Affiche l'heure d'un pays sur une touche (changements d'heure d'été compris) : format 12 / 24 h, secondes, date et pays facultatifs, fond uni / dégradé / image
(assombrissable), police, taille, position, gras, italique, contour. Les réglages de l'ancien plugin gardent les mêmes noms.
Plus léger que l'ancienne version : plus de page HTML cachée ni de minuteur par touche ; une seule tâche de fond se réveille à la seconde (si une touche affiche
les secondes) ou à la minute pleine, et une image n'est envoyée que si le texte a changé. Rien n'est envoyé pendant la veille ; au réveil, l'heure est remise à jour tout de suite.

## Agenda
Action « Agenda » (catégorie MMSdock) : affiche le prochain événement d'un calendrier avec un décompte (« 2 h 15 », « 12 min », « 3 j », « En cours »), son titre sur deux lignes
et le jour / l'heure. Le décompte passe à une couleur d'alerte quand il reste moins de N minutes (réglable). Appui sur la touche = actualiser le calendrier tout de suite.
Source = un calendrier au format iCalendar (.ics), au choix : **un lien** (Google Agenda « adresse secrète au format iCal », Outlook.com « calendrier publié », iCloud « calendrier public »,
Nextcloud, Proton… ; `webcal://` accepté) ou **un fichier** sur ton PC. Aucun compte à relier, aucune clé.
Réglages : actualisation (1 à 120 min), durée de recherche (1 à 365 jours), événement en cours affiché ou non, événements « toute la journée » inclus ou non, titre / jour et heure
affichés ou non, 12 / 24 h, fond uni ou dégradé, police, taille du décompte, couleurs, gras, contour.
Compatible avec les événements récurrents (tous les jours / semaines / mois / ans, intervalle, nombre d'occurrences, date de fin, « 1er vendredi », « dernier lundi »), les dates
supprimées, les occurrences déplacées, les événements annulés et les fuseaux horaires (IANA et noms Windows courants).
Limites : pas de BYSETPOS ni de RDATE ; un fuseau inconnu est lu comme l'heure de cet ordinateur ; un calendrier de plus de 8 Mo est refusé.
Comme l'horloge : une seule tâche de fond (réveil à la minute pleine, dormante sans touche), un calendrier partagé par plusieurs touches n'est téléchargé qu'une fois, une image
n'est envoyée que si l'affichage a changé, rien n'est envoyé pendant la veille, et si un téléchargement échoue les derniers événements connus restent affichés (nouvel essai après 60 s).
**Attention** : l'adresse secrète d'un calendrier donne accès à sa lecture. Elle est enregistrée dans les réglages de la touche, donc dans les profils d'OpenDeck **et dans les
sauvegardes MMSdock** : ne partage pas un fichier de sauvegarde. Elle n'est jamais écrite dans les journaux ni affichée sur la touche. Un fichier .ics choisi par son chemin
n'est pas embarqué dans les sauvegardes (comme les images de l'action Image / GIF).

## Image / GIF
Ancien plugin « Image & GIF Button » (`com.imagegif.opendeck`, Node.js), maintenant intégré (action « Image / GIF » dans la catégorie MMSdock). Désinstalle l'ancien
plugin pour éviter un doublon, puis repose l'action sur tes touches (son identifiant a changé ; les réglages gardent les mêmes noms).
Affiche une image fixe ou un GIF animé : fichier importé (glisser-déposer, GIF jusqu'à 4 Mo), chemin d'un fichier sur ton PC (pour les gros GIF) ou lien direct.
Ajustement entier / remplir / étirer (GIF), option « Animer », et raccourci clavier facultatif envoyé à l'appui sur la touche (ex. `mod+s`, `num*`).
Plus léger que l'ancienne version : plus de Node.js ni de PowerShell ; GIF décodé en natif puis réduit en JPEG 144 x 144 ; une seule tâche de fond pour tous
les GIF animés (dormante sans GIF), horloge fixe (une image en retard n'est jamais envoyée en rafale) ; un GIF sur plusieurs touches n'est décodé qu'une fois et
un retour sur un profil déjà vu s'affiche tout de suite (cache de 24 Mo). Rien n'est envoyé pendant la veille ni pendant un effet ; au réveil le GIF reprend.
Limites : 120 images par GIF (les images en trop sont sautées, la durée totale est conservée), 80 ms minimum entre deux images, WebP / APNG non animés.

## Ouvrir un profil
Ancien plugin « Profile Switcher » (`com.toi.profileswitcher`), maintenant intégré (action « Ouvrir un profil » dans la catégorie MMSdock). Désinstalle l'ancien plugin
pour éviter un doublon et repose l'action (son identifiant a changé ; le réglage `profile` garde le même nom). Saisis le nom EXACT du profil OpenDeck : la touche l'affiche
et un appui bascule vers ce profil (alerte si aucun nom, ou si aucun appareil n'est connecté). Plus de page cachée ni de connexion en plus.

## Contrôle audio
Ancien plugin « Contrôle Audio » (`com.user.audiocontrol`, v2.0 en Rust), maintenant intégré : désinstalle-le pour éviter un doublon, puis repose les actions
(leurs identifiants ont changé, elles portent le préfixe « Audio · » dans la liste). Windows uniquement. Douze actions : Volume +, Volume -, Mute (haut-parleurs),
Master (niveau + mute, barres animées), Mute micro, Volume fixe, Lecture / Pause, Titre en cours (défilant), Piste précédente, Piste suivante, Changer de sortie audio,
Paramètres du son. Les inspecteurs, les réglages (target, step, mode, icon, iconAlt, percent, outputs, couleurs, width, speed...) et les icônes sont ceux de l'ancien plugin.
- Cible automatique : navigateur au premier plan + extension connectée -> volume du navigateur ; autre appli qui joue du son -> cette appli ; sinon volume général.
- Maintien = répétition (x2 après 1,5 s), double appui = rampe continue (12 s maximum). Pont avec l'extension du navigateur inchangé (127.0.0.1:17653).
- Rien ne démarre (ni thread, ni port 17653) tant qu'aucune touche audio n'est posée. Pas d'envoi à l'appareil pendant la veille ; pendant un effet, les images attendent sa fin ;
  au réveil les touches sont redessinées après 0,5 s.
- Diagnostic : `opendeck-msdone-win.exe --audio-sessions > diagnostic.txt` liste les sessions audio vues par le plugin et la fenêtre au premier plan (ex-`diagnostic.bat`).

