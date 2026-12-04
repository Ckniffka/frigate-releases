# Frigate — Windows et Android

Clients Windows et Android pour accéder à votre serveur Frigate NVR.

Ce dépôt public rassemble les versions compilées, les téléchargements et les notes de version. Le code source reste privé et n’est pas publié dans ce dépôt.

## Téléchargements

Retrouvez les versions disponibles dans la rubrique **[Releases](https://github.com/Ckniffka/frigate-releases/releases)**.

| Plateforme | Application | Fichier à télécharger |
| --- | --- | --- |
| Windows | Frigate Desktop | Installateur `Frigate-Desktop-…-Setup.exe` ou archive portable `.zip`, selon les fichiers proposés |
| Android | Frigate Mobile | Fichier `.apk` signé |

Chaque release précise la plateforme concernée, la version, les nouveautés et les fichiers disponibles. Windows et Android peuvent évoluer à des rythmes différents : choisissez une release correspondant à votre appareil.

## Installation sur Windows

1. Ouvrez la rubrique [Releases](https://github.com/Ckniffka/frigate-releases/releases) et choisissez une version Windows.
2. Téléchargez puis exécutez le fichier `Setup.exe` pour installer Frigate Desktop.
3. Si une archive portable est proposée, extrayez-la dans un dossier avant de lancer l'application.
4. Configurez la connexion à votre serveur Frigate NVR dans l'application.

## Installation sur Android

1. Ouvrez la rubrique [Releases](https://github.com/Ckniffka/frigate-releases/releases) depuis votre appareil Android et choisissez une version Android.
2. Téléchargez le fichier `.apk`.
3. Si Android le demande, autorisez l'installation depuis l'application utilisée pour ouvrir l'APK, puis confirmez l'installation.
4. Configurez la connexion à votre serveur Frigate NVR dans l'application.

Pour mettre à jour une installation existante, installez la nouvelle version par-dessus l'ancienne. Évitez de désinstaller l'application si vous souhaitez conserver ses données locales.

## Mises à jour

Les mises à jour intégrées sont disponibles à partir de **Windows 0.5.1** et **Android 0.5.6-preview**.

Installez une première fois l’une de ces versions (ou une version plus récente) depuis les releases pour activer ce mécanisme. Les versions antérieures doivent être mises à jour manuellement.

- L’application vérifie les mises à jour au démarrage, puis toutes les quatre heures tant qu’elle reste ouverte. Une recherche manuelle est disponible dans les préférences.
- Lorsqu’une version est disponible, vous pouvez la télécharger, puis lancer son installation. Le manifeste signé et l’empreinte du fichier sont contrôlés avant l’installation.
- **Windows** : l’application se ferme et ouvre l’installateur. Depuis une version portable, cette opération installe la version Windows classique ; elle ne remplace pas automatiquement le dossier portable.
- **Android** : le système demande la confirmation d’installation. Il peut aussi demander d’autoriser Frigate Mobile à installer ses mises à jour.

Windows et Android utilisent des canaux distincts. Les APK Android sont toujours proposés en préversion.

## Prérequis

Un serveur **Frigate NVR** accessible depuis votre appareil est nécessaire. Ces applications sont des clients et ne remplacent pas le serveur Frigate.

## Signaler un problème

Vous pouvez ouvrir un ticket dans la rubrique **[Issues](https://github.com/Ckniffka/frigate-releases/issues)** en précisant :

- la plateforme utilisée : Windows ou Android ;
- la version de l'application et du système ;
- les étapes permettant de reproduire le problème ;
- le résultat attendu et le résultat constaté.

Retirez les mots de passe, jetons et autres informations sensibles des captures d'écran et des journaux avant de les publier.
