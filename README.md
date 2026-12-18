# Roomway — vitrine React + Vite

Vitrine multilingue pour une personne qui loue des chambres et souhaite recevoir des demandes par WhatsApp. Le site est un frontend statique React + Vite : aucun backend, compte, formulaire, réservation ou inventaire vérifié n’est connecté.

## Démarrer en local

Prérequis : Node.js 20.19 ou plus récent et pnpm.

```sh
pnpm install
pnpm dev
```

Pour compiler le site statique :

```sh
pnpm build
pnpm preview
```

La compilation est écrite dans `dist/`.

## Activer le contact WhatsApp

Le numéro doit être au format international, chiffres seulement, sans `+`, espaces ni tirets. Copie `.env.example` vers `.env.local`, puis remplace la valeur vide par ton numéro :

```dotenv
VITE_WHATSAPP_NUMBER=33612345678
```

Le fichier `.env.local` est ignoré par Git. Redémarre Vite après modification. Sans numéro configuré, les boutons WhatsApp restent désactivés. Vite intègre les variables `VITE_` au bundle public : n’y place aucun secret.

## Données et photographies

- Le site présente 13 destinations et dix cartes photo par ville (130 cartes). Ces cartes ne sont pas des annonces vérifiées : aucune chambre, adresse, disponibilité ou identité de propriétaire n’est inventée ni confirmée par le site.
- Chaque carte reprend le loyer médian mensuel annoncé pour une chambre meublée en colocation dans la ville. Source : [FlatHunt Research — Student room prices](https://flat-hunt.com/research/student-room-prices/), observation du 3 décembre 2026. Ce chiffre décrit des loyers demandés observés sur la plateforme, pas un loyer signé ni le prix d’une chambre particulière. La couverture et la composition des annonces diffèrent selon les villes.
- Londres, Varsovie, Copenhague, Stockholm et Zurich sont affichées en monnaie locale. Les conversions depuis l’euro utilisent les taux de référence publiés par la [Banque centrale européenne](https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.en.html) le 16 décembre 2026. Les conversions ne sont pas mises à jour automatiquement.
- Les photos sont chargées depuis le CDN Unsplash. Elles ne sont pas liées aux loyers affichés et ne confirment pas la disponibilité d’un logement. Le chargement transmet des données techniques de requête au CDN, dont l’adresse IP.
- Les filtres fonctionnent uniquement dans le navigateur et interrogent les repères statiques présents dans le code. Les prix, dates d’entrée et disponibilités réels doivent être confirmés directement avec le propriétaire.
- Les sources sont affichées en texte brut dans l’interface. Le seul lien sortant interactif est le bouton WhatsApp, lorsqu’un numéro a été configuré.

Le rapport d’étude des pays et des villes est dans [`docs/market-research-europe.md`](docs/market-research-europe.md).

## Confidentialité et publication

Le site n’utilise aucun compte, formulaire, stockage serveur, outil d’audience, pixel publicitaire ou cookie. Les filtres, la langue et la fermeture de l’avis de confidentialité restent en mémoire temporaire du navigateur. Les requêtes vers Unsplash et le clic volontaire vers WhatsApp impliquent des services tiers.

Les textes de confidentialité et mentions légales comportent des champs à compléter : ils ne rendent pas le site conforme à eux seuls. Avant publication, renseigner l’identité réelle de l’exploitant, examiner les traitements et transferts vers les services tiers, et faire valider les obligations locales par un juriste.

## Structure

```text
src/
  App.jsx          interface, navigation, recherche locale et modales
  data.js          photos, destinations, prix, devises et sources
  translations.js  textes français, anglais, allemand, espagnol, italien, néerlandais
  styles.css       styles responsive et préférences d’accessibilité
docs/
  market-research-europe.md
```

Cette version ne publie pas le site en production. L’identité Roomway et les textes légaux doivent être adaptés au propriétaire réel avant toute diffusion publique.
