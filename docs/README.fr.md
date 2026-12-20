# RSSrd

[English](../README.md) · [Deutsch](README.de.md) · [Español](README.es.md) · **Français** · [Italiano](README.it.md) · [Português](README.pt.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [فارسی](README.fa.md) · [עברית](README.he.md) · [हिन्दी](README.hi.md) · [Bahasa Indonesia](README.id.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

**RSSrd 1.0.1** est un lecteur d’actualités et un centre d’information tout-en-un. Regroupez vos abonnements dans un flux unique, téléchargez des articles avec leurs images et lisez-les hors connexion. RSSrd ne nécessite ni compte ni serveur auto-hébergé.

## Démarrage rapide

1. Ouvrez le menu latéral et sélectionnez **Sources → + Ajouter une source**.
2. Sélectionnez le type de source :
    1. RSS, Atom et JSON Feed, avec détection automatique
    2. JSON Feed
    3. Site web sans RSS
    4. Surveillance des modifications de page
    5. Google News
3. Saisissez l’adresse du site web, du flux ou du canal. Vous pouvez indiquer un nom et un dossier.
4. Choisissez de télécharger ou non le texte intégral des articles, les images et les traductions. Enregistrez l’abonnement.
5. Revenez au flux et appuyez sur le bouton d’actualisation. L’onglet **Tous** affiche les articles de toutes les sources activées. Appuyez sur l’icône d’une source pour ouvrir son flux individuel.

Pour transférer des abonnements depuis un autre lecteur, importez un fichier OPML dans la section **Sources**.

## Sources

| Type | Exemple | Contenu disponible |
| --- | --- | --- |
| RSS et Atom | URL du flux ou du site web | Actualités, billets de blog et liens vers les articles originaux |
| JSON Feed | `https://www.jsonfeed.org/feed.json` | Publications aux formats JSON Feed 1 et 1.1 |
| Telegram | `@telegram` ou `https://t.me/s/telegram` | Texte et première image disponible dans l’aperçu public du canal |
| Site web sans RSS | `https://www.python.org/blogs/` | Nouveaux articles détectés via les liens de la page |
| Modifications de page | URL de la page et sélecteur CSS facultatif | Instantanés de texte avec liens cliquables |
| Google News | `exploration spatiale` ou URL d’un flux Google News | Titres, descriptions et liens par sujet ou région |

### Sites web sans RSS ou surveillance des modifications de page

Choisissez **Site web sans RSS** si une page contient régulièrement des liens vers de nouveaux articles. Par exemple, le sélecteur `.news a` limite la recherche aux liens situés dans un élément de classe `news`.

Choisissez **Modifications de page** si vous souhaitez suivre les modifications à une même URL. Lors de la première vérification, RSSrd enregistre la version initiale. Lors des vérifications suivantes, vous recevez une nouvelle carte si le texte ou l’URL d’un lien change. La version précédente reste disponible jusqu’au nettoyage. Appuyez sur un lien dans un instantané pour l’ouvrir dans votre navigateur par défaut.

Pour suivre le prix d’un produit, vous pouvez spécifier `#price` ou `.product .price` si le site web utilise ce balisage. Pour recevoir des alertes, activez les notifications dans les paramètres de la source et accordez l’autorisation de notification dans Android.

## Captures d’écran

| Vue standard | Vue compacte |
| --- | --- |
| <img src="../images/rssrd.webp" width="270" alt="Vue standard RSSrd"> | <img src="../images/rssrd_02.webp" width="270" alt="Vue compacte RSSrd"> |

| Vue étendue | Paramètres de thème et de langue |
| --- | --- |
| <img src="../images/rssrd_03.webp" width="270" alt="Vue étendue RSSrd"> | <img src="../images/rssrd_04.webp" width="270" alt="Paramètres de thème et de langue RSSrd"> |

| Thème clair |  |
| --- | --- |
| <img src="../images/rssrd_05.webp" width="270" alt="Thème clair RSSrd"> |  |

## Fonctionnalités

### Flux et lecture

- Passez d’une source à l’autre à l’aide des icônes avec compteurs d’articles non lus.
- Classez vos abonnements dans des dossiers, recherchez des articles et triez-les du plus récent au plus ancien ou inversement.
- Configurez des filtres par mots-clés et excluez les articles en double.
- Balayez l’écran pour passer d’un article à l’autre. Lorsque vous rouvrez un article, reprenez la lecture à la position enregistrée.
- Personnalisez la taille de police, l’alignement du texte, le thème et la couleur d’accentuation. L’interface prend en charge 21 langues (anglais, allemand, espagnol, français, italien, portugais, néerlandais, polonais, ukrainien, turc, arabe, russe, persan, hébreu, hindi, indonésien, japonais, coréen, thaï, vietnamien et chinois) et 22 variantes de localisation, dont le chinois simplifié et traditionnel.
- Utilisez les favoris et l’historique de lecture et ouvrez les articles originaux dans votre navigateur.

### Lecture hors connexion

Activez le téléchargement du texte intégral et des images avant d’actualiser le flux. Une fois les téléchargements terminés, vous pouvez lire le contenu enregistré hors connexion. La quantité de texte disponible dépend de ce que l’éditeur rend accessible aux visiteurs du site web.

Pour enregistrer un article individuel sans vous abonner à une source, ouvrez-le dans votre navigateur et sélectionnez **Partager → RSSrd**. Retrouvez le contenu enregistré dans la section **Articles individuels**.

### Traduction

Dans **Paramètres → Traduction**, sélectionnez la langue cible et le moment où la traduction doit commencer. Trois modes sont disponibles : à la demande, à l’ouverture et au téléchargement. Vous pouvez choisir un mode de traduction distinct pour chaque abonnement.

RSSrd utilise Google ML Kit pour détecter la langue et traduire sur l’appareil. Par défaut, il télécharge les modèles linguistiques pour la première fois via le Wi-Fi. La traduction est ensuite disponible hors connexion. Vous pouvez revenir à l’original ou afficher les deux versions. Dans la section **Stockage**, vous pouvez supprimer séparément les traductions enregistrées et les modèles linguistiques téléchargés.

### Mises à jour et notifications

- Actualisez le flux manuellement, selon un planning, à intervalles réguliers ou à l’ouverture de l’application si l’intervalle défini s’est écoulé.
- Choisissez le Wi-Fi, les données mobiles ou les deux types de connexion pour les mises à jour en arrière-plan.
- Activez les notifications uniquement pour les abonnements nécessaires.
- Si une source ne s’actualise pas, votre fournisseur d’accès à Internet peut avoir imposé des restrictions.

## Données et sauvegardes

RSSrd stocke votre bibliothèque localement. Lors de l’actualisation, l’application se connecte aux sites web et aux serveurs d’images sélectionnés. Le téléchargement des modèles linguistiques nécessite l’accès aux services Google.

| Éléments à sauvegarder | Où les trouver |
| --- | --- |
| Abonnements et dossiers au format OPML | Sources |
| Paramètres de l’application | Paramètres → Sauvegarde des paramètres |
| Articles, abonnements, favoris et historique de lecture | Stockage → Exporter le contenu |
| Sauvegarde quotidienne | Paramètres → Sauvegarde quotidienne |

Avant de réinstaller l’application, exportez vos paramètres et votre contenu vers un dossier extérieur à l’application. L’importation remplace les données existantes correspondantes. OPML convient au transfert des abonnements, mais ne contient pas les articles eux-mêmes. Vous devrez télécharger à nouveau les modèles linguistiques.

Dans **Stockage**, vous pouvez vérifier l’espace occupé par le contenu lu et non lu, définir les durées de conservation et voir quels articles peuvent être nettoyés.

## Limitations

- Les canaux Telegram doivent être publics. Les canaux privés et la connexion à un compte ne sont pas pris en charge.
- Pour les sites web sans RSS et la surveillance des modifications de page, RSSrd traite le HTML renvoyé par le serveur. Le contenu qui apparaît uniquement après l’exécution de JavaScript peut être indisponible.
- La surveillance des modifications de page prend en charge les sélecteurs CSS simples. Les compteurs, les horloges et les blocs publicitaires peuvent déclencher des mises à jour inutiles. Limitez la zone surveillée à l’élément pertinent.
- RSSrd récupère jusqu’à 60 entrées d’un même flux par requête.

## Vérification de l’APK

Le 20 décembre 2026, aucun des 67 moteurs n’a signalé le fichier comme malveillant (0/67).

- [VirusTotal – 0/67](https://www.virustotal.com/gui/file/d28fbe5f337a09344f691375c60fd35eb85ad56f6d7cfbfdce0d92d411b15c3a?nocache=1)
- APK : `RSSrd v1.0.1.apk` · 71 053 011 octets
- SHA-256: `d28fbe5f337a09344f691375c60fd35eb85ad56f6d7cfbfdce0d92d411b15c3a`


## Nouveautés

[Versions GitHub](https://github.com/ipbatman/RSSrd/releases) · [Signaler un bug](https://github.com/ipbatman/RSSrd/issues) · [❤️ Soutenir le projet](https://boosty.to/ipbatman/donate)
