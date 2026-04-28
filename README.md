# 🏭 Recherche entreprises — Grand Est

Outil web autonome (un seul fichier HTML) pour explorer les entreprises de la **région Grand Est** à partir de l'[API publique Recherche d'entreprises](https://recherche-entreprises.api.gouv.fr/) maintenue par Etalab / data.gouv.fr et alimentée par les bases SIRENE / INSEE.

> 📦 Pas de backend, pas de clé API, pas de tracking. Juste un fichier `index.html` à ouvrir dans un navigateur ou à servir sur GitHub Pages.

## ✨ Fonctionnalités

- **Localisation** : région Grand Est entière, un des 10 départements (08, 10, 51, 52, 54, 55, 57, 67, 68, 88), code postal ou code INSEE commune.
- **Périmètre siège vs établissements** : filtre sur le siège social uniquement (avec scan multi-pages côté client) ou sur n'importe quel établissement de l'entreprise.
- **Catégorie INSEE** : PME / ETI / GE (croisement officiel effectif + CA + bilan).
- **Tranches d'effectifs** détaillées, regroupées en TPE / PME < 50 / PME 50+ / ETI / GE.
- **Chiffre d'affaires** : seuil min / max (€).
- **Rentabilité** : seuil min / max sur le résultat net (`min=0` ne garde que les entreprises profitables sur le dernier exercice publié).
- **État administratif** : actives, cessées, ou les deux.
- **Tri à la volée** : CA, résultat net, effectifs (asc/desc), sans nouvel appel API.
- **Export CSV** des résultats affichés.
- Liens directs vers [Annuaire Entreprises](https://annuaire-entreprises.data.gouv.fr/) et Pappers pour chaque résultat.

## 🚀 Utilisation

### En local
```bash
git clone https://github.com/<your-user>/recherche-entreprises-grand-est.git
cd recherche-entreprises-grand-est
open index.html   # ou double-cliquer sur le fichier
```

### Hébergement gratuit via GitHub Pages

1. Crée un repo GitHub avec ces fichiers (push depuis ce dossier).
2. **Settings → Pages → Source : `main` branch / root**.
3. Attends ~30 s. Ton outil sera servi à `https://<your-user>.github.io/<repo>/`.

L'API Recherche d'entreprises gère le CORS, donc rien d'autre à configurer.

## 🧠 Comment ça marche

L'API `recherche-entreprises.api.gouv.fr/search` ne dispose pas de filtre natif "siège uniquement" — tous ses paramètres géographiques (`region`, `departement`, `code_postal`, `code_commune`) matchent **siège OU n'importe quel établissement**. Concrètement, sur la page 1 d'une recherche `region=44`, on retrouve d'abord les chaînes nationales (siège à Paris, Wasquehal, etc.) qui ont des magasins en Grand Est.

Pour proposer un vrai filtre "siège", l'outil :

1. Lance la recherche standard.
2. **Scanne plusieurs pages séquentiellement** (10 par défaut, soit 250 entreprises par lot).
3. Filtre côté client en gardant les entreprises dont `siege.region` (ou `departement` / `code_postal` / `commune`) correspond.
4. Propose un bouton **« Scanner 250 de plus »** pour étendre.
5. Respecte le rate limit API (≤ 7 req/s) avec une attente de 200 ms entre pages et un retry sur HTTP 429.

## ⚠️ Limites connues

- **Plafond API à 10 000 résultats** par requête. Pour balayer un univers plus large (ex. tout le Grand Est sans filtre métier), affinez par département + tranche d'effectifs.
- **Données financières** (CA, résultat net) : disponibles uniquement pour les entreprises ayant déposé leurs comptes au greffe. Les filtres `ca_*` et `resultat_net_*` ne ramènent donc que celles avec bilans publiés.
- **Mode siège uniquement** : par construction, c'est plus lent que le mode standard car on scanne page par page. Sur une recherche très large sans filtre métier, le hit-rate (% sièges effectivement en zone) est faible (~5 %). Ajoutez systématiquement un filtre catégorie / effectif / NAF / mot-clé pour ramener le ratio à ~50–100 %.
- **Tri client** en mode standard : le tri ne s'applique qu'aux 25 résultats de la page courante (l'API ne supporte pas un tri serveur sur CA/résultat net/effectif). En mode siège, le tri s'applique à tout le cumul scanné.
- **Entreprises non-diffusibles** : certaines TPE / professionnels de santé / politiques sont marquées `[NON-DIFFUSIBLE]` (adresse, etc.) — c'est normal, c'est imposé par l'INSEE.

## 🔗 Liens utiles

- [API Recherche d'entreprises — documentation](https://recherche-entreprises.api.gouv.fr/) ([OpenAPI](https://recherche-entreprises.api.gouv.fr/openapi.json))
- [data.gouv.fr](https://www.data.gouv.fr/) — plateforme open data de l'État français
- [datagouv-mcp](https://github.com/datagouv/datagouv-mcp) — serveur MCP officiel data.gouv.fr (catalogue de datasets)
- [datagouv-skill](https://github.com/datagouv/datagouv-skill) — skill SKILL.md pour les 3 APIs internes data.gouv.fr
- [Annuaire des Entreprises](https://annuaire-entreprises.data.gouv.fr/)

## 📄 Licence

[MIT](LICENSE) — réutilise, modifie, redistribue librement.

## 🙏 Crédits

- Données : INSEE (SIRENE) via Etalab / data.gouv.fr
- API : [Recherche d'entreprises](https://github.com/etalab/recherche-entreprises)
- Outil : un fichier HTML / JS vanilla, sans dépendance, sans build.
