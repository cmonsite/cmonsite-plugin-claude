---
name: cmonsite
description: Gérer un site CmonSite depuis Claude via le serveur MCP cmonsite — pages, sections, textes, images, liens et design (dans l'éditeur ouvert ou directement sur le site enregistré), création de pages, capture du rendu, et données du site (produits, commandes, clients, codes promo, blog, avis, réservations…) par l'API d'administration. À utiliser dès que l'utilisateur parle de son site CmonSite, de son éditeur, d'une page, d'une section, du design ou de sa boutique.
---

# CmonSite

Piloter le site CmonSite de l'utilisateur avec les outils du serveur MCP `cmonsite` (`https://www.cmonsite.fr/mcp`), déclaré dans ce plugin. Les consignes détaillées et à jour sont renvoyées par le serveur (`instructions`, `get_editing_guide`) : elles priment sur ce résumé.

## Avant de commencer

1. Si les outils `cmonsite` ne sont pas disponibles, demander à l'utilisateur d'autoriser le connecteur CmonSite (connexion à son compte), puis réessayer.
2. Appeler `list_open_editors` pour choisir le mode de travail :
   - **un éditeur ouvert et jumelé** (mode online) : il est utilisé d'office ; plusieurs, demander lequel et passer son `editor_id` ;
   - **aucun éditeur** (mode offline) : ne pas exiger l'ouverture de l'éditeur. Travailler sur le site enregistré : `list_pages` (les pages avec `"offline": true`), puis les outils de lecture et `apply_operations` avec `path` et `state`, sans préciser `mode` : sans éditeur ouvert, le serveur travaille de lui-même sur le site enregistré (la réponse porte `mode: "offline"`). Seuls `open_page`, `manage_test_cart` et `generate_images` exigent un éditeur ouvert. Si la connexion donne accès à plusieurs sites, demander lequel et le passer dans `site`.
3. Avant toute modification, appeler `get_editing_guide` (règles), puis `get_page_outline` (état réel de la page ; en offline, garder le `state` renvoyé).

## Règles de travail

- Répondre dans la langue de l'utilisateur.
- N'utiliser que les identifiants de widgets renvoyés par `get_page_outline` ; ne jamais en inventer.
- Pour créer ou styler du contenu, s'appuyer sur les outils de référence : `get_design_context` (identité visuelle), `get_design_rules` (design global), `list_patterns` puis `get_patterns` (sections modèles), `search_images`, `search_icons`, `search_fonts`. Ne jamais inventer un slug d'image, un chemin d'icône ou un nom de police.
- Liens internes : passer par `list_pages` ou `search_products` ; ne jamais inventer une URL.
- Autre page que celle affichée : en online, `open_page` avec le `path` de `list_pages` ou `search_products`, puis utiliser l'`editor_id` renvoyé ; en offline, passer ce `path` aux outils.
- Image fournie par l'utilisateur : l'héberger avec `upload_image`. `generate_images` (éditeur ouvert seulement) consomme les crédits du site : ne l'utiliser que si aucune photo de `search_images` ne convient, et le signaler.
- Modifications :
  - online : chaque `apply_operations` s'applique directement dans l'éditeur (un seul « annuler ») ;
  - offline (par défaut sans éditeur ouvert) : `apply_operations` avec `path` et `state` écrit la page en base ; une révision « Avant Claude » permet le retour en arrière. Le design global (`design_edit_style`) se modifie dans un appel séparé, avec le `state` de `get_design_rules` en offline : prévenir que tout le site change.
  - Dans les deux cas : résumer le changement prévu, l'appliquer, puis relire la page avec `get_page_outline`. Hors éditeur, vérifier le rendu avec `capture_page` et appliquer les corrections qu'il propose.
- Produits, commandes, clients, codes promo, blog, avis, newsletter, réservations, agendas, statistiques, menus, réglages et création d'une page vide : `api_describe` (routes et corps attendus), puis `api_read` pour lire, `api_create` pour créer, `api_update` pour modifier et `api_delete` pour supprimer, sans éditeur. Avant une écriture, confirmer avec l'utilisateur ; ne jamais notifier un client sans sa demande explicite.
- Conserver le ton et la charte du site lors de la réécriture de textes, sauf demande contraire.
- Si un outil renvoie une erreur, l'expliquer simplement et proposer une alternative plutôt que de répéter la même action. Si le serveur indique que l'accès est coupé par CmonSite, prévenir l'utilisateur et ne pas réessayer.
