<!-- made from README.md's install steps, sha1 98568beb44b7 -->
> [!NOTE]
> Cette page résume en français les instructions d'installation du README anglais. Elle a été traduite par une IA et n'a pas
> été vérifiée par un francophone. Pour les détails, voir le [README anglais](https://github.com/alexkozler/Gen5W-EQ-Engine#install);
> en cas de différence, c'est lui qui fait foi.

## Avant de commencer

- EQ Engine ne fonctionne que sur les unités centrales Gen5W **sous Android**, celles sur lesquelles NEMESIS peut être
  installé. Les unités sous Linux (ccOS) ne peuvent pas l'utiliser.
- **NEMESIS** doit être installé sur l'unité centrale (voir son [README](https://github.com/xwtk/hmg_nemesis#readme)). EQ Engine
  n'a besoin de rien d'autre.
- Téléchargez `eqengine-stick-<version>.zip` et `eqengine-rescue-stick-<version>.zip` (la même version) dans les
  [Releases](https://github.com/alexkozler/Gen5W-EQ-Engine/releases/latest). Le fichier `eqengine-<version>.zip` est destiné au
  NEMESIS Package Store : copié seul sur une clé, il ne fait rien.
- Deux clés USB vides, formatées en exFAT ou FAT32.
- Faites tout cela **véhicule stationné**, jamais en marche arrière : quand l'unité centrale redémarre, le service de la caméra de
  recul redémarre aussi.

## Installation

1. **Commencez par la clé de secours.** Décompressez `eqengine-rescue-stick-<version>.zip` à la racine d'une clé USB et gardez-la
   dans la boîte à gants, non branchée. Elle désactive EQ Engine même quand Android ne démarre pas.
2. **Préparez la clé d'installation.** Décompressez `eqengine-stick-<version>.zip` à la racine de l'autre clé. `NEMESIS.data` doit
   être à la racine de la clé, pas dans un dossier.
3. Véhicule en marche et Android démarré, branchez la clé d'installation sur le port USB de l'unité centrale.
4. Confirmez l'installation quand NEMESIS le demande, et laissez la clé branchée jusqu'à la fin. NEMESIS 1.16 affiche alors
   « Operation completed successfully »; à partir de NEMESIS 1.17, Package Manager s'ouvre et affiche EQ Engine sous Installed.
5. Retirez la clé et **redémarrez l'unité centrale**. À partir de NEMESIS 1.17, NEMESIS Manager propose le redémarrage une fois
   l'installation terminée : « Restart Now » pour redémarrer tout de suite, « Later » pour le faire vous-même plus tard. Sans réponse,
   l'unité redémarre d'elle-même à la fin du compte à rebours (15 s) : restez stationné. Avec NEMESIS 1.16, ou après « Later »,
   coupez le contact, puis remettez-le. Si la clé est encore branchée après le redémarrage, NEMESIS demande
   « Updating EQ Engine requires reinstalling » : cette fois, répondez No.
6. Ouvrez EQ Engine avec NEMESIS Manager > My Packages > EQ Engine > Launch. Mettez de la musique : sur la page **État**, la tuile
   **Sortie** doit indiquer « 48 kHz, sans conversion » avec Android Auto, ou « CarPlay, 44,1 kHz » (ou 48 kHz) avec CarPlay. La
   langue de l'app se change dans **Réglages > Langue**.

## Mise à jour

Installez la nouvelle version de la même façon. Quand NEMESIS demande « Updating EQ Engine requires reinstalling », répondez Yes,
attendez la fin, puis **redémarrez l'unité centrale** comme à l'étape 5. Les réglages, Perso 1 à 4 et la langue sont conservés.

## Désactiver et désinstaller

- **Désactiver :** **Réglages > EQ Engine**. Le son est entièrement d'origine à partir du prochain démarrage. Pour CarPlay seulement :
  **Réglages > EQ sur CarPlay**.
- **Désinstaller :** NEMESIS Manager > My Packages > EQ Engine > Uninstall, puis redémarrez l'unité centrale. Les réglages et Perso 1
  à 4 sont effacés. Vous pouvez d'abord copier Perso 1 à 4 sur une clé avec **Courbes USB > Copier sur la clé**, sur la page de
  l'égaliseur.
- **Si vous ne pouvez ouvrir ni l'app ni NEMESIS Manager :** branchez la clé de secours (Android démarré : répondez Yes; Android ne
  démarre pas : branchez-la simplement), puis redémarrez l'unité centrale.

En cas de problème : [Troubleshooting](https://github.com/alexkozler/Gen5W-EQ-Engine/wiki/Troubleshooting) (en anglais).
