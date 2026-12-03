---
adr: ADR-0002
title: Revue et fusion
status: accepted
revision: 1
supersedes: []
traits:
  review:
    by: maintainer
    approvals: 1
---

# Revue et fusion

## Context

Un agent peut ouvrir une PR, la relire et la fusionner seul. Qui a le dernier
mot est une décision d'organisation, pas un réglage technique.

## Decision

Nous recommandons `by: maintainer` et `approvals: 1` : une personne relit, et
seul un mainteneur fusionne.

Ce dépôt retient `by: maintainer` et `approvals: 1`, valeurs adoptées de la
recommandation de la track : il n'avait encore aucune pratique propre à observer.

## Consequences

Aucun changement n'arrive sur la branche principale sans regard humain.
