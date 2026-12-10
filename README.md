# Edgewise

**Your screen edge lights up when a message arrives, in the colour of the app that sent it.**
Touch the light to read the message, reply, or open the app. Edgewise also adds invisible shortcut
zones along the edge of the screen.

**[⬇ Download the latest version](https://github.com/hamouzIIpseity/edgewise-releases/releases/latest)** · Android 8.0 or newer · free · *[Version française plus bas](#edgewise-en-français)*

![Four Edgewise screens: welcome, glow settings, the message panel and shortcut zones](images/screens.png)

## What it does

- **Edge glows.** Each app gets a colour and a place on the edge. WhatsApp can glow green at the
  top, Gmail red on the left. When two apps share a spot, the light splits between them.
- **Read without opening.** Touch the glow to see the message, reply, mark it as read, clear it, or
  open the conversation in a small window over what you are doing.
- **15 looks for the message bubble.** From a calm light to a comic strip, a pixel game, a little
  creature or a hand-drawn sketch. Each one moves when you touch it, swipe it away or get a second
  message.
- **Shortcut zones.** Invisible areas on the edge that react to taps, double taps, long presses and
  swipes: go back, open an app, take a screenshot, and more. When a zone has no tap action, a
  tap goes through to the app underneath. Hold a zone to let touches through for 3 seconds.
- **Live edge.** A download or a timer fills the edge, and an ongoing call keeps a small light with
  a hang-up button. The music player gets its own card.
- **Quiet when you want.** Quiet hours, Do Not Disturb, and pausing while you play a game. Rules
  can give a contact or a keyword its own colour.

![The 15 looks for the message bubble and the panel](images/looks.png)

## Privacy

Edgewise **cannot use the Internet**: it does not ask Android for that permission, so nothing can
leave your phone. There is no account, no ads and no tracking. It reads your notifications only to
show them on the edge.

## Install (about 5 minutes)

Edgewise is not on the Play Store. You install the APK file yourself.

1. **Download.** On your phone, open
   **[the latest version](https://github.com/hamouzIIpseity/edgewise-releases/releases/latest)**.
   Under **Assets**, tap `edgewise-<version>.apk`.
2. **Open the file**, from the download notification or from Files › Downloads.
3. **Allow the install.** Android asks to allow installs from this source: tap **Settings**, turn on
   **Allow from this source**, then go back.
4. **Play Protect** may warn that the app is unknown: tap **More details › Install anyway**. This is
   normal for any app from outside the Play Store.

### The install failed?

If Android says the app was not installed, even after **Install anyway**:

- **An older Edgewise is already on the phone**, for example a test version someone sent you. It was signed
  with a different key, so Android refuses to replace it (“App not installed”, “conflicts with an existing
  package”). Uninstall it first, then install again. To keep its settings, open the old app first and use
  Home › ⋮ › Export settings.
- **Play Protect blocked it.** Play Protect is wary of apps installed by hand that use the accessibility
  service, which Edgewise needs to draw on the edge. Open the Play Store app, tap your profile picture ›
  Play Protect › ⚙ and turn off **Scan apps with Play Protect**. Install Edgewise, then turn scanning back on.
- **Samsung's Auto Blocker** stops installs from outside the Galaxy Store and the Play Store. Go to Settings ›
  Security and privacy › Auto Blocker, turn it off, install, then turn it back on.
- **Xiaomi, Redmi or Poco:** let the security scan finish, then tap **Install**. If it still refuses, open the
  APK from the Files app rather than from a chat app.
- **The file came through a chat app** (WhatsApp, Messenger…). These apps sometimes rename or damage APK files.
  Download it from [the releases page](https://github.com/hamouzIIpseity/edgewise-releases/releases/latest)
  instead.

Still stuck? [Open an issue](https://github.com/hamouzIIpseity/edgewise-releases/issues/new/choose) with your phone model and the exact message.

## Set up

Open Edgewise. The **Getting started** card on the home screen walks you through each step.

- **Notification access** and the **accessibility service**: Edgewise needs them to read
  notifications and to draw on the screen edge.
- **Is the switch greyed out?** On Android 13 and newer this is normal for an app installed by
  hand. Go to Settings › Apps › Edgewise › **⋮** (top right) › **Allow restricted settings**, then
  come back and turn the switch on.
- **Set the battery to unrestricted**, or the phone may stop Edgewise after a while:
  - Samsung: Settings › Apps › Edgewise › Battery › Unrestricted.
  - Xiaomi: Settings › Apps › Edgewise. Turn Autostart on and set Battery saver to No restrictions.
  - Pixel: Settings › Apps › Edgewise › Battery › Unrestricted.
  - Other phones: Settings › Apps › Edgewise › Battery › unrestricted.

Then use **Send a test** on the home screen to get a test notification.

The app follows your phone's language: English or French.

## Update

Download the new APK from
[the latest version](https://github.com/hamouzIIpseity/edgewise-releases/releases/latest) and
install it over the old one. Your settings stay.

To be told about new versions automatically, add this page to
[Obtainium](https://obtainium.imranr.dev): `https://github.com/hamouzIIpseity/edgewise-releases`.

- **If Android refuses the update** (“conflicts with an existing package”), your copy was signed with
  another key. Export your settings first (Home › ⋮ › Export settings), uninstall, install the new APK,
  then import them.
- **After an update,** some phones turn the accessibility service off. If the glows stop, turn it
  back on from **Getting started**.

## Versions

Every version, with its APK and what changed, is on the
**[Releases page](https://github.com/hamouzIIpseity/edgewise-releases/releases)**. Each APK comes
with a `.sha256` file. To check that the download is intact, compare it with
`sha256sum edgewise-<version>.apk`.

## Something doesn't work

Go to Home › **⋮** › **Copy the diagnostic**, then [open an issue](https://github.com/hamouzIIpseity/edgewise-releases/issues/new/choose), paste the diagnostic
and say what you were doing. The diagnostic holds the phone model, the Android and Edgewise
versions and the app's log. It never contains your notifications.

## Uninstall

1. **First**, if you turned on **Hide banners**, turn it off in Edgewise or unlink the companion
   device. If you skip this, the apps that had a glow stay without banners after you uninstall, and
   you have to turn their banners back on one by one in their notification settings.
2. Then go to Settings › Apps › Edgewise › Uninstall.

---

# Edgewise en français

**Le bord de l'écran s'allume quand un message arrive, dans la couleur de l'app qui l'envoie.**
Touchez la lueur pour lire le message, y répondre ou ouvrir l'app. Edgewise ajoute aussi des zones
de raccourcis invisibles sur le bord de l'écran.

**[⬇ Télécharger la dernière version](https://github.com/hamouzIIpseity/edgewise-releases/releases/latest)** · Android 8.0 ou plus récent · gratuit

## Ce que fait Edgewise

- **Lueurs sur le bord.** Chaque app a sa couleur et sa place sur le bord : WhatsApp en vert en haut,
  Gmail en rouge à gauche… Deux apps au même endroit se partagent la lumière.
- **Lire sans ouvrir.** Touchez la lueur pour voir le message, répondre, marquer comme lu, effacer,
  ou ouvrir la conversation dans une petite fenêtre par-dessus ce que vous faites.
- **15 styles pour la bulle de message.** D'une lumière calme à la bande dessinée, au jeu en pixels,
  à une petite bestiole ou à un croquis au crayon. Chacun réagit quand on le touche, qu'on le chasse
  ou qu'un deuxième message arrive.
- **Zones de raccourcis.** Des zones invisibles sur le bord, qui réagissent au toucher, au double
  toucher, à l'appui long et au glissement : retour, ouvrir une app, capture d'écran, etc. Si une
  zone n'a pas d'action au toucher, le toucher passe à l'app en dessous. Un appui long laisse passer
  les touchers pendant 3 secondes.
- **Bord vivant.** Un téléchargement ou un minuteur remplit le bord, et un appel en cours garde une
  petite lueur avec un bouton pour raccrocher. Le lecteur de musique a sa propre carte.
- **Au calme quand vous voulez.** Heures calmes, Ne pas déranger, pause pendant les jeux. Des règles
  donnent sa couleur à un contact ou à un mot-clé.

## Vie privée

Edgewise **n'a pas accès à Internet** : il ne demande pas cette autorisation à Android, donc rien ne
peut quitter le téléphone. Il n'y a ni compte, ni pub, ni traqueur. Il lit vos notifications
seulement pour les afficher sur le bord.

## Installer (cinq minutes environ)

Edgewise ne vient pas du Play Store : on installe le fichier APK à la main.

1. **Télécharger.** Sur le téléphone, ouvrez
   **[la dernière version](https://github.com/hamouzIIpseity/edgewise-releases/releases/latest)**
   et, dans la rubrique **Assets**, touchez `edgewise-<version>.apk`.
2. **Ouvrez le fichier** depuis la notification du navigateur, ou depuis l'appli Fichiers ›
   Téléchargements.
3. **Autorisez l'installation.** Android demande d'autoriser cette source : touchez **Paramètres**,
   activez **Autoriser depuis cette source**, puis revenez.
4. **Play Protect** peut avertir d'une appli inconnue : touchez **Plus de détails › Installer quand
   même**. C'est normal pour toute appli hors Play Store.

### L'installation a échoué ?

Si Android dit que l'application n'a pas été installée, même après **Installer quand même** :

- **Une ancienne version d'Edgewise est déjà sur le téléphone**, par exemple une version de test qu'on vous a
  envoyée. Elle est signée avec une autre clé, donc Android refuse de la remplacer (« Application non
  installée », « conflit avec un paquet existant »). Désinstallez-la d'abord, puis réinstallez. Pour garder
  ses réglages, ouvrez d'abord l'ancienne appli : Accueil › ⋮ › Exporter les réglages.
- **Play Protect l'a bloquée.** Play Protect se méfie des applis installées à la main qui utilisent le service
  d'accessibilité, dont Edgewise a besoin pour dessiner sur le bord. Ouvrez le Play Store, touchez votre photo
  de profil › Play Protect › ⚙ et coupez **Analyser les applis avec Play Protect**. Installez Edgewise, puis
  réactivez l'analyse.
- **Le « Blocage automatique » de Samsung** empêche les installations hors Galaxy Store et Play Store.
  Paramètres › Sécurité et confidentialité › Blocage automatique : coupez-le, installez, puis réactivez-le.
- **Xiaomi, Redmi ou Poco :** laissez l'analyse de sécurité se terminer, puis touchez **Installer**. Si ça
  refuse encore, ouvrez l'APK depuis l'appli Fichiers plutôt que depuis une messagerie.
- **Le fichier est passé par une messagerie** (WhatsApp, Messenger…). Ces applis renomment ou abîment parfois
  les APK. Téléchargez-le plutôt depuis
  [la page des versions](https://github.com/hamouzIIpseity/edgewise-releases/releases/latest).

Toujours bloqué ? [Ouvrez un ticket](https://github.com/hamouzIIpseity/edgewise-releases/issues/new/choose) avec le modèle du téléphone et le message exact.

## Mise en route

Ouvrez Edgewise : la carte **Mise en route** de l'Accueil vous guide pas à pas.

- **Accès aux notifications** et **service d'accessibilité** : Edgewise en a besoin pour lire les
  notifications et dessiner sur le bord de l'écran.
- **Interrupteur grisé ?** C'est normal sur Android 13 et plus pour une appli installée à la main.
  Allez dans Paramètres › Applis › Edgewise › **⋮** (en haut à droite) › **Autoriser les paramètres
  restreints**, puis revenez activer l'interrupteur.
- **Batterie sans restriction**, sinon le téléphone peut couper Edgewise au bout d'un moment :
  - Samsung : Paramètres › Applis › Edgewise › Batterie › Non restreinte.
  - Xiaomi : Paramètres › Applis › Edgewise. Activez le démarrage auto et réglez l'économiseur de
    batterie sur Pas de restrictions.
  - Pixel : Paramètres › Applis › Edgewise › Batterie › Sans restriction.
  - Autres : Paramètres › Applis › Edgewise › Batterie : sans restriction.

Ensuite, **Envoyer un test** sur l’Accueil vous envoie une notification d'essai.

L'appli suit la langue du téléphone : français ou anglais.

## Mettre à jour

Téléchargez le nouvel APK depuis
[la dernière version](https://github.com/hamouzIIpseity/edgewise-releases/releases/latest) et
installez-le par-dessus l'ancien : vos réglages restent.

Pour être prévenu tout seul des nouvelles versions, ajoutez cette page dans
[Obtainium](https://obtainium.imranr.dev) : `https://github.com/hamouzIIpseity/edgewise-releases`.

- **Si Android refuse la mise à jour** (« conflit avec un paquet existant »), votre copie est signée
  avec une autre clé. Exportez d'abord vos réglages (Accueil › ⋮ › Exporter les réglages), désinstallez,
  installez le nouvel APK, puis importez-les.
- **Après une mise à jour,** certains téléphones coupent le service d'accessibilité. Si les lueurs ne
  s'allument plus, réactivez-le depuis la **Mise en route**.

## Versions

Toutes les versions, avec leur APK et la liste des nouveautés, sont sur la
**[page des versions](https://github.com/hamouzIIpseity/edgewise-releases/releases)**. Chaque APK a son
fichier `.sha256`. Pour vérifier que le téléchargement est intact, comparez-le avec
`sha256sum edgewise-<version>.apk`.

## Quelque chose ne marche pas

Accueil › **⋮** › **Copier le diagnostic**, puis [ouvrez un ticket](https://github.com/hamouzIIpseity/edgewise-releases/issues/new/choose), collez le diagnostic
et dites ce que vous faisiez. Le diagnostic contient le modèle du téléphone, les
versions d'Android et d'Edgewise et le journal de l'app, jamais le contenu de vos notifications.

## Désinstaller

1. **D'abord**, si vous avez activé **Masquer les bannières**, coupez-le dans Edgewise ou déliez
   l'appareil associé. Sinon, les apps qui avaient une lueur restent sans bannière après la
   désinstallation, et il faut les remettre une par une dans leurs réglages de notification.
2. Ensuite : Paramètres › Applis › Edgewise › Désinstaller.
