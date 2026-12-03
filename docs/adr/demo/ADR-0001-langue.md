---
adr: ADR-0001
title: Langue de travail
status: accepted
revision: 1
supersedes: []
instructions:
  - Write documentation, commit messages and comments in the language of localization.language.
  - Restate each idea in that language; do not translate an English sentence word for word.
traits:
  localization:
    language: french
---

# Langue de travail

## Context

Sans langue écrite, chaque agent choisit la sienne, et une même page mélange
deux langues. Quand la langue est écrite mais pas la manière, l'agent traduit
l'anglais mot à mot.

## Decision

Nous recommandons `language: french`. Une équipe qui publie pour un public
international peut choisir `english`.

Ce dépôt retient `language: french`, valeur adoptée de la recommandation de la
track : il n'avait encore aucune pratique propre à observer.

## Consequences

Les agents écrivent dans une seule langue, sans calques.
