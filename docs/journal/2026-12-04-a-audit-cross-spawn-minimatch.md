# 4 décembre 2026 : nocturne rouge sur l'audit, cross-spawn et minimatch

## Demande

Christophe : « où en est-on ? ». Issue #714 ouverte par le veilleur, nocturne
rouge trois nuits de suite (runs 46715141158, 46997083150, 47254155177). Accord
pour corriger, **sans ticket** par arbitrage de Christophe : « corrige sans
perdre de temps ».

## Constat

Seule l'étape « Verdict de l'audit des dépendances » échoue. Le reste du
nocturne 124 est vert : 227 mutations détectées sur 227, 17 sur 17 pour les
contrôles textuels. C'était le premier passage des mutations sur le code
refondu du 22 novembre, attendu par le journal précédent : acquis.

| Paquet | Installé | Avis | Corrigé en |
|---|---|---|---|
| `cross-spawn` | 7.0.6 | GHSA-ghv9-86vm-4v8m (critique), GHSA-m6qr-m48x-3xhh (élevé), sous Windows seulement | 7.1.0 |
| `minimatch` | 11.0.3 | GHSA-cf2h-pxjq-68xw (élevé), GHSA-c859-jr93-m5j4 et GHSA-hqmv-qgp3-jx75 (modérés) | 11.0.8 |

Chaînes : `eslint` et `prisma > @prisma/dev > foreground-child` pour
`cross-spawn`, `eslint` et ses plugins pour `minimatch`. Avis parus du 1er au
4 décembre. Exposition en production faible (outillage, serveur Linux, aucune
entrée client), mais LS-258 exige l'audit à zéro.

## Fait

- Override `cross-spawn` à `^7.1.2`, sans franchir la majeure 8.0.0.
- Override `minimatch` monté de `^11.0.1` à `^11.0.10` : la plage existante
  autorisait la correction, mais le verrou restait sur 11.0.3.
- Motifs écrits dans `comments.overrides` de `package.json`.

## Preuves (Node 22.23.2)

- `npm audit` : `found 0 vulnerabilities`.
- `npm ls` : `cross-spawn@7.1.2` et `minimatch@11.0.10` partout.
- `prisma validate` et `prisma generate` passent. `prisma migrate status` non
  rejoué, base locale arrêtée ; la CLI Prisma consomme `cross-spawn` par
  `@prisma/dev`, pas par la migration.
- `npm run lint` passe, et ESLint lit encore les fichiers : un `var` injecté
  par l'entrée standard donne `no-var`, 1 erreur. Un lint vert après une
  montée de `minimatch` pourrait venir d'un motif qui ne retient plus aucun
  fichier.
- `type-check`, `verifier-regles.sh` et `build` passent. Les deux
  avertissements Edge Runtime sur `src/lib/journal.ts` sont antérieurs, aucun
  fichier source touché.

## Déploiement

PR #715 fusionnée en rebase, image publiée, puis « Déployer en production »
avec l'accord de Christophe (run 47290110900) : `9af0923` vers `d06ecc4`,
lune-soleil.fr, smartplanning.fr et analytics.smartplanning.fr à 200. Les
paquets touchés relèvent de l'outillage, le déploiement referme seulement
l'écart entre `main` et la production.

## Search Console, LS-334

Relevé fait par Claude dans le navigateur de Christophe, rapport « Fiches de
marchand », mise à jour Google du 3 décembre : `deliveryTime` manquant sur
**0 élément**, validation « Sans objet » ; `hasMerchantReturnPolicy` et
`shippingDetails` à 0, « Réussi » ; 3 fiches valides, 0 non valide.
Commentaire 19596 sur LS-334.

## Dérives

- CI de la PR #715 rouge au contrôle 9a : `docs/DEVELOPPEMENT.md` annonçait
  « dix overrides » pour onze. Compte corrigé, et le piège du verrou y est
  écrit. `verifier-config-claude.sh` n'avait pas été rejoué en local avant
  le premier push.
- `npm audit fix --dry-run` refusait de tourner sous Node 26 (`engines`),
rejoué après `nvm use`.

## État des tickets

- Aucun ticket, arbitrage de Christophe.
- #714 à fermer au premier nocturne vert.
- LS-334 : soldée côté Google, plus rien en attente.

## Prochaine étape

Nocturne suivant vert, puis fermer #714.
