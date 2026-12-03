# ontrack-demo

Dépôt de démonstration d'[ontrack](https://github.com/trivoallan/ontrack) : on y
voit comment une track installe des conventions sous forme d'ADR, et comment le
dépôt statue dessus.

## Contenu

- `docs/adr/demo/` : les ADR de la track `demo`, toutes acceptées.
  - ADR-0001 : langue de travail (français) ;
  - ADR-0002 : revue et fusion (une approbation, fusion par un mainteneur) ;
  - ADR-0003 : README obligatoire.
- `AGENTS.md` : les consignes destinées aux agents, générées à partir des ADR
  décidées. Ne pas la modifier à la main : relancer `npx ontrack apply`.

## Utilisation

Les dépendances pointent vers des archives locales
(`../trivoallan-ontrack-0.8.0.tgz` et `../ontrack-demo-0.1.0.tgz`) : elles
doivent se trouver dans le dossier parent avant `npm install`.

```sh
npm install
npx ontrack check    # vérifie les ADR décidées
npx ontrack review   # statue sur une ADR encore proposée
npx ontrack apply    # régénère AGENTS.md
```

## Contribuer

`main` est protégée : toute modification passe par une pull request, relue
puis fusionnée par un mainteneur.
