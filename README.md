![Eskalad](logo.png)

![PullRequest Welcome](https://img.shields.io/badge/PR-welcome-brightgreen.svg?style=flat-square)
[![Twitter Follow](https://img.shields.io/twitter/follow/raccourciagency.svg?label=Twitter&style=social)](https://twitter.com/raccourciagency)

---

## :fire: Datalayer "Globals"

Sur chaque page d'un site Woody, un événements nommé "globals" défini un contexte global à la page. Cet événement étant le 1er envoyé dans le DataLayer, les données envoyées seront ensuite accessibles dans tous les événements suivants. Voici les données pouvant être envoyées dans "globals".

```javascript
{
    "event": "globals",
    "data": {
        "lang" => "fr", // Valeurs possibles : fr, en, de, it, es, nl ...
        "season" => null, // Valeurs possibles : hiver, ete ...
        "area" => null, // Valeurs possibles : main, groupes, pros ...
        "page" => {
            "id_page" => 1234, // Correspond à l"ID du post WP
            "name" => "Mon titre de page",
            "page_type" => "front_page", // Valeurs possibles : front_page, basic_page, playlist_tourism ...
            "tags" => { // Correspond à des tags mis sur le post WP (toujours dans la langue par défaut du site)
                "places" => ["Vannes", "Morbihan"],
                "seasons" => ["Hiver"],
                "themes" => ["Randos", "Culture"],
                "targets" => ["Famille", "Sénior"]
            },
            "flat_tags" => { // Slugs des termes (langue par défaut) séparés par "|" par taxonomie
                "places" => "vannes|morbihan",
                "seasons" => "hiver",
                "themes" => "randos|culture",
                "targets" => "famille|senior"
            },
            "flat_tags_ids" => { // Identifiants des termes (langue par défaut) séparés par "|" par taxonomie
                "places" => "12|34",
                "seasons" => "5",
                "themes" => "7|8",
                "targets" => "56|89",
            }
        },
        "playlist" => {
            "id_playlist" => null, // Identifiant de la playlist Hawwwai (null actuellement)
            "id_playlist_conf" => 6789, // Identifiant de la conf Hawwwai
            "pagination" => 1 // Correspond à la page de la playlist
        },
         "sheet" => {
            "id_sheet" => 2008022, // Identifiant Hawwwai de la fiche
            "id_sit" => "PREFIX-RESWS0560001260", // Identifiant SIT source de la fiche (Apidae, Tourinsoft ...)
            "id_reservation" => 1, // Identifiant de réservation (Regiondo, Elloha, OpenSystem, MSEM ...)
            "name" => "Restaurant \"La Terrasse\" - La Rochelle", // Nom de la fiche
            "type" => "Restauration", // Bordereau de la fiche (Restauration, Hôtellerie ...)
            "bordereau" => "RES", // Bordereau de la fiche (RES, HOT, HLO, HPA, VIL, DEG, PCU, PNA ...)
            "city" => "La Rochelle" // Ville de la fiche
        },
        "product" => { // Uniquement sur les pages d'un produit YouBook
            "name" => "Evasion en Loire", // Nom du produit YouBook (dans la langue de la page)
            "id_product" => "addock:d0JmdVhzOGhXdTBoNFA3ZGYybkY6UFJPRFVDVDoyMTcyOA", // Identifiant YouBook du produit
            "provider" => "addock", // Source (fournisseur) du produit YouBook
            "tags" => { // Taxonomies du produit YouBook (nom YouBook, non traduit). Une taxonomie sans terme n'est pas envoyée ; sans aucun terme, tags, flat_tags et flat_tags_ids sont absents
                "themes" => ["Loire et nature", "En famille"],
                "types" => ["Croisières"],
                "places" => ["Saumur"],
                "targets" => ["Famille"] // Correspond aux "publics" (audiences) YouBook
            },
            "flat_tags" => { // Slugs des termes séparés par "|" par taxonomie
                "themes" => "loire-et-nature|en-famille",
                "types" => "croisieres",
                "places" => "saumur",
                "targets" => "famille"
            },
            "flat_tags_ids" => { // Identifiants YouBook (UUID) des termes séparés par "|" par taxonomie
                "themes" => "e2ac50cb-ea45-4520-b85b-d910f8000f84|4bb580b7-a03a-4d0d-ae41-72db60d96946",
                "types" => "66949aaa-3b4a-473c-8593-336b506fd79f",
                "places" => "56cd4394-3795-4c90-9263-f53dae5ea9d2",
                "targets" => "…"
            }
        }
    }
}
```

#### :speech_balloon: À propos des tags

- Les taxonomies remontées sont `places`, `seasons`, `themes`, `targets` (extensible via le filtre `woody_datalayer_tags`), auxquelles s'ajoutent les autres taxonomies publiques rattachées au type de contenu de la page. `page_type` et `youbook_types` ne sont jamais remontés.
- Une taxonomie sans terme n'est pas envoyée ; sans aucun tag, `tags`, `flat_tags` et `flat_tags_ids` valent `null`.
- Les termes sont toujours envoyés dans la langue par défaut du site (traduction Polylang, avec repli sur le terme d'origine si elle n'existe pas).
- Dans `tags`, les termes enfants sont regroupés sous le slug de leur parent ; `flat_tags` (slugs) et `flat_tags_ids` (identifiants) contiennent tous les termes d'une taxonomie, enfants compris, aplatis dans une même chaîne.

#### :speech_balloon: À propos du bloc "product" (YouBook)

- Il est ajouté par l'addon `woody-addon-youbook` (filtre `woody_gtm_datalayer`) sur les pages d'un produit YouBook uniquement, en complément de `page`.
- Les taxonomies remontées sont `themes`, `types`, `places` et `targets` (les « publics » / `audiences` de YouBook, renommés `targets` pour correspondre aux tags des pages), avec le même format que `page` (`tags`, `flat_tags`, `flat_tags_ids`).
- Les termes sont lus dans les données du produit YouBook et non dans les termes WordPress. Les noms ne sont donc pas traduits, les slugs sont générés à partir du nom (les termes enfants ne sont pas regroupés sous leur parent), et `flat_tags_ids` contient les identifiants YouBook (UUID) et non des `term_id` WordPress.

#### :warning: Limite de 100 caractères sur GA4

Une définition personnalisée GA4 est limitée à 100 caractères. Les valeurs de `flat_tags` (et de `flat_tags_ids`) étant des chaînes concaténées, elles peuvent donc être tronquées par GA4 lorsqu'une taxonomie contient beaucoup de termes.

## :fire: Evénements

Par défaut, des zones de clics sont déjà analysées par un plan de marquage générique à tous les sites Woody.
A chaque zone de clic, nous envoyons à GTM un lot de donnée en fonction avec un pré-formatage pour chaque outil de mesure (GA3, GA4, Matomo, ATInternet). Si l'outil d'analyse n'est pas présent sur le site, la donnée formatée n'est pas envoyée.

Voici à quoi ressemble un événement envoyé à GTM depuis un site Woody :

```javascript
{
    "event": "woody_click_xxxxxx",
    "ga": {
        "enable": true,
        "category": "{Catégorie}", // Exemple: FR|PAGE|Mon titre de page|1234
        "action": "{Nom}", // Exemple : Partager réseaux sociaux
        "label": "{Valeur}", // Exemple : twitter
        "non_interaction": false
    },
    "ga4": {
        "enable": true,
        "name": "{Nom}",
        "label": "{Valeur}",
    },
    "matomo": {
        "enable": true,
        "category": "{Catégorie}",
        "action": "{Nom}",
        "name": "{Valeur}",
    },
    "at": {
        "enable": true,
        "name": "{Nom} - {Valeur}",
        "type": "action", // Valeurs possibles : action, navigation, download, exit
        "chapter1": "Chapitre 1",
        "chapter2": "Chapitre 2",
        "chapter3": "Chapitre 3",
    }
}
```

#### :speech_balloon: Liste des évenements Woody "Générique"

event | Nom | Valeur
-------------------------- | --- | ------
woody_page_click_social_network | Partager réseaux sociaux | twitter, facebook, pinterest, linkedin, whatsapp, mail
woody_page_click_add_favorites | Ajout aux favoris | ```Langue + type de page + titre + identifiant```
woody_page_click_favorites_cart | Accéder à la page "mes favoris" |
woody_page_click_favorites_print_export | Clic sur "Imprimer/Exporter mes favoris" |
woody_page_click_submit_form | Soumission du formulaire Nurtik | ```Identifiant du formulaire Nurtik```
woody_page_click_submenu_link_desktop | Menu principal (desktop) | ```Texte du bouton + URL du lien```
woody_page_click_submenu_link_mobile | Menu principal (mobile) | ```Texte du bouton + URL du lien```
woody_page_click_search | Accès au moteur de recherche |
woody_page_click_recherche | Recherche (desktop / mobile) | ```Terme recherché```
woody_page_click_recherche_ia | Recherche IA (desktop / mobile) | ```Terme recherché```
woody_page_click_lang_switcher | Accès au sélecteur de langue |
woody_page_click_tel_link | Clic lien téléphone (contenu éditorial, hors fiches SIT) | ```Numéro de téléphone```
woody_page_click_mailto_link | Clic lien e-mail (contenu éditorial, hors fiches SIT) | ```Domaine de l'adresse e-mail```
woody_page_click_diaporama | Texte du bouton du diaporama |
woody_page_click_content_list_filter | Nom du filtre (liste de contenus) | ```Valeur du filtre```
woody_page_bookform_search | Recherche moteur de réservation |
woody_page_click_webcam | Nom de la webcam |
woody_page_{événement saisi} | Nom saisi en back-office | ```Texte et URL du lien```

- `woody_page_click_recherche`, `woody_page_click_recherche_ia` : sur une fiche SIT, le préfixe devient `hawwwai_sheet_` (`hawwwai_sheet_click_recherche`).
- `woody_page_{événement saisi}` : boutons, cartes, filtres et blocs pour lesquels le contributeur a renseigné un événement d'analytics en back-office.
- Les liens sortants et les téléchargements de fichiers ne sont pas envoyés à GA4 : ils sont suivis nativement par les mesures améliorées GA4 (événements `click` et `file_download`). Eskalad ne les remonte qu'à Matomo et AT Internet (`woody_page_click_external_link`, `woody_page_click_file_link`).

#### :speech_balloon: Liste des évenements Woody "Publicités"

event | Nom | Valeur
-------------------------- | --- | ------
woody_page_show_claim | Vue sur bloc de publicité | ```Titre et lien de publicité```
woody_page_click_claim | Clic sur bloc de publicité | ```Titre et lien de publicité```

#### :speech_balloon: Liste des évenements Woody "Bons plans"

event | Nom | Valeur
-------------------------- | --- | ------
woody_page_click_deal_action | Clic d'ajout au pass | ```Identifiant et titre du Pass```
woody_page_click_deals_cart | Accès au panier Bons plans | ```Url de la page panier```
woody_page_click_printable_deals | Impression de Bons plans | ```Identifiants des pass imprimés```

#### :speech_balloon: Liste des évenements Woody "Access Config"

event | Nom
-------------------------- | ---
woody_page_accessconfig_open | Ouverture du module Access Config
woody_page_accessconfig_default_contrast | Access Config : Application du contrast par défaut
woody_page_accessconfig_gray_contrast | Access Config : Application du niveau de gris
woody_page_accessconfig_high_contrast | Access Config : Renforcement des contrastes
woody_page_accessconfig_inv_contrast | Access Config : Inversion des contrastes
woody_page_accessconfig_default_font | Access Config : Application de la police par défaut
woody_page_accessconfig_dys_font | Access Config : Application de la police adaptée à la dyslexie
woody_page_accessconfig_default_spacing | Access Config : Application de l'interlignage par défaut
woody_page_accessconfig_dys_spacing | Access Config : Augmentation de l'interlignage
woody_page_accessconfig_default_justification | Access Config : Application de la justification par défaut
woody_page_accessconfig_cancel_justification | Access Config : Application de la justification par défaut
woody_page_accessconfig_default_img | Access Config : Affichage des images par défaut
woody_page_accessconfig_text_img | Access Config : Remplacement des images par du texte
woody_page_accessconfig_default_animations | Access Config : Activation des animations
woody_page_accessconfig_stop_animations | Access Config : Arrêt des animations
woody_page_accessconfig_default_links | Access Config : Affichage des liens par défaut
woody_page_accessconfig_improve_links | Access Config : Mise en évidence des liens
woody_page_accessconfig_default_fontsize | Access Config : Application de la taille de police par défaut
woody_page_accessconfig_fontsize_125 | Access Config : Agrandissement de la police x1,25
woody_page_accessconfig_fontsize_150 | Access Config : Agrandissement de la police x1,5
woody_page_accessconfig_fontsize_200 | Access Config : Agrandissement de la police x2

Ces événements gardent toujours le préfixe `woody_page_`, y compris sur une fiche SIT (jamais `hawwwai_sheet_`). Un choix d'option n'est remonté qu'une fois, quand il change.

#### :speech_balloon: Liste des évenements Hawwwai "Fiche"

event | Nom | Valeur
-------------------------- | --- | ------
hawwwai_sheet_booking | Clic bouton réserver | ```URL de réservation```
hawwwai_sheet_website | Clic site internet du prestataire | ```Type de contact + URL du site```
hawwwai_sheet_reveal_phone | Clic numéro de téléphone (bouton "Afficher le numéro", ou lien direct si les numéros ne sont pas masqués) | ```Type de contact + numéro de téléphone```
hawwwai_sheet_call_phone | Appel numéro de téléphone (clic sur le numéro une fois affiché, numéros masqués uniquement) | ```Type de contact + numéro de téléphone```
hawwwai_sheet_contact_form_opened | Formulaire de contact (ouvert) | ```Type de contact + nom```
hawwwai_sheet_contact_form_sent | Formulaire de contact (envoyé) | ```Type de contact + nom```
hawwwai_sheet_social_network | Clic réseaux sociaux | Page Facebook, Page X, Page Instagram, Page Pinterest, Page GoogleMyBusiness, Page Linkedin, Page Tiktok, Page Youtube, Page Tripadvisor
hawwwai_sheet_get_there_links | Clic lien M'y rendre |
hawwwai_sheet_get_there_service | Clic service M'y rendre | ```Service choisi (Google Maps, Waze…)```
hawwwai_sheet_get_there_sncf | Clic lien J'y vais en train |
hawwwai_sheet_download_pdf | Clic téléchargement PDF | ```Nom du fichier```
hawwwai_sheet_download_trace | Clic téléchargement tracé (GPX/KML) | ```Nom du fichier```
hawwwai_sheet_show_full_description | Clic bouton Lire la suite |
hawwwai_sheet_more_pictures_gallery | Clic Plus de photos (galerie) |
hawwwai_sheet_more_pictures_poster | Clic Plus de photos (poster) |
hawwwai_sheet_show_all_equipments | Clic bouton Afficher toutes les prestations |
hawwwai_sheet_show_all_accessibility_services | Clic bouton Afficher toutes les prestations (accessibilité) |
hawwwai_sheet_fairguest_mark | Clic note FairGuest | ```Note FairGuest```
hawwwai_sheet_greencast_mark | Clic score Greencast | ```Score Greencast```
hawwwai_sheet_issue_form_opened | Formulaire de signalement (ouvert) |
hawwwai_sheet_issue_form_sent | Formulaire de signalement (envoyé) |

Sur une page éditoriale, les blocs qui intègrent une fiche (bloc contact prestataire, résumé de fiche) poussent les mêmes événements avec le préfixe `woody_page_` (ex. `woody_page_reveal_phone`, `woody_page_website`).

#### :speech_balloon: Liste des évenements Hawwwai "Playlist"

event | Nom | Valeur
-------------------------- | --- | ------
hawwwai_playlist_sheet_booking | Clic bouton "réserver" de la fiche | ```Nom de la fiche + Identifiant de fiche```
hawwwai_playlist_sheet_click | Clic sur la fiche | ```Nom de la fiche + Identifiant de fiche```
hawwwai_sheet_reveal_phone | Affichage numéro de téléphone (clic bouton "Appeler" de la fiche, ouvre la modale) | ```Type de contact + numéro de téléphone```
hawwwai_sheet_copy_phone | Copie numéro de téléphone (bouton "Copier le numéro" de la modale) | ```Type de contact + numéro de téléphone```
hawwwai_sheet_call_phone | Appel numéro de téléphone (bouton "Appeler" de la modale) | ```Type de contact + numéro de téléphone```
hawwwai_playlist_filter_click | Clic sur un filtre | ```Nom de la facette + Valeur sélectionnée```
hawwwai_playlist_pagination_click | Clic sur la pagination | ```Numéro de la page```

Les événements téléphone gardent le préfixe `hawwwai_sheet_`, comme sur une fiche SIT. `hawwwai_sheet_copy_phone` n'est émis que par la playlist.

:warning: `hawwwai_playlist_pagination_click` n'est plus émis depuis le passage aux listings v2 : sa remise en place est prévue.

#### :warning: "Catégorie" n'est plus utilisée sur GA4 mais encore sur Matomo ou GA3

Type | Catégorie
---- | ---------
Page du site | Langue&#x7c;PAGE&#x7c;Titre de la page&#x7c;Identifiant Page
Playlist Tourisme | Langue&#x7c;PLAYLIST&#x7c;Nom de la playlist&#x7c;Identifiant de la playlist
Fiche Tourisme | Langue&#x7c;FICHE&#x7c;Bordereau&#x7c;Nom&#x7c;Identifiant Fiche&#x7c;Identifiant SIT

## :mag_right: Moteur de recherche

Un événement spécifique est envoyé lorsque que le moteur de recherche interne au site est utilisé

```javascript
{
    "event": "view_search_results",
    "search_term": "Mots recherchés"
}
```

---

## :metal: Contributors

Thank you to all the people who have already contributed to Eskalad !

For future contributors, please read our [Contributor Covenant Code of Conduct](CODE_OF_CONDUCT.md)
