# Site michaelkibambi.com

Site des applications de Michael KIBAMBI : accueil, pages de CaisseJuste et du clap (présentation, confidentialité, assistance), mentions légales.

Tout le site est dans le dossier `site/`. Pas de framework, pas de build : de simples pages HTML.

## Avant la mise en ligne

**Créer l'adresse apps@michaelkibambi.com.** Dans Cloudflare, ouvrir le domaine michaelkibambi.com, puis Email › Email Routing (routage des e-mails). Activer, créer l'adresse personnalisée `apps` et la faire suivre vers ton Gmail. Cloudflare ajoute lui-même les enregistrements nécessaires ; il faut confirmer l'adresse Gmail avec le lien reçu.

## Mise en ligne

1. **GitHub.** Dépôt public `Humotion/site-michaelkibambi`. Choisir « uploading an existing file », glisser le dossier `site`, ce fichier `README.md` et le fichier `wrangler.jsonc`, puis valider (Commit).
2. **Cloudflare.** Calcul › Workers et Pages › Créer une application › Depuis le dépôt Git › Connecter GitHub. Autoriser GitHub, choisir le dépôt `site-michaelkibambi`, puis :
   - Nom de l'application : `site-michaelkibambi` (identique au nom inscrit dans `wrangler.jsonc`)
   - Commande de build : laisser vide
   - Commande de déploiement : `npx wrangler deploy` (valeur proposée par défaut)

   Déployer. Le fichier `wrangler.jsonc` indique à Cloudflare de publier le dossier `site` et d'afficher `404.html` pour les adresses inconnues.
3. **Domaine.** Dans l'application, Paramètres › Domaines et itinéraires › Ajouter › Domaine personnalisé : ajouter `michaelkibambi.com`, puis `www.michaelkibambi.com`.

Si un écran de Cloudflare ne ressemble pas à ces étapes, une capture suffit pour retrouver le bon chemin.

## Adresses à indiquer dans App Store Connect

| Appli | Confidentialité | Assistance | Marketing |
|---|---|---|---|
| CaisseJuste | https://michaelkibambi.com/caissejuste/confidentialite/ | https://michaelkibambi.com/caissejuste/assistance/ | https://michaelkibambi.com/caissejuste/ |
| Clap | https://michaelkibambi.com/clap/confidentialite/ | https://michaelkibambi.com/clap/assistance/ | https://michaelkibambi.com/clap/ |

Gestimo garde son site gestimoapp.com : ne pas changer ses adresses.

## Modifier le site plus tard

Modifier un fichier directement sur GitHub (icône crayon), puis valider : Cloudflare republie le site tout seul en une minute environ.

À relire avant de soumettre chaque appli à Apple : la politique de confidentialité doit décrire ce que l'appli fait réellement (régie publicitaire, stockage des données, permissions demandées). Mettre à jour la date « Dernière mise à jour » à chaque changement.

## Polices

Courier Prime et Source Serif 4, sous licence SIL Open Font License (textes de licence dans `site/assets/fonts/`). Elles sont hébergées sur le site lui-même : aucune requête vers Google Fonts.
