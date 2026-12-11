# CmonSite pour Claude

Ce plugin connecte Claude à votre site [CmonSite](https://www.cmonsite.fr). Décrivez ce que vous voulez en langage naturel : Claude modifie vos pages, ajoute des sections, réécrit vos textes, insère des images, des icônes ou des liens, ajuste le design, crée des pages et consulte ou met à jour votre boutique (produits, commandes, clients, codes promo, blog, avis, réservations…).

Aucun éditeur ouvert n'est nécessaire : Claude lit et modifie les pages telles qu'enregistrées sur votre site, vérifie le rendu par une capture, et chaque modification peut être annulée depuis l'historique des révisions. Si l'éditeur est ouvert et jumelé, les modifications s'y appliquent en direct et s'annulent en un clic.

## Prérequis

- Un site CmonSite et un accès à son administration.
- Un compte Claude permettant d'utiliser des plugins ou des connecteurs.

## Installation et connexion

1. Installez le plugin `cmonsite`. Dans Claude Code :

   ```
   /plugin install cmonsite --marketplace cmonsite/cmonsite-plugin-claude
   ```

   Sur une version de Claude Code antérieure à 2.1.275, en deux étapes :

   ```
   /plugin marketplace add cmonsite/cmonsite-plugin-claude
   /plugin install cmonsite@cmonsite
   ```

2. À la première utilisation, Claude vous demande d'autoriser l'accès à votre compte CmonSite (connexion OAuth sur cmonsite.fr). L'écran de connexion vous laisse choisir les autorisations accordées (pages et design, boutique, commandes et clients…). Vous pouvez révoquer cet accès à tout moment depuis la rubrique « Applications connectées » de votre administration CmonSite, qui affiche aussi le journal des actions.
3. Facultatif : pour voir les modifications en direct, ouvrez l'éditeur de votre site et cliquez sur le bouton de jumelage.

## Exemples de demandes

- « Réécris le texte de présentation de ma page d'accueil sur un ton plus chaleureux. »
- « Ajoute une section témoignages sous la bannière. »
- « Mets en avant mes trois produits les plus récents sur la page Boutique. »
- « Harmonise les couleurs des boutons avec celles de mon logo. »
- « Crée une page « Nos ateliers » avec une présentation de nos cours. »
- « Liste mes commandes de la semaine qui ne sont pas encore expédiées. »

## Contenu du plugin

- `.mcp.json` : déclare le serveur MCP distant de CmonSite.
- `skills/cmonsite/SKILL.md` : consignes de travail de Claude sur votre site.

## Ce que les outils du serveur peuvent faire

Le serveur MCP de CmonSite agit sur votre site avec les autorisations que vous avez accordées à la connexion. En plus de la lecture, ses outils peuvent :

- **Publier** : modifier le contenu visible par les visiteurs de votre site (pages, sections, textes, images, design global, menus, bandeau, pop-up, FAQ, réglages du site), créer des pages et publier des articles de blog.
- **Supprimer** : retirer des éléments d'une page et supprimer des articles, catégories et mots-clés du blog, des produits, déclinaisons, images de produit, catégories, marques, fournisseurs et caractéristiques, des codes promo, des groupes et adresses de clients, des abonnés à la newsletter, des avis, des questions de FAQ, des redirections, des commentaires de photos, des traductions, des agendas, événements et fermetures de réservation, et des relances marketing.
- **Envoyer** : envoyer des e-mails à vos clients, seulement si vous le demandez explicitement : avis de changement de statut d'une commande, confirmation d'une réservation, e-mail de bienvenue d'un compte client créé. Par défaut, aucune notification n'est envoyée.
- **Créer des commandes** : enregistrer une commande dans votre boutique (par exemple une vente faite hors du site). Aucun paiement n'est débité ni remboursé : le plugin ne réalise aucun paiement, virement ou remboursement.
- **Modifier des accès** : changer le groupe d'un client (et donc les tarifs et avantages propres à ce groupe) et ajuster ses points de fidélité. Le plugin ne modifie ni vos collaborateurs, ni leurs droits, ni les accès à votre administration.

Chaque modification d'une page crée un point de retour dans l'historique des révisions. Chaque action passe par votre compte, apparaît dans le journal de la rubrique « Applications connectées » et reste limitée aux autorisations accordées : sans l'autorisation correspondante (par exemple commandes et clients), l'outil est refusé.

## Données et services contactés

Ce plugin ne contient aucun code exécuté sur votre ordinateur. Il contacte un seul service : le serveur MCP de CmonSite, `https://www.cmonsite.fr/mcp`, hébergé et exploité par CmonSite (LORD OF WEB SARL).

Les échanges avec ce serveur contiennent :

- vos demandes de lecture et de modification (structure et contenu des pages, réglages de design, liste des pages et des produits) ;
- les données de votre site que vous demandez de consulter ou de modifier par l'API d'administration (produits, commandes, clients, codes promo, blog, avis, réservations…), dans la limite des autorisations accordées ;
- les captures du rendu de vos pages demandées pour vérifier une modification ;
- les images que vous demandez d'héberger sur votre site ;
- les recherches d'images, d'icônes et de polices, ainsi que les demandes de génération d'images par IA, qui consomment les crédits de votre site.

L'accès est limité au compte CmonSite que vous avez autorisé. Aucune donnée n'est envoyée à un autre service par ce plugin.

Politique de confidentialité : [cmonsite.fr/politique_confidentialite.php](https://www.cmonsite.fr/politique_confidentialite.php)

## Support

Pour toute question, contactez le support CmonSite : [cmonsite.fr/contact.php](https://www.cmonsite.fr/contact.php).

## Licence

MIT, voir [LICENSE](LICENSE).
