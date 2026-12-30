# MinStock

Application web de gestion de stock pour un entrepôt, utilisable sur ordinateur et smartphone, y compris avec une connexion Internet instable.

Pensée par Kinder Saint Franc, programmée avec Claude Code (décision 98).

**La première version est complète et en ligne :** `https://saintfranckinder.github.io/minstock/`. Les comptes sont créés par le propriétaire (voir « Gérer les comptes »). Le numéro de version s'affiche en bas de Paramètres ; le suivi du projet est dans `PLAN.md`.

## Sommaire

**Utiliser MinStock**

- [Ce que fait l'application](#ce-que-fait-lapplication)
- [Application installable et mises à jour](#application-installable-et-mises-à-jour)
- [Tableau de bord](#tableau-de-bord)
- [Mouvements de stock](#mouvements-de-stock) : annuler une opération, imprimer un bon
- [Paramètres](#paramètres)
- [Synchronisation et utilisation sans Internet](#synchronisation-et-utilisation-sans-internet)
- [Carnet de fournisseurs](#carnet-de-fournisseurs) et [carnet de clients](#carnet-de-clients)
- [Sauvegarde : export Excel](#sauvegarde--export-excel)
- [Supprimer son compte](#supprimer-son-compte)
- [Saisie des nombres](#saisie-des-nombres)
- [Limites connues](#limites-connues)

**Gérer MinStock (propriétaire)**

- [Gérer les comptes](#gérer-les-comptes-inscriptions-fermées)
- [Même adresse e-mail avec les deux méthodes](#même-adresse-e-mail-avec-les-deux-méthodes)
- [Version en ligne (GitHub Pages)](#version-en-ligne-github-pages)
- [Publier une nouvelle version](#publier-une-nouvelle-version)
- [Changer d'hébergeur](#changer-dhébergeur)

**Modifier et tester**

- [Technologies](#technologies)
- [Identité visuelle](#identité-visuelle)
- [Ouvrir l'application sur cet ordinateur](#ouvrir-lapplication-sur-cet-ordinateur)
- [Publier les règles de sécurité](#publier-les-règles-de-sécurité)
- [Tester les règles de sécurité](#tester-les-règles-de-sécurité)
- [Tester les conversions de nombres](#tester-les-conversions-de-nombres)
- [Organisation des fichiers](#organisation-des-fichiers)

## Ce que fait l'application

- Se connecter, avec Google ou avec une adresse e-mail et un mot de passe. Les inscriptions sont fermées : le propriétaire crée les comptes de ses amis dans la console Firebase (décision 101, voir « Gérer les comptes »).
- Demander un nouveau mot de passe (« Mot de passe oublié »).
- Créer son entrepôt au premier lancement : nom et devise.
- Afficher le texte de confidentialité depuis l'écran de connexion.
- Ajouter, modifier et archiver un produit : nom, unité, seuil d'alerte, prix d'achat, stock de départ ; et, facultatifs, code SKU, type de stock, quantité à commander, prix de vente.
- Enregistrer des mouvements de stock : entrée, sortie, ajustement, avec un motif facultatif.
- Consulter l'historique : les 50 derniers mouvements, puis « Voir plus » ; y chercher par produit, par type d'opération (« sortie »…), par motif ou par la référence d'un bon (décision 92). La recherche porte sur les mouvements déjà chargés : pour chercher plus loin, touchez « Voir plus » (décision 84). Pour tout l'historique, utilisez l'export Excel.
- Exporter tout le stock, l'historique, les fournisseurs et les clients dans un fichier Excel (Paramètres > Sauvegarde) : c'est la seule sauvegarde. Un second bouton crée un extrait plus court, avec l'historique d'une période.
- Annuler une opération faite par erreur, depuis l'historique.
- Signaler les opérations que le serveur a refusées, même après fermeture de l'application.
- Tableau de bord : valeur du stock (indicative), recherche par nom, alertes « Stock bas » et « Rupture », boutons rapides `−1` et `+1`.
- Paramètres : changer le nom de l'entrepôt ; changer la devise tant que l'entrepôt ne contient aucun produit ; supprimer son compte et toutes ses données.
- Carnet de fournisseurs : ajouter, modifier, supprimer, rechercher, et appeler ou écrire en un appui.
- Carnet de clients : même fonctionnement que les fournisseurs, pour les clients réguliers (« VIP » s'écrit dans les notes).
- Indicateur de synchronisation en haut de l'écran ; avertissement avant de se déconnecter s'il reste des modifications non envoyées ; effacement des données de l'appareil (appareil partagé).
- Accueil épuré : une ligne par produit, fiche du produit dans un panneau qui monte du bas, barre de navigation en bas (Stock, Mouvements, Fournisseurs, Clients), Paramètres derrière l'icône ⚙.
- S'installer sur le téléphone comme une application (icône MinStock, plein écran) et se rouvrir sans Internet après une première visite.
- Guide « Premiers pas » sur l'accueil d'un entrepôt sans produit : quatre étapes (ajouter un produit, faire une entrée ou une sortie, suivre les mouvements, sauvegarder). Rien n'est écrit dans le compte (décision 100).

## Technologies

- **Interface :** HTML, CSS et JavaScript, sans framework ni étape de compilation. Les fichiers du dépôt sont ceux que le navigateur reçoit.
- **Comptes et données :** Firebase Authentication et Cloud Firestore, offre gratuite Spark. Les règles de `firestore.rules` séparent les comptes et vérifient chaque mouvement de stock.
- **Export Excel :** SheetJS, copié dans `vendor/` comme le SDK Firebase, en version fixe : l'application ne dépend d'aucun autre serveur pour s'ouvrir.
- **Hors ligne :** mémoire locale de Firestore pour les données, service worker pour les fichiers de l'application.
- **Hébergement :** GitHub Pages, ou tout autre hébergeur de fichiers statiques (voir « Changer d'hébergeur »).

## Application installable et mises à jour

- **Installer :** depuis le menu du navigateur ; les étapes pour Chrome, Samsung Internet, Edge, Firefox, Safari sur iPhone et l'ordinateur sont dans Paramètres, bloc « Installer MinStock » (décision 95). Il n'y a pas de bouton « Installer » dans l'application : il ne marcherait que dans certains navigateurs. Un lien reçu par WhatsApp s'ouvre d'abord dans le navigateur.
- **Sans Internet :** après une première ouverture avec Internet, l'application se rouvre en mode avion, export Excel et bon imprimable compris. Le service worker (`service-worker.js`) garde seulement les fichiers de l'application ; il ne garde jamais les échanges avec Firebase : les données restent gérées par la mémoire hors ligne de Firebase, comme avant (décision 96).
- **Mises à jour :** après un **Push origin**, les téléphones téléchargent la nouvelle version en arrière-plan et affichent le bandeau **« Nouvelle version disponible »** ; elle ne s'applique que quand on touche **« Mettre à jour »** (jamais de rechargement automatique). Une application complètement fermée puis rouverte s'ouvre directement dans la nouvelle version (décision 97).
- **Données mobiles :** les bibliothèques (Firebase, Excel, police : environ 2 Mo) ne sont téléchargées qu'une fois ; une mise à jour ne reprend que les fichiers de l'application (environ 400 Ko).
- **À chaque publication (pour l'assistant) :** changer le numéro de version dans `js/version.js` **et** dans `service-worker.js` (`tests-nombres.html` vérifie qu'ils sont égaux) ; ajouter à la liste de `service-worker.js` tout nouveau fichier de l'application ; changer `BIBLIOTHEQUES` dans `service-worker.js` si un fichier de `vendor/` change.
- **Essais sur cet ordinateur :** la copie gardée par le service worker cache les modifications tant que le numéro de version ne change pas. Pour voir une modification sans changer de version : dans la console du navigateur, désinscrire le service worker et effacer les caches, puis recharger. Les pages de test (`tests-*.html`) lisent toujours les fichiers sur le serveur.

## Identité visuelle

- **Nom :** MinStock (« Min » en bleu nuit, « Stock » en bleu).
- **Symbole :** `images/logo-minstock.svg`, redessiné en format vectoriel d'après le logo du propriétaire ; il sert aussi d'icône dans l'onglet du navigateur.
- **Couleurs :** bleu nuit `#213547`, bleu `#2E618D`, doré `#C09D63` (toujours avec un texte foncé ; `#7A5F2C` quand le doré sert de texte), fond `#ECE9E4`. Toutes sont définies au début de `css/style.css`, et leurs contrastes ont été vérifiés pour rester lisibles en plein soleil.
- **Police :** Montserrat pour le nom, les titres et les grands chiffres (licence libre SIL OFL, fichier copié dans `vendor/polices/` avec sa licence) ; la police du téléphone pour le reste du texte.
- La maquette du propriétaire contient d'autres idées (scanner, rapports, notifications…) qui ne font pas partie de cette version : voir la décision 56. La barre de navigation en bas a été ajoutée ensuite, avec l'accueil épuré (décision 74).
- **Icônes** (⚙, ⓘ, loupe, barre du bas) : dessinées directement dans `index.html`, sans bibliothèque ni fichier chargé depuis Internet.

## Tableau de bord

Disposition « accueil épuré » (décision 74), d'après la maquette du propriétaire :

- **En haut :** le nom MinStock, l'indicateur de synchronisation et l'icône ⚙ (Paramètres : nom de l'entrepôt, devise, compte, « Se déconnecter », version).
- **Carte bleu nuit :** valeur du stock et compteurs ; l'icône ⓘ affiche l'explication du calcul.
- **Une ligne par produit :** nom (deux lignes au plus), « Achat … · seuil … », alertes écrites, puis `−1`, la quantité avec son unité, `+1`. Tant que le serveur n'a pas confirmé, « En attente de synchronisation » remplace « Achat … » sans changer la hauteur de la ligne.
- **Toucher le nom d'un produit** ouvre sa fiche dans un panneau qui monte du bas : `−1` / `+1`, code SKU, type de stock, seuil, quantité à commander, prix d'achat, prix de vente et marge, valeur, « Mouvement de stock », « Modifier » (les lignes vides ne sont pas affichées). Il se ferme avec ✕, en touchant le fond gris, avec Échap ou avec le bouton retour du téléphone.
- **Bouton rond `+`** en bas à droite : ajouter un produit (à ne pas confondre avec `+1` sur une ligne, qui ajoute une unité).
- **Barre en bas :** Stock, Mouvements, Fournisseurs, Clients. Elle n'apparaît que sur ces quatre écrans, pas dans les formulaires ni dans Paramètres.
- **Haut figé (décisions 75 et 76) :** l'en-tête reste toujours en haut. Sur l'accueil, le nom de l'entrepôt, la carte de valeur et la recherche restent aussi en haut : seule la liste défile (environ 5 produits visibles à la fois sur un téléphone moyen). **Pendant une recherche** (dès qu'une lettre est tapée), la carte de valeur se replie pour laisser voir les produits trouvés au-dessus du clavier ; elle revient quand le champ est vidé. Sur Fournisseurs et Clients, le titre et la recherche restent en haut, et « Ajouter » est le bouton rond « + » en bas à droite ; sur Mouvements et Paramètres, le titre reste en haut.
- **Revenir en arrière :** la flèche ← à gauche du titre, ou le **bouton retour du téléphone**. Depuis un formulaire, le retour fait comme « Annuler » (ce qui était tapé n'est pas enregistré). Sur l'accueil, le bouton retour du téléphone quitte l'application, comme d'habitude ; si la fiche d'un produit est ouverte, il la ferme.

- **Valeur du stock (indicative)** : pour chaque produit, quantité × prix d'achat **actuel** ; en haut de l'écran, le total de l'entrepôt, égal à la somme des lignes, avec trois compteurs (nombre de produits, « Stock bas », « Ruptures ») calculés sur l'appareil.
- **Compteurs cliquables** : toucher « Stock bas » ou « Ruptures » n'affiche que les produits concernés (l'écran descend jusqu'à la liste) ; « Produits » ou « Tout afficher » montrent de nouveau tout. Un produit qui sort de l'alerte pendant que vous travaillez reste affiché jusqu'au prochain choix de filtre, pour que la liste ne bouge pas sous le doigt. Choisir un filtre vide la recherche ; le filtre s'enlève en ajoutant un produit et à la déconnexion. Modifier un prix d'achat change la valeur de tout le stock de ce produit. Un stock négatif compte en négatif. Les produits archivés ne comptent pas.
- **Recherche** : par nom de produit, par code SKU ou par type de stock (taper « fini » affiche les produits finis), sans tenir compte des majuscules ni des accents (`cimént` trouve « Ciment »). Elle ne porte que sur les produits de la liste et ne consomme aucune lecture du quota gratuit. Le total reste celui de tout l'entrepôt.
- **Alertes**, toujours écrites et pas seulement colorées :
  - « Stock bas » (orange) quand la quantité est inférieure ou égale au seuil d'alerte ;
  - « Rupture » (rouge) quand la quantité est à 0 ou en dessous.
- **Boutons `+1` et `−1`** : chaque appui enregistre aussitôt une entrée ou une sortie d'une unité du produit (un sac, un kg…), sans motif, exactement comme un mouvement saisi dans le formulaire. Chaque appui laisse une ligne dans l'historique et coûte deux écritures du quota gratuit : pour une grande quantité, utiliser « Mouvement de stock ». Si un `−1` rendait le stock négatif, le formulaire s'ouvre déjà rempli, avec l'avertissement : rien n'est envoyé sans confirmation.

### Code SKU, type de stock, quantité à commander, prix de vente

Dans le formulaire d'un produit (décisions 78 à 82) :

- **Code SKU (facultatif)** : la référence du produit, tapée au clavier (pas de lecteur de codes-barres). Lettres sans accent, chiffres et tirets, sans espace, 50 caractères au plus, par exemple `RIZ-25KG`. Deux produits de la liste ne peuvent pas avoir le même code (majuscules ignorées). Une variante (taille, couleur…) est un produit à part, avec son propre code.
- **Type de stock** : Matière première / composant, En-cours de fabrication, Produit fini, Consommable, ou Non classé (par défaut). C'est une simple étiquette. Les produits créés avant la phase 8b sont « Non classé ».
- **Quantité à commander (facultatif)** : un rappel que vous choisissez ; il s'affiche sur la ligne du produit (« À commander : 20 sac ») seulement en « Stock bas » ou « Rupture ». L'application ne la calcule pas. 0 ou un champ vide = pas de rappel.
- **Prix de vente unitaire (facultatif)** : une information sur le produit. S'il est plus bas que le prix d'achat, l'application demande « Enregistrer quand même ? ». Il n'entre jamais dans la valeur du stock, toujours calculée au prix d'achat, et l'application ne gère pas les ventes.
- **Fiche du produit** : elle affiche le code (s'il existe), le type, la quantité à commander, le prix de vente et la **marge par unité** (prix de vente moins prix d'achat ; négative en cas de vente à perte).

Limite : deux téléphones hors ligne peuvent donner le même code à deux produits (comme pour les noms) ; un produit archivé n'est pas vérifié.

## Mouvements de stock

- La quantité d'un produit ne change que par un mouvement. Chaque mouvement laisse une ligne dans l'historique.
- **Entrée** et **Sortie** : saisir la quantité sans signe. **Ajustement** : saisir la correction avec son signe (`-2,5` ou `+3`).
- Un mouvement enregistré ne peut être ni modifié ni supprimé. Une erreur se corrige avec « Annuler cette opération » dans l'historique (voir plus bas), ou par un mouvement d'ajustement.
- Un stock peut devenir négatif. L'application avertit avant l'enregistrement et affiche ensuite « Stock négatif : à vérifier ». Avec plusieurs appareils hors ligne, elle ne peut pas l'empêcher.
- Un mouvement apparaît tout de suite. Tant que le serveur ne l'a pas confirmé, la ligne du produit affiche « En attente de synchronisation » à la place de « Achat … » (même hauteur : rien ne bouge), le panneau du produit affiche « en attente » sous la quantité, et l'historique affiche « En attente de synchronisation ».
- **Arrivage à un nouveau prix :** noter le prix dans le motif de l'entrée (par exemple « Arrivage à 1 200 HTG le sac »), puis corriger le prix d'achat dans la fiche du produit avec « Modifier ». L'application ne calcule pas de coût moyen : la valeur du stock utilise le dernier prix d'achat saisi (décision 71).
- L'historique est rangé selon l'heure de réception par le serveur. L'heure indiquée « Fait le » est celle de l'appareil au moment de l'opération ; si l'écart dépasse 5 minutes, les deux sont affichées.
- **Heures avec AM ou PM** (décision 93) : partout (historique, bon imprimé, export Excel), la date et l'heure s'écrivent « 21/11/2026 à 2:32 PM » ; minuit est « 12:00 AM », midi « 12:00 PM ». Les motifs d'annulation enregistrés avant la version 0.21.0 gardent l'ancienne écriture (« 14:32 »).

### Annuler une opération faite par erreur

Dans l'historique, chaque opération propose « Annuler cette opération ». Une fenêtre de confirmation montre l'opération et le stock prévu après l'annulation, avec un avertissement s'il est négatif. Après confirmation, l'application enregistre l'opération inverse : un ajustement de valeur opposée, dont le motif décrit l'opération annulée (par exemple « Annulation : Sortie -1 sac du 18/11/2026 à 2:32 PM »). L'opération d'origine reste dans l'historique, marquée « Annulée le … ». Rien n'est effacé.

- L'annulation retire seulement l'effet de cette opération : les opérations faites depuis restent comptées.
- Une opération ne peut être annulée qu'une fois. Si on l'annule sur deux appareils, le serveur refuse la seconde fois et l'application l'indique : rien n'est compté deux fois.
- Le bouton n'apparaît pas sur une annulation (une annulation ne s'annule pas : refaire l'opération voulue), sur une opération déjà annulée, sur une opération encore « En attente de synchronisation », ni sur un produit archivé.

### Imprimer le bon d'une opération

Chaque ligne de l'historique a un bouton **« Imprimer »**, en haut à droite. Il ouvre la fenêtre d'impression du navigateur : choisir une imprimante, ou **« Enregistrer au format PDF »** pour garder le bon ou l'envoyer (par exemple par WhatsApp).

- **Un bon = une opération = un produit :** « Bon d'entrée », « Bon de sortie » ou « Ajustement de stock ».
- **La référence** : les 8 premiers caractères du numéro unique que l'application donne à chaque opération, en majuscules (par exemple `P2HWJ9HI`) ; pour une annulation, `A-` suivi de la référence de l'opération annulée. Ce n'est pas un compteur (00001, 00002…) : deux téléphones sans Internet ne peuvent pas obtenir la même. La même opération a toujours la même référence. **Pour retrouver une opération à partir d'un bon papier**, tapez sa référence (au moins 4 caractères) dans la recherche de l'historique ; taper `P2HWJ9HI` montre l'opération et son annulation. Elle est aussi dans la colonne « Référence » de la feuille `Historique` de l'export Excel.
- **Sur le bon :** le nom de l'entrepôt, la référence, la date et l'heure de l'opération, le produit avec son code SKU actuel (si le produit n'est pas archivé), la quantité avec l'unité, le motif, et deux zones de signature (« Remis par » et « Reçu par » ; « Établi par » et « Vérifié par » pour un ajustement). Une opération annulée, ou pas encore confirmée par le serveur, porte une mention encadrée.
- **Le fournisseur ou le client :** écrire son nom dans le motif (par exemple « Livraison Komès Nò ») ; il apparaît sur le bon.
- **Pas de prix** sur le bon : le mouvement ne garde pas le prix du jour.
- La mise en page est faite pour le papier (A4 ou Letter, au choix dans la fenêtre d'impression) : le bon est le même depuis un téléphone, un portable ou un ordinateur. Le bon ne fait que lire l'historique : il fonctionne sans Internet et ne change rien aux données.

### Comment un mouvement est protégé

Chaque opération part dans un seul envoi qui contient le changement de quantité et la ligne d'historique. Le serveur vérifie que le mouvement est nouveau, que le produit le désigne, et que la quantité a changé exactement de la valeur du mouvement. Sinon, il refuse tout. Si le même envoi arrive deux fois après une coupure, le second est refusé : rien n'est compté deux fois.

### Opérations refusées

Chaque mouvement et chaque création de produit est noté sur l'appareil jusqu'à la confirmation du serveur. Si le serveur refuse, un bloc rouge « Opérations refusées par le serveur » décrit l'opération, y compris à la réouverture de l'application. Le bouton « J'ai noté » le fait disparaître. Les simples modifications de fiche (nom, prix, seuil, archivage) ne sont pas suivies de cette façon.

## Paramètres

L'icône ⚙, en haut à droite des écrans Stock, Mouvements, Fournisseurs et Clients, ouvre :

- **Sauvegarde** : les boutons « Exporter le stock (Excel) » et « Exporter une période » (voir « Sauvegarde : export Excel »).
- **Installer MinStock** : les étapes pour chaque navigateur. Ce bloc est caché dans l'application déjà installée.
- **Nom de l'entrepôt** : modifiable à tout moment, même sans Internet (de 1 à 100 caractères).
- **Devise** : modifiable seulement tant que l'entrepôt ne contient aucun produit, même archivé, car changer la devise ne convertit pas les prix déjà saisis. L'application le vérifie auprès du serveur : il faut donc Internet pour changer la devise. Sans réponse du serveur, la devise reste bloquée et le bouton « Vérifier de nouveau » permet de réessayer.
- **Compte** : l'adresse du compte connecté et le bouton « Se déconnecter ».
- **Appareil partagé** : « Effacer les données de cet appareil et me déconnecter » (voir « Synchronisation et utilisation sans Internet »).
- **Supprimer mon compte** : voir plus bas.
- **Version** de l'application, tout en bas.

## Synchronisation et utilisation sans Internet

### L'indicateur en haut de l'écran

À droite du logo, un mot et une pastille indiquent l'état de la synchronisation avec le serveur :

| Affichage | Signification |
|---|---|
| « Synchronisé » (pastille verte) | Le serveur a reçu les modifications faites sur cet appareil. |
| « En attente » (pastille dorée) | En attente de synchronisation : des modifications attendent la confirmation du serveur. Elles partent toutes seules. |
| « Hors ligne » (pastille grise) | Pas de connexion au serveur. On peut continuer à travailler : les modifications sont gardées sur l'appareil. « À envoyer » signale qu'il en reste à envoyer. |
| « Erreur » (rouge) | Erreur de synchronisation : le serveur a refusé une opération. Toucher l'indicateur mène au bloc « Opérations refusées ». |

Faute de place à côté de l'icône ⚙, l'indicateur affiche des mots courts ; le nom complet de l'état est dans l'explication et lu par les lecteurs d'écran (décision 74). Toucher l'indicateur affiche une courte explication. Il est **approximatif** : le navigateur peut se croire en ligne sur un Wi-Fi sans Internet, et il faut alors quelques secondes pour voir « Hors ligne ». Un changement d'état n'apparaît qu'après une seconde et demie environ, pour éviter le clignotement : après un `+1` avec une bonne connexion, l'indicateur reste donc sur « Synchronisé ». Il n'affiche jamais de nombre de modifications en attente.

### Se déconnecter avec des modifications non envoyées

Si des modifications n'ont pas encore été envoyées, « Se déconnecter » demande d'abord confirmation. Les modifications restent sur l'appareil et partiront à la prochaine connexion avec ce compte, sur cet appareil, quand Internet sera là. Elles seraient perdues si les données du navigateur étaient effacées.

### Effacer les données de cet appareil

Dans **Paramètres**, « Effacer les données de cet appareil et me déconnecter » efface la copie des données gardée par le navigateur (produits, historique, fournisseurs, clients), puis déconnecte. Les données du serveur ne sont pas touchées : à la prochaine connexion, il faut Internet pour les recharger.

- L'effacement est refusé tant que des modifications de ce compte attendent d'être envoyées, ou qu'un autre compte utilisé sur le même appareil a des opérations non envoyées.
- Il efface aussi la copie des autres comptes MinStock utilisés dans le même navigateur.
- Si MinStock est ouvert dans un autre onglet, la copie ne peut pas être effacée : un message le signale après la déconnexion. Fermer les autres onglets et recommencer, ou effacer les données du site dans les réglages du navigateur.

### Stockage durable

Une fois l'entrepôt chargé, l'application demande au navigateur de ne pas effacer ses données de lui-même quand l'appareil manque de place. Le navigateur peut refuser sans le dire (Firefox, lui, pose la question). Ce n'est pas une sauvegarde : seul l'export Excel en est une.

## Carnet de fournisseurs

« Fournisseurs », dans la barre en bas de l'écran, ouvre le carnet. Il est indépendant du stock : il ne crée et ne modifie aucun mouvement.

- **Fiche d'un fournisseur :** nom (obligatoire), téléphone, WhatsApp, e-mail, adresse, produits fournis (texte libre, par exemple « ciment, fer ») et notes.
- **Limites :** nom 100 caractères ; téléphone et WhatsApp 30 caractères, seulement des chiffres, des espaces et `+ - ( ) .` ; e-mail 254 caractères, de la forme `nom@exemple.com` ; adresse 200 ; produits fournis 500 ; notes 1 000.
- **Recherche :** par nom ou par produit fourni (`ciment` montre qui vend du ciment), sans tenir compte des majuscules ni des accents.
- **Boutons « Appeler », « WhatsApp » et « E-mail »** (une icône avec son nom dessous) **:** ils ouvrent l'application correspondante du téléphone ; l'application de stock n'envoie rien elle-même. Le bouton WhatsApp n'apparaît que si le numéro commence par l'indicatif du pays (`+509…` ou `00509…`).
- **Même nom :** deux fournisseurs peuvent porter le même nom ; l'application demande d'abord « Enregistrer quand même ? ».
- **Supprimer :** depuis le formulaire « Modifier », après confirmation. La suppression est définitive : les coordonnées sont effacées et ne peuvent pas être récupérées.
- **Lecture de la liste :** elle n'est chargée que pendant que l'écran « Fournisseurs » est ouvert, pour économiser le quota gratuit. Sans Internet, la liste déjà vue sur l'appareil reste affichée ; la toute première fois sur un appareil, Internet est nécessaire.

Ce sont des informations sur d'autres personnes : n'enregistrer que ce qui est utile, et supprimer un fournisseur dont on n'a plus besoin.

## Carnet de clients

« Clients », dans la barre en bas de l'écran, ouvre un carnet qui fonctionne exactement comme celui des fournisseurs (décisions 72 et 73).

- **Fiche d'un client :** nom (obligatoire), téléphone, WhatsApp, e-mail, adresse et notes. Mêmes limites que les fournisseurs (notes : 1 000 caractères).
- **Clients VIP :** il n'y a pas de case VIP. Écrivez « VIP » dans les notes, puis tapez `vip` dans la recherche pour n'afficher que ces clients.
- **Recherche :** par nom ou par un mot des notes, sans tenir compte des majuscules ni des accents.
- **Boutons, même nom, suppression définitive, lecture de la liste :** comme pour les fournisseurs (voir plus haut).
- **Ce que le carnet ne fait pas :** il est indépendant du stock et ne gère pas les ventes : pas de lien avec les sorties, pas d'historique d'achats, de crédit, de remises ni de points de fidélité.

Ce sont des informations sur d'autres personnes : n'enregistrer que ce qui est utile, et supprimer un client dont on n'a plus besoin.

## Sauvegarde : export Excel

**L'export est la seule sauvegarde de vos données** : l'offre gratuite de Firebase ne fait aucune sauvegarde du serveur, et la copie gardée par le navigateur n'en est pas une.

**Pourquoi, alors que l'application garde déjà l'historique ?** L'historique est rangé au même endroit que le reste : dans le compte Firebase. Si le compte est supprimé, si l'on perd l'accès à l'adresse e-mail ou si le service a un problème, le stock et l'historique disparaissent ensemble. Le fichier Excel est une copie en dehors de l'application, lisible même si MinStock ne s'ouvre plus.

1. Touchez ⚙ (Paramètres), puis **Exporter le stock (Excel)**, dans le bloc « Sauvegarde » en haut. Le même export est proposé sur l'écran « Supprimer mon compte ».
2. Le fichier `stock_AAAA-MM-JJ.xlsx` (date du jour) est créé. Sur un téléphone Android, il se trouve dans **Téléchargements** ; sur un ordinateur, dans le dossier des téléchargements du navigateur.
3. **Gardez une copie ailleurs**, par exemple : envoyez-le-vous par e-mail, ou mettez-le dans Google Drive, ou copiez-le sur un ordinateur ou une clé USB. Gardez plusieurs exports datés, pas seulement le dernier.

Contenu de « Exporter le stock (Excel) » (décisions 85 à 88), toujours complet :

- **Stock** : tous les produits, actifs puis archivés (colonne « Archivé ») ; code SKU, type, unité, quantité, seuil, alerte, quantité à commander, prix d'achat, prix de vente, marge, valeur indicative.
- **Historique** : tous les mouvements, du plus récent au plus ancien ; date de l'opération, date de réception par le serveur, référence (celle du bon imprimé), produit, code SKU, type, quantité (avec son signe), unité, motif, statut (« Terminé », « Annulé », « En attente d'envoi »).
- **Fournisseurs** et **Clients** : leurs coordonnées et notes.

Dans Excel, la ligne de titres de chaque feuille a des **flèches de filtre** : par exemple, dans « Historique », touchez la flèche de « Produit » et ne cochez que « Riz » pour ne voir que ses mouvements. Les quantités et les montants sont de vrais nombres : Excel peut les additionner.

### Exporter une période (extrait)

Sous le bouton de sauvegarde, **Exporter une période** crée un fichier plus court à lire (décision 104) : choisissez « Du » et « Au » (le mois en cours est déjà proposé), puis touchez le bouton.

- Les dates s'écrivent toujours **jj/mm/aaaa** (01/12/2026 est le 1er décembre), quelle que soit la langue du téléphone (décision 105). On peut taper seulement les chiffres (`01122026`), ou toucher l'icône du calendrier. Le calendrier lui-même s'affiche dans la langue du téléphone.
- Le fichier `extrait_AAAA-MM-JJ_au_AAAA-MM-JJ.xlsx` a les mêmes feuilles ; seule la feuille `Historique (extrait)` est limitée aux opérations faites entre les deux dates, comprises (colonne « Fait le », heure de l'appareil).
- La feuille `Stock` montre les quantités du jour de l'export, pas celles de la fin de la période.
- Une opération annulée plus tard, en dehors de la période, garde le statut « Annulé ».
- S'il n'y a aucune opération entre les deux dates, aucun fichier n'est créé.
- **Ce n'est pas une sauvegarde complète.** Pour sauvegarder, utilisez toujours « Exporter le stock (Excel) ».

### Sans Internet et quota

Sans Internet, l'application prévient et propose de créer le fichier avec la copie gardée sur l'appareil, qui peut être incomplète. Chaque export, même celui d'une période, lit toutes les données du compte (une lecture par produit, mouvement, fournisseur et client, sur la limite gratuite de 50 000 par jour).

## Gérer les comptes (inscriptions fermées)

MinStock est partagée avec quelques amis. Personne ne peut créer de compte soi-même : c'est le propriétaire qui les crée (décision 101). Chaque compte a son propre entrepôt ; aucun compte ne voit les données d'un autre.

**Fermer les inscriptions (une seule fois) :** console Firebase › **Authentication** › onglet **Paramètres** › **Actions des utilisateurs** › décocher **« Activer la création (inscription) »** › Enregistrer. Le serveur refuse alors toute inscription, même envoyée directement, et la première connexion Google d'un compte inconnu. Si cette case n'apparaît pas, **ne pas** accepter de passer à « Identity Platform » (passage sans retour) : demander à l'assistant la solution de remplacement par les règles.

| Pour… | Dans la console Firebase |
|---|---|
| Ajouter un ami | **Authentication › Utilisateurs › Ajouter un utilisateur** : son adresse e-mail et un mot de passe provisoire. L'ami ouvre le lien de MinStock, touche **« Mot de passe oublié »**, reçoit l'e-mail et choisit son propre mot de passe. Au premier lancement, l'ami crée son entrepôt (nom et devise). |
| Bloquer un ami | Sur sa ligne, menu ⋮ › **Désactiver le compte**. Réversible (« Activer le compte ») ; ses données restent. MinStock lui affiche « Ce compte a été désactivé. Contactez le propriétaire de MinStock. » |
| Supprimer complètement | D'abord, l'ami touche **« Supprimer mon compte »** dans MinStock (Paramètres) : cela efface ses données. Supprimer seulement le compte dans la console laisserait ses données dans la base. |

- Les amis se connectent par **adresse e-mail et mot de passe**. Avec « Continuer avec Google », une adresse inconnue est refusée (message « les inscriptions sont fermées ») ; pour une adresse qui a déjà un compte, voir « Même adresse e-mail avec les deux méthodes ».
- **Qui voit quoi :** dans la console, le propriétaire peut techniquement voir l'adresse e-mail de chaque compte, ses dates de création et de dernière connexion, et les données enregistrées (stock, historique, fournisseurs, clients) ; jamais les mots de passe. Le texte « Confidentialité » de l'application le dit, avec l'engagement de ne pas consulter ces données sans demande et de ne jamais les partager.
- L'écran « Créer un compte » reste dans le code, sans lien qui y mène : pour rouvrir les inscriptions, recocher la case dans la console et remettre le lien.

## Supprimer son compte

Dans **Paramètres**, le bouton « Supprimer mon compte et mes données » efface **définitivement** l'entrepôt, tous les produits (même archivés), tout l'historique, les carnets de fournisseurs et de clients, et le compte de connexion.

1. Un écran explique ce qui sera effacé et propose d'exporter ses données avant (bouton « Exporter mes données (Excel) »).
2. Double confirmation : cocher « Je comprends que tout sera supprimé définitivement » et taper `SUPPRIMER`.
3. Reconnexion : mot de passe, ou fenêtre Google pour un compte Google. Sans Internet, rien n'est fait.
4. L'écran « Suppression en cours » montre l'avancement. Si l'application se ferme ou si Internet coupe, la suppression reprend toute seule à la prochaine connexion (une demande de suppression ne s'annule pas).
5. À la fin, la copie des données gardée par le navigateur est aussi effacée, et l'écran de connexion affiche « Votre compte et toutes vos données ont été supprimés ».

Ne jamais essayer cette fonction avec un vrai compte : pour les essais, utiliser un compte jetable en `@example.com` (voir `PLAN.md`).

## Saisie des nombres

- La virgule et le point sont tous deux acceptés pour les décimales : `2,5` ou `2.5`.
- Les espaces servent de séparateur de milliers : `1 000`.
- Au plus 3 chiffres après la virgule pour une quantité, 2 pour un prix. Au-delà, la saisie est refusée : l'application n'arrondit jamais en silence.
- Attention : `1.000` est lu comme **1**, pas comme mille. La valeur comprise s'affiche sous le champ pendant la saisie.
- Limites : 1 milliard d'unités ; prix jusqu'à 10 milliards.

Dans la base, les quantités sont enregistrées en millièmes et les prix en centimes, toujours en nombres entiers, pour éviter toute erreur d'arrondi.

## Ouvrir l'application sur cet ordinateur

1. Dans le dossier du projet, double-cliquez sur `demarrer.bat`.
2. Une fenêtre noire s'ouvre (c'est le serveur local) et le navigateur affiche `http://localhost:8080/`.
3. Pour arrêter, fermez la fenêtre noire.

Il ne faut pas ouvrir `index.html` par un double-clic : l'application a besoin du serveur local pour fonctionner.

Si un message indique que le serveur ne peut pas démarrer, il est sans doute déjà lancé dans une autre fenêtre noire : fermez-la et recommencez.

## Publier les règles de sécurité

Le fichier `firestore.rules` n'est pas appliqué automatiquement. À chaque modification de ce fichier :

1. Ouvrez `https://console.firebase.google.com/` et choisissez le projet `inventory-management-app-52866`.
2. Dans le menu de gauche, cliquez sur **Firestore Database**.
3. Cliquez sur l'onglet **Règles**.
4. Effacez tout le texte de l'éditeur, puis collez le contenu complet de `firestore.rules`.
5. Cliquez sur **Publier**.
6. Vérifiez que la ligne « Version des regles » affichée dans la console est la même que dans le fichier.

Tant que les règles publiées sont en retard sur le fichier, l'application affiche « Impossible de charger vos données » (ou, pour les fournisseurs et les clients, « Impossible de charger les fournisseurs » ou « … les clients »).

**Ordre à respecter quand les règles changent :** publier d'abord les règles dans la console, puis seulement envoyer le code avec **Push origin**. Les nouvelles règles restent compatibles avec la version déjà en ligne.

## Tester les règles de sécurité

1. Ouvrez l'application et connectez-vous avec un **compte de test** dont l'adresse se termine par `@example.com`. La page refuse tout autre compte (décision 40), pour qu'un vrai entrepôt ne reçoive jamais de données d'essai.
2. Ouvrez `http://localhost:8080/tests-regles.html`.
3. Cliquez sur **Lancer les tests**.
4. Le bilan doit indiquer que tous les essais sont réussis. Un essai marqué « Échec » signifie que les règles publiées ne protègent pas correctement les données.

À refaire après chaque publication des règles.

Ces essais créent dans le compte de test deux produits « Produit d'essai (règles) » et, depuis la phase 8b, un produit « Produit d'essai (code SKU) ». Ils sont archivés à la fin de chaque passage et n'apparaissent donc pas dans la liste. Chaque passage ajoute aussi cinq mouvements à l'historique du compte de test, dont une opération et son annulation (impossibles à supprimer, par conception) ; leur somme est nulle. Un fournisseur d'essai et un client d'essai sont créés puis supprimés : il ne reste rien. Un passage dure environ une minute.

**Essais de la suppression du compte :** connecté avec un compte jetable `test-suppression-…@example.com`, la même page lance à la place 22 essais des règles de suppression. Ils créent leurs propres données, demandent la suppression, vérifient les refus et les autorisations, puis effacent tout sauf le compte de connexion, qui peut resservir. Ces essais ne se lancent jamais avec un autre compte, et la série habituelle refuse de tourner sur un compte en cours de suppression.

## Tester les conversions de nombres

1. Ouvrez `http://localhost:8080/tests-nombres.html` (aucune connexion nécessaire).
2. Le bilan doit indiquer que tous les essais sont réussis.

À refaire après toute modification de `js/nombres.js`.

## Même adresse e-mail avec les deux méthodes

Une adresse e-mail correspond toujours à un seul compte et aux mêmes données.

- Compte créé par le propriétaire (adresse et mot de passe), puis « Continuer avec Google » avec la même adresse Gmail : selon Firebase, Google prend le dessus et l'ancien mot de passe ne fonctionne plus ; « Mot de passe oublié » permet d'en recréer un. Ce cas n'a pas été essayé depuis la fermeture des inscriptions : le plus simple est de garder l'adresse et le mot de passe.
- Compte créé avec Google, avant la fermeture des inscriptions : continuer avec Google, ou utiliser « Mot de passe oublié » pour lui ajouter un mot de passe.
- Pour ne pas révéler quelles adresses ont un compte, l'application répond de la même façon à un mauvais mot de passe et à une adresse inconnue.

## Organisation des fichiers

| Élément | Rôle |
|---|---|
| `index.html`, `css/`, `js/` | L'application |
| `images/` | Symbole du logo MinStock (SVG) ; `images/icones/` : icônes PNG de l'application installée (192, 512, « maskable » 512, iPhone 180) |
| `manifest.webmanifest` | Nom, icônes et couleurs de l'application installée |
| `service-worker.js` | Copie des fichiers de l'application pour l'ouverture sans Internet, et mises à jour |
| `js/version.js`, `js/mises-a-jour.js` | Numéro de version ; inscription du service worker et bandeau « Nouvelle version disponible » |
| `js/firebase-config.js` | L'adresse du projet Firebase (ce n'est pas un mot de passe) |
| `vendor/` | Bibliothèques et police copiées dans le projet (Firebase, SheetJS, Montserrat) : voir `vendor/LISEZMOI.md` |
| `firestore.rules` | Règles de sécurité de la base de données |
| `tests-regles.html` | Page de test des règles de sécurité |
| `tests-nombres.html` | Page de test des conversions de nombres |
| `js/export-excel.js` | Export Excel : lit les données et crée le fichier, avec SheetJS chargé seulement au moment de l'export |
| `js/bon-mouvement.js` | Bon imprimable d'un mouvement : construit le bon et ouvre la fenêtre d'impression |
| `demarrer.bat`, `outils/` | Serveur local pour tester sur cet ordinateur |
| `.nojekyll` | Fichier vide, à garder : demande à GitHub Pages de publier tous les fichiers tels quels (décision 41) |
| `CLAUDE.md` | Cahier des charges |
| `PLAN.md`, `DECISIONS.md`, `DEMARRAGE.md` | Suivi, décisions et méthode de travail |

## Version en ligne (GitHub Pages)

- Adresse : `https://saintfranckinder.github.io/minstock/`
- Réglages GitHub (onglet **Settings** > **Pages**) : **Deploy from a branch**, branche `main`, dossier **/ (root)**.
- Domaine autorisé dans Firebase (**Authentication** > **Paramètres** > **Domaines autorisés**) : `saintfranckinder.github.io`.
- Adresses permises pour la clé d'API (console Google Cloud, décision 102) : le site, `localhost:8080` et le domaine de connexion `inventory-management-app-52866.firebaseapp.com`.
- Le fichier vide `.nojekyll` doit rester à la racine : sans lui, GitHub Pages pourrait ignorer certains fichiers, et l'application ne démarrerait pas en ligne.
- Le dépôt est public : ne jamais y placer de mot de passe ni de clé secrète. Le fichier `.env.test` reste sur l'ordinateur (ignoré par Git).

## Publier une nouvelle version

L'assistant prépare les changements sur l'ordinateur ; le propriétaire publie.

1. **Si `firestore.rules` a changé**, publier d'abord les règles dans la console (voir « Publier les règles de sécurité »).
2. Dans GitHub Desktop, vérifier les changements, puis cliquer sur **Push origin**. Le site se met à jour en quelques minutes.
3. Ouvrir MinStock avec Internet : le bandeau « Nouvelle version disponible » apparaît. Toucher « Mettre à jour », puis vérifier le numéro en bas de Paramètres. Si seule la documentation a changé, il n'y a ni bandeau ni nouveau numéro.

**Si une nouvelle version pose problème :** GitHub Desktop, onglet **History**, clic droit sur le changement en cause, **Revert changes in commit**, puis **Push origin**. Les données ne sont pas touchées : elles sont dans Firebase, pas sur GitHub.

## Changer d'hébergeur

MinStock peut quitter GitHub Pages pour Vercel ou un autre hébergeur de fichiers statiques, sans changer le code : tous les chemins sont relatifs. Les données restent dans Firebase. Ce changement **n'a jamais été essayé** : le faire d'abord sur une adresse d'essai.

**Paramètres de déploiement**

| Paramètre | Valeur |
|---|---|
| Source | Dépôt GitHub `saintfranckinder/minstock`, branche `main` |
| Dossier à publier | La racine du dépôt (là où se trouve `index.html`) |
| Commande de compilation ou d'installation | Aucune |
| Variables d'environnement, secrets | Aucun |
| HTTPS | Obligatoire (connexion et ouverture sans Internet) |
| Prix | Offre gratuite, sans carte bancaire ; vérifier que ses conditions permettent votre utilisation |

**Étapes**

1. **Sur chaque téléphone et ordinateur**, ouvrir MinStock avec Internet et attendre « Synchronisé ». La copie gardée par l'appareil est liée à l'adresse du site : une modification pas encore envoyée ne suivrait pas vers la nouvelle adresse. Faire aussi un export Excel.
2. Publier le site chez le nouvel hébergeur, sans toucher à GitHub Pages.
3. Ajouter la nouvelle adresse à **deux** endroits, sinon la connexion est refusée :
   - console Firebase : **Authentication** > **Paramètres** > **Domaines autorisés** (`nouvelle-adresse`) ;
   - console Google Cloud : **API et services** > **Identifiants** > la clé « Browser key » > **Restrictions relatives aux applications** > **Sites Web** (`https://nouvelle-adresse/*`).
4. Essayer la nouvelle adresse avec un compte de test : connexion, `+1` puis `−1`, export Excel, réouverture en mode avion.
5. Si tout marche, donner le nouveau lien aux amis. Chacun désinstalle l'ancienne application, ouvre le nouveau lien, se connecte et installe de nouveau MinStock.
6. Garder l'ancien site quelques jours, puis le désactiver et retirer son adresse des deux listes.

## Limites connues

- **Mémoire hors ligne :** elle dépend du navigateur. Si le navigateur bloque l'enregistrement de données sur l'appareil, l'application affiche un avertissement. En navigation privée, les navigateurs récents acceptent d'enregistrer mais effacent tout à la fermeture, et l'application ne peut pas le détecter : ne pas utiliser la navigation privée.
- **Première connexion sur un appareil :** elle demande Internet, pour se connecter et pour charger l'entrepôt une première fois.
- **Réouverture sans Internet :** possible après une première ouverture avec Internet dans ce navigateur. Essayée avec succès en mode avion sur un téléphone Android (Chrome). Dans un navigateur sans service worker, l'application marche avec Internet, sans réouverture hors ligne.
- **Jamais essayés :** iPhone, Samsung Internet, Edge et Firefox ; un vrai lecteur d'écran. La connexion avec Google dans l'application installée n'est pas confirmée (la connexion par e-mail et mot de passe, elle, marche).
- **Ouverture avec un réseau qui ne répond pas** (Wi-Fi sans Internet, signal très faible) : environ 4 à 5 secondes sur « Chargement… », le temps que Firebase renonce à vérifier le compte (décision 99) ; en mode avion franc, l'ouverture est presque immédiate. La fenêtre « Continuer avec Google » est préparée seulement sur les écrans qui la proposent : avec un réseau très lent, le premier appui peut afficher le message « fenêtre bloquée » ; il suffit de réessayer.
- **Adresse e-mail non vérifiée :** MinStock ne contrôle pas que l'adresse existe. Une faute de frappe au moment d'ajouter un ami dans la console empêche cet ami de recevoir l'e-mail de « Mot de passe oublié ».
- **Suppression du compte et quota :** chaque élément effacé compte comme une écriture (limite gratuite : 20 000 par jour pour toute l'application). Un très gros entrepôt peut finir de s'effacer le lendemain ; la reprise est automatique.
- **Suppression du compte, cas rare :** si les données sont effacées mais que la toute dernière étape (le compte de connexion) échoue, le même appareil propose de terminer à la connexion suivante ; sur un autre appareil, le compte apparaît vide, avec « Créer votre entrepôt ».
- **Suppression d'un compte Google :** la reconnexion par la fenêtre Google n'a pas pu être essayée avec un compte de test (seuls des comptes par mot de passe ont servi aux essais).
- **Archivage définitif :** un produit archivé ne peut pas être remis dans la liste. Il reste dans la base avec son historique.
- **Noms en double :** le formulaire refuse deux produits actifs du même nom, mais deux appareils hors ligne peuvent chacun créer le même nom avant de se synchroniser.
- **Produit modifié sur deux appareils :** pour le nom, l'unité, le seuil et le prix, la dernière modification arrivée au serveur l'emporte.
- **Suivi des opérations refusées :** la liste des opérations en attente est gardée sur l'appareil. Si le stockage du navigateur est effacé ou bloqué, un refus du serveur peut passer inaperçu.
- **Valeur du stock indicative :** elle utilise le prix d'achat actuel de chaque produit, pas les prix auxquels le stock a réellement été acheté.
- **Appuis par erreur sur `+1` / `−1` :** chaque appui est un mouvement définitif. Il se corrige avec « Annuler cette opération » dans l'historique, une fois l'appui confirmé par le serveur.
- **Annulation et historique chargé :** la mention « Annulée » ne s'affiche que si l'annulation figure dans la partie de l'historique déjà chargée. Sans Internet, cette partie peut être incomplète ; une seconde annulation serait de toute façon refusée par le serveur.
- **Changement de devise :** la vérification « aucun produit » est faite par l'application, pas par les règles de sécurité. Un produit ajouté sans Internet sur un autre appareil, au moment même où la devise change, ne serait pas détecté. Le risque est faible avec un seul utilisateur.
- **Produit renommé :** l'historique garde le nom du produit au moment de chaque opération.
- **Fournisseurs modifiés sans Internet :** ils ne sont pas suivis par la liste des « Opérations refusées ». Le formulaire vérifie exactement les mêmes limites que les règles, donc un refus ne devrait pas arriver. Si un fournisseur est supprimé sur un appareil pendant qu'un autre, hors ligne, le modifie, la modification est perdue et le fournisseur reste supprimé. Pour le même fournisseur modifié sur deux appareils, la dernière modification arrivée au serveur l'emporte.
- **Fournisseur supprimé :** aucun retour en arrière possible, sauf à retrouver ses coordonnées dans un export Excel fait avant.
- **Bon imprimable :** le nom du fichier PDF proposé reprend le titre et la référence du bon sur ordinateur ; sur téléphone, il dépend du navigateur. Le code SKU n'est pas imprimé pour un produit archivé. Une impression lancée sans le bouton (Ctrl+P) imprime l'écran comme avant. Pas essayé sur iPhone.
- **Pas de sauvegarde automatique :** l'offre gratuite de Firebase n'en fait aucune. Sans export Excel récent, des données effacées par erreur sont perdues. L'export ne peut pas être réimporté dans MinStock : il sert à garder et à consulter les données.
- **Export Excel sans Internet :** il marche, car la bibliothèque Excel est gardée sur l'appareil, mais le fichier peut être incomplet (l'application prévient).
- **Export Excel, mise en forme :** pas de titres en gras ni de couleurs (la version gratuite de la bibliothèque SheetJS ne les écrit pas) ; les largeurs de colonnes et les flèches de filtre sont présentes.
- **Export Excel sur iPhone :** non essayé ; sur Safari, le téléchargement d'un fichier peut s'ouvrir dans un aperçu au lieu d'aller dans « Fichiers ».
- **Appareil partagé :** pour permettre l'utilisation sans Internet, le navigateur garde une copie des données déjà consultées (produits, mouvements, fournisseurs, clients), **même après « Se déconnecter »**. L'application ne les montre plus, mais une personne qui sait fouiller dans le navigateur pourrait les lire. Utiliser l'application seulement sur ses propres appareils, verrouillés par un code ; sur un appareil partagé, utiliser « Effacer les données de cet appareil et me déconnecter » dans Paramètres.
- **Indicateur de synchronisation :** il est approximatif (voir plus haut). Une modification refusée qui n'est pas un mouvement ni une création de produit (nom, prix, archivage, fournisseur) s'affiche en message d'erreur, mais ne fait pas passer l'indicateur sur « Erreur de synchronisation ».
- **Accueil épuré :** le bouton rond `+` (ajouter un produit) passe par-dessus la droite de la liste ; quand une ligne est juste derrière lui, faire défiler un peu avant de toucher son `+1`. Une ligne qui passe en « Stock bas » ou « Rupture » s'agrandit vers le bas (ses propres boutons ne bougent pas). L'unité s'affiche telle qu'elle a été saisie, sans pluriel automatique (« 7 sac »).
- **Clients :** mêmes limites que les fournisseurs pour les modifications sans Internet et sur deux appareils. Si un téléphone resté sur une version de l'application antérieure à la 0.12.0 termine une suppression de compte, il n'efface pas les clients ; recharger la page avant de supprimer son compte.
- **Sécurité du compte :** quiconque connaît le mot de passe du compte voit tout l'entrepôt et les carnets de fournisseurs et de clients. Choisir un mot de passe solide, ou se connecter avec Google en activant la validation en deux étapes du compte Google. Le compte Google qui gère la console Firebase donne accès à toutes les données : il doit être protégé de la même façon.
- **Ajustement d'inventaire :** la correction est saisie à la main. Si un autre appareil a modifié le stock entre-temps, le chiffre affiché au moment de la saisie n'était peut-être plus à jour.
- **Quota gratuit :** chaque mouvement coûte deux écritures et quelques lectures de contrôle. La limite gratuite est de 20 000 écritures et 50 000 lectures par jour pour tous les comptes réunis ; si elle est atteinte, l'application se bloque jusqu'au lendemain, sans perte de données. **Ordre de grandeur :** ouvrir l'application après une coupure de plus de 30 minutes lit une fois chaque produit de la liste et les 50 derniers mouvements. Avec 500 produits, cela fait environ 550 lectures, donc environ 90 ouvertures de ce genre par jour, pour tous les comptes réunis.
- **Bibliothèques en version fixe :** Firebase et SheetJS ne se mettent pas à jour tout seuls. Vérifier leurs failles connues de temps en temps, par exemple deux fois par an (dernière vérification : 2026-12-30, aucune faille connue dans les versions utilisées).
