# Changelog

Toutes les évolutions notables de ce gabarit sont documentées ici, au format
[Keep a Changelog](https://keepachangelog.com/fr/1.0.0/). Ce fichier suit le
gabarit lui-même, pas les apps qui en sont issues.

Si vous avez forké ce boilerplate avant une version listée ici, la section
correspondante indique ce qui a changé et comment adapter votre fork.

## [Unreleased]

### Changed

- `frontend/.npmrc` lit le scope `@edifice.io` sur le registre Nexus
  (`@edifice.io:registry=https://maven.opendigitaleducation.com/repository/npm-edifice/`,
  lecture anonyme, sans token) au lieu de npmjs (ENABLING-1490). À partir de
  janvier 2027, npmjs n'acceptera plus la publication par token : les
  dist-tags `develop*` du FF ne seront plus mis à jour que sur Nexus. Les
  autres dépendances restent sur npmjs.
- `frontend/pnpm-lock.yaml` : FF passé de `2.6.4-develop` (absente de Nexus) à
  `2.6.20-develop.20261217100908`, avec ses nouvelles dépendances transitives
  (tiptap 3 notamment). Aucune version de dépendance directe ne change.

### Removed

- Lignes `@tiptap-pro:registry=…` et
  `//registry.tiptap.dev/:_authToken=${TIPTAP_PRO_TOKEN}` de `frontend/.npmrc` :
  aucune dépendance `@tiptap-pro` dans le gabarit, le FF ni l'écosystème
  (vérifié le 21/12/2026). Elles étaient nuisibles : quand une variable
  `${...}` n'est pas définie, pnpm ignore **tout** le `.npmrc`, donc aussi le
  scope Nexus, et retombe silencieusement sur npmjs.

### Pour un fork existant

- Ajouter la ligne `@edifice.io:registry=…` ci-dessus dans `frontend/.npmrc`.
- Retirer toute ligne `${...}` inutilisée du `.npmrc` (vérifier avec
  `pnpm config get @edifice.io:registry`, lancé sans aucune variable dans
  l'image de build : doit renvoyer l'URL Nexus, pas `undefined`).
- Si le lockfile fige une préversion `@edifice.io` absente de Nexus :
  `pnpm update @edifice.io/react @edifice.io/client @edifice.io/bootstrap --lockfile-only --depth 0`.
- Une lib legacy lue par l'app (ex. `ode-explorer`) passe en alias :
  `"ode-explorer": "npm:@edifice.io/explorer@develop"`.

## [1.0.0] - 2026-09-09

Première version suivie du gabarit — jusqu'ici resté en `0.0.0`, sans
changelog. Ce lot de changements modernise l'ensemble du socle front.

### Added

- Script `typecheck` (`tsc -b --noEmit`), enchaîné dans `build` — jusqu'ici
  `pnpm build` ne faisait que transpiler (Vite), sans vérifier les types.
  Aligné sur la convention majoritaire de l'écosystème (10/15 apps l'ont,
  9 l'enchaînent dans `build`).

### Changed

- **Vite 5 → 8**, **Vitest 2 → 5** (et `@vitest/coverage-v8`, `@vitest/ui`),
  **`@vitejs/plugin-react` 4 → 6**.
- **Node ≥20.19.0 ou ≥22.12.0 requis** — Vite 8 embarque Rolldown (bundler en
  Rust) dont le binding natif ne fonctionne pas sur Node 20.18.x. L'image
  Docker de build (`frontend/docker-compose.yml`) passe de
  `node:20-alpine-pnpm` à **`node:24-alpine-pnpm`** (Node 24.21), et le
  workflow GitHub Actions à `node-version: 24`.
- **pnpm 9.12.2 → 10.34.5** (`packageManager`), la version embarquée dans
  l'image Node 24 — évite que pnpm se re-télécharge lui-même à chaque build.
  Le lockfile est **inchangé** (`lockfileVersion: '9.0'`, diff nul), donc la
  bascule est sans churn et réversible. Effet notable de pnpm 10 : les
  scripts de lifecycle des dépendances ne sont **plus exécutés par défaut**
  (durcissement supply-chain). Quatre sont ignorés ici — `core-js`,
  `esbuild`, `msw`, `nx` — vérifié sans impact sur typecheck/build/test/lint
  ni sur `nx test`. Pour en réautoriser un dans un fork :
  `pnpm approve-builds`.
- CI : `pnpm/action-setup` ne pin plus de version en dur (elle était à
  `9.4.0`, désynchronisée du `packageManager`) et lit désormais
  `frontend/package.json` — source unique de vérité.
- ⚠️ **À savoir pour un fork qui utilise `@tiptap-pro`** : pnpm 10 n'expanse
  plus les variables d'environnement dans les identifiants de registre issus
  d'un `.npmrc` de projet (il est commité, donc le secret pourrait fuiter).
  La ligne `//registry.tiptap.dev/:_authToken=${TIPTAP_PRO_TOKEN}` de
  `frontend/.npmrc` est donc ignorée, et `build.sh` qui passe
  `-e TIPTAP_PRO_TOKEN` au conteneur ne suffit plus. Sans impact ici (aucune
  app de l'écosystème ne tire réellement de `registry.tiptap.dev`
  aujourd'hui) ; si besoin, passer par un `~/.npmrc` utilisateur ou
  `pnpm config set "//registry.tiptap.dev/:_authToken" <valeur>` — ce que
  fait déjà le workflow GitHub Actions.
- `vite-tsconfig-paths` remplacé par l'option native `resolve.tsconfigPaths:
  true` de Vite 8 (une dépendance en moins).
- `eslint` 9 → 10, `@eslint/js` 9 → 10, `globals` 15 → 17,
  `eslint-plugin-react-hooks` 5 → 7.1.1 (la 5.x ne supporte pas ESLint 10 ;
  la 6.x n'a jamais eu de release stable). La v7 inclut par défaut les
  règles **React Compiler** dans `recommended` — testé, 0 erreur sur ce
  codebase, mais un fork avec plus de composants peut en révéler.
- `lint-staged` 15 → 17, `jsdom` 25 → 30,
  `@testing-library/jest-dom` 6 → 7, `zustand` 4 → 5, `nx` 19 → 23.
- `react-router-dom` 6 → 7 (même surface d'API utilisée ici : data router,
  routes lazy, `matchPath`, `useNavigate`/`useRouteError`).
- `i18next` 23 → 26. `react-i18next` reste en **14.1.3** volontairement (cf.
  Non changé ci-dessous).
- `i18next-http-backend` 2 → 4 — **changement cassant** : l'option
  `backend.loadPath` doit désormais renvoyer une **chaîne**, plus un
  tableau (`interpolateUrl` appelle `str.replace(...)` sans vérifier le
  type). Si votre fork a copié le pattern multi-namespace de
  `src/i18n.ts`, adaptez-le pour ne traiter qu'un seul namespace par appel.
  Autre effet : un namespace i18n non mocké dans les tests provoque
  maintenant un vrai échec réseau (fetch natif, plus de fallback
  `cross-fetch`) qui peut bloquer le rendu au lieu d'échouer
  silencieusement — voir le correctif apporté à `App.test.tsx`
  (`getByRole` → `findByRole` avec timeout) si vous rencontrez un test qui
  timeout après cette mise à jour.
- `typescript` 5.9 → **6.0.3** (pas 7.x, cf. Non changé). Retire `baseUrl`
  de `tsconfig.app.json` (déprécié en 6.0, supprimé en 7.0) au profit de
  chemins `paths` préfixés `./` — seule adaptation nécessaire pour ce saut
  de version.
- `eslint-plugin-react-refresh` 0.4 → 0.5, `msw` 2.12 → 2.15,
  `prettier` 3.8 → 3.9, `typescript-eslint` 8.57 → 8.70,
  `@tanstack/react-query`/`-devtools`, `react-hook-form`, `@axe-core/react`,
  `@testing-library/react`, `@types/react`/`@types/react-dom` (patchs).

### Removed

- Dépendances jamais importées dans le code : `@react-spring/web`,
  `@uidotdev/usehooks`, `ode-explorer`, `react-error-boundary`,
  `@testing-library/user-event` — vérifié également sur les 15 apps sœurs
  avant suppression (usage marginal ou nul partout).

### Fixed

- Duplication de copies physiques des singletons Edifice
  (`@edifice.io/react`, `@edifice.io/client`, `@tanstack/react-query`,
  `react`, `react-dom`) : ajout de `resolve.dedupe` dans `vite.config.ts` et
  retrait de la déclaration `ode-explorer` inutilisée qui la propageait
  (cf. la norme ENABLING-1099 sur les versions de packages).
- `index.html` : `<title>` statique ajouté (warning axe-core), favicon
  passé de `href=""` à `href="data:,"` pour éviter la requête
  `/favicon.ico` à vide — le mécanisme dynamique (`EdificeThemeProvider`)
  continue de l'écraser une fois le thème résolu.
- `eslint.config.js` : imports de plugins avec extension `.ts` explicite et
  `__dirname` → `import.meta.dirname` (requis par le config-loader natif de
  Vite 8).

### Non changé — bloqué par les peerDependencies

Tant que `@edifice.io/react` (dist-tag `develop`, choix intentionnel — voir
ENABLING-1099) n'aura pas bougé lui-même :

- **`react` / `react-dom` restent en 18.3.1** — peer exact `^18.3.1`.
  Passer à React 19 créerait une double copie du singleton.
- **`react-i18next` reste en 14.1.3** — peer `^14.1.0`. Idem, une 17.x
  créerait une double copie et casserait potentiellement le contexte de
  traduction partagé.
- **`typescript` reste en 6.0.3, pas 7.x** — `typescript-eslint` (toute
  version publiée à ce jour) plafonne son peer à `<6.1.0`.
