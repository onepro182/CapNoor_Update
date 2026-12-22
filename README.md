# CapNoor Update

Un seul petit programme sur le PC : il regarde les canaux de mise a jour des applications CapNoor,
telecharge uniquement le paquet de code (2 a 5 Mo, jamais les 140 Mo), l'installe et relance
l'application.

## Ce qu'il fait

- Il connait la liste des applications et leur canal public :
  - **Ping AI** : `onepro182/PingAI_Update` (paquet `noyau-<version>.zip`)
  - **ECO Electronica** : `onepro182/ECO_Update` (paquet `ECO-codigo-<version>.zip`)
- Il lit `version.json` et les releases, prend la version la plus recente et verifie l'empreinte
  sha256 du paquet avant de toucher a quoi que ce soit.
- Il demande a l'application de se fermer, pose les fichiers, relit la version installee et
  relance. En cas de probleme, il remet les anciens fichiers en place.
- Un ecran : chaque application, version installee, version disponible, etat, et un bouton
  **Mettre a jour tout**.
- Tout ce qu'il fait est ecrit dans `%APPDATA%\CapNoor Update\journal.log`, sans rien enjoliver :
  quand il n'y a rien de nouveau, il le dit ; quand une empreinte ne correspond pas, il le dit.

## Installation

1. Telecharger `CapNoor-Update-0.1.0-win-x64.zip` et le dezipper ou on veut (Bureau, cle USB).
2. Double-clic sur `CapNoor Update 0.1.0.exe`. Rien ne s'installe.
3. La premiere fois, indiquer le dossier de chaque application (bouton **Choisir le dossier...**)
   si la recherche automatique ne le trouve pas.

Windows peut afficher "Windows a protege votre PC" : le programme n'est pas signe. Plus
d'informations, puis Executer quand meme.

Developpe par CapNoor.
