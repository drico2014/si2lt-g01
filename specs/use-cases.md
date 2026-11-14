# Casos de uso

## UC-01: Liquidar siniestro

**Actor:** Liquidador (actor principal). Gerente de Siniestros y Director (actores secundarios, solo en el flujo alternativo 5a: autoriza el Gerente, o el Director si el siniestro está asignado al propio Gerente, RF-06).

**Precondición:** El siniestro está En liquidación y tiene adjuntos el informe de pericia y las fotos (RF-02).

**Flujo principal:**
1. El Liquidador selecciona un siniestro En liquidación.
2. Se ejecuta UC-02 Consultar informe y fotos de pericia (include).
3. El Liquidador registra que el siniestro está cubierto.
4. El Liquidador registra el monto calculado.
5. El sistema verifica que el monto sea numérico y que el siniestro no requiera autorización (monto mayor a $3.000.000, o robo total o incendio total sin importar el monto, RF-04).
6. El Liquidador confirma.
7. El sistema registra la cobertura y el monto, y deja el siniestro en Monto ofrecido.

**Flujo(s) alternativo(s):**
- 3a. El siniestro no está cubierto: el sistema registra que no está cubierto, deja el siniestro Rechazado y el caso de uso termina.
- 5a. El siniestro requiere autorización: se ejecuta UC-03 Autorizar monto (extend); el sistema envía la solicitud al Gerente de Siniestros, o al Director si el siniestro está asignado al propio Gerente (RF-06), y deja el siniestro En autorización. Si quien corresponde autoriza, el siniestro pasa a Monto ofrecido y el caso continúa en el paso 7.
- 5b. El monto no es numérico o está vacío: el sistema lo rechaza y vuelve al paso 4.
- 5c. El Gerente o el Director rechaza el monto: [NEEDS CLARIFICATION: el caso, el Acta 3.ª y el diagrama de estados no dicen qué ocurre (¿vuelve a En liquidación para recalcular?). Decide Diego Almirón.]

**Postcondición:** El siniestro queda con su cobertura y su monto numérico registrados, en estado Monto ofrecido; o Rechazado si no está cubierto; o En autorización si espera la autorización del Gerente o del Director.

**Relaciones con otros casos de uso:**

| Relación | Caso de uso relacionado | Tipo (include/extend) | Justificación |
|----------|--------------------------|------------------------|----------------|
| UC-01 → UC-02 | Consultar informe y fotos de pericia | include | Siempre se ejecuta: el liquidador determina la cobertura y calcula el monto con el informe (Caso 3.3). Sin informe no hay liquidación. |
| UC-03 → UC-01 | Autorizar monto | extend | Solo ocurre si el siniestro requiere autorización: monto mayor a $3.000.000, o robo total o incendio total (Caso 3.3; V2; V3; Acta 3.ª §3.6). Un siniestro que no la requiere completa la liquidación sin esto. |

Recordar (ver skill/SKILL.md): include = siempre se ejecuta como parte
del flujo, sin excepción. extend = extiende opcionalmente bajo una
condición específica, el flujo base es completo sin ella. Toda relación
sin justificación no cuenta como completa.

## Fragmentos considerados para este caso de uso

| Fragmento | Qué aporta al caso de uso |
|-----------|------------------------------|
| Caso 3.3 | El orden de los pasos: informe, cobertura, monto, autorización si corresponde y oferta al asegurado. |
| V2, V3 | El extend de la autorización y la regla de RF-04. |
| Acta 3.ª §3.6 | La regla de autorización de RF-04 v2 (más de $3.000.000, o robo total o incendio total) en el paso 5, y el flujo 5a con el Director cuando el siniestro es del Gerente (RF-06). Resuelve el importe que antes era el flujo 5d. |
| Planilla, 1014 y 1007 | El paso 5 y el flujo 5b: hoy el monto puede ser texto o estar vacío. |
| Planilla, 1022 | El flujo 5a: un incendio total de $11.200.000 con «escalar al gerente??» y sin registro de la decisión. |
| Planilla, 1008 | El flujo 5a: un incendio parcial de $3.400.000 que, con la regla nueva, requiere autorización. |
| Diagrama de estados (1.3) | Los estados y las transiciones: En liquidación, En autorización, Monto ofrecido, Rechazado. |

## Historial de cambios

| Caso de uso | Versión | Fecha | Qué cambió | Issue |
|-------------|---------|-------|------------|-------|
| UC-01 | v1 | 19/10 | Versión original. Paso 5 y flujo 5a sobre «el importe de autorización»; flujo 5d: [NEEDS CLARIFICATION: importe. Decide Diego Almirón.] | G01-6 |
| UC-01 | v2 | 02/11 | Acta 3.ª §3.6: paso 5 y flujo 5a pasan a la regla de RF-04 v2; el Director autoriza si el siniestro es del Gerente (RF-06); se elimina el flujo 5d (resuelto); el 5c incluye al Director y sigue pendiente. | G01-8 |
