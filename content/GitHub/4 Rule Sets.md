---
title: Rule Sets
tags:
  - Github
noteOrder: "4"
draft: false
---
# Regla para proteger el `main`
---
Para evitar hacer `git push` directo al `main` es posible configurar una serie de reglas; obligando siempre a pasar por un **PR**, lo ideal en GitHub es configurar un **Ruleset**.

Los **Rulesets** funcionan en repositorios privados gratuitos y te permiten bloquear cambios directos sin bloquear tus propios merges por PR.

## 1. Crea el nuevo ruleset
Entra a tu repositorio privado, haz clic en Settings > Rulesests > Rulesets.
Verás la pantalla de _Rulesets_ con el botón verde **New ruleset** > New branch ruleset.
![[Ruleset_1.png]]
## 2. Configura la nueva Ruleset
Escribe un *Rulset Name* como: `Proteger main` y cambia el estado de *Enforcement status* de **Active**.

En la sección Target branches, haz clic en Add target y selecciona Include default branch (esto aplica la regla automáticamente a `main`). Aparecerá la etiqueta `Default` o `main` en la lista de ramas objetivo.
![[Ruleset_2.png]]

Baja hasta **Branch rules** y marca las siguientes casillas:
- **Restrict deletions:** Evita borrar `main` por error.
- **Require a pull request before merging:** Obliga a que todo cambio entre mediante PR. Despliega esta opción y deja **Required approvals** en `0` si trabajas solo (GitHub no permite aprobar tus propios PRs).
- **Block force pushes:** Impide reescribir el historial de `main` con `git push --force`.

Guardar los cambios.

El ruleset debe aparecer listado como _Active_ en tu repositorio y cualquier intento de hacer `git push origin main` desde tu terminal será rechazado por GitHub.