# <img src="media/autounlock.png" width="36" height="36" alt=""> AutoUnlock

<a href="https://github.com/MarcusElmett/AutoUnlock-releases/releases/latest/download/AutoUnlock.dmg"><img src="media/telecharger-metro-large.svg" width="326" height="44" alt="Télécharger AutoUnlock pour macOS"></a>

**AutoUnlock est une application macOS qui automatise les étapes nécessaires pour télécharger les morceaux mis à disposition par les artistes via Hypeddit, Droploud et GateRush.**

Collez un lien et laissez l’app s’occuper du partage de votre adresse e-mail, du suivi d’un artiste ou du repost d’un morceau sur SoundCloud, ou encore du suivi sur Spotify. Suivez la progression dans l’app et retrouvez le morceau téléchargé dans le Finder.

Vous partez d’un lien SoundCloud ? AutoUnlock repère le lien Hypeddit ou Droploud partagé sur la page du morceau et lance le téléchargement.

<table>
  <tr>
    <td valign="top">
      <img src="media/metro-demo.gif" width="520" alt="Démo Métro. Partage de l’adresse e-mail, connexion SoundCloud, connexion Spotify, téléchargement de Your Track (Club Mix) et accès au fichier dans le Finder."><br>
      Métro
    </td>
    <td valign="top">
      <img src="media/studio.webp" width="142" alt="Aperçu du thème Studio."><br>Studio<br>
      <img src="media/bauhaus.webp" width="142" alt="Aperçu du thème Bauhaus."><br>Bauhaus<br>
      <img src="media/acid.webp" width="142" alt="Aperçu du thème Acid."><br>Acid
    </td>
  </tr>
</table>

<details>
<summary>Voir les quatre thèmes en grand</summary>

**Métro**

<img src="media/metro.webp" width="520" alt="Thème Métro avec le parcours terminé et le fichier Your Track (Club Mix) enregistré.">

**Studio**

<img src="media/studio.webp" width="520" alt="Interface Studio sur fond crème, avec les étapes et le fichier enregistré.">

**Bauhaus**

<img src="media/bauhaus.webp" width="520" alt="Interface Bauhaus sur fond bleu, avec le résultat et les étapes.">

**Acid**

<img src="media/acid.webp" width="520" alt="Interface Acid sur fond vert, avec les étapes dans un panneau sombre.">

</details>

## Fonctionnalités

- Quatre thèmes visuels au choix
- Suivi des étapes en temps réel
- Historique des 20 derniers titres téléchargés
- Déplacement du fichier vers le Finder par glisser-déposer depuis l’app
- Chrome intégré avec une session séparée, pour utiliser un autre compte SoundCloud ou Spotify
- Épinglage de la fenêtre au premier plan
- Choix du dossier de téléchargement
- Notification sonore à la fin du téléchargement, désactivable

## Sous le capot

AutoUnlock est une application macOS native développée en SwiftUI. Son moteur Python pilote une copie dédiée de Chrome via Selenium, avec un profil séparé de votre navigateur habituel. Les mises à jour sont proposées dans l’app via Sparkle.
