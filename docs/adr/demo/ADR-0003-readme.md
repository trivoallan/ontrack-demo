---
adr: ADR-0003
title: README
status: proposed
revision: 1
supersedes: []
check: test -s README.md
traits:
  docs:
    readme:
---

# README

## Context

Un dépôt sans README oblige chaque nouvel arrivant, humain ou agent, à
deviner à quoi il sert.

## Decision

Nous recommandons `readme: required`. La commande `check` vérifie qu'un
README non vide existe à la racine.

## Consequences

`ontrack check` échoue tant que le README manque.
