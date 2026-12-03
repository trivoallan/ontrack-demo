---
adr: ADR-0003
title: README
status: accepted
revision: 1
supersedes: []
check: test -s README.md
traits:
  docs:
    readme: required
---

# README

## Context

Un dépôt sans README oblige chaque nouvel arrivant, humain ou agent, à
deviner à quoi il sert.

## Decision

Nous recommandons `readme: required`. La commande `check` vérifie qu'un
README non vide existe à la racine.

Ce dépôt retient `readme: required`, valeur adoptée de la recommandation de la
track : il n'avait encore aucune pratique propre à observer.

## Consequences

`ontrack check` échoue tant que le README manque.
