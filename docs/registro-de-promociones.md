# Registro de promociones · Villa Nube

> Tu evidencia de la Clase 10. Una fila por cada cambio que intentaste llevar a un entorno, **incluidos los que rechazaste o revertiste**. Mira el ejemplo en `clases/clase-10/ejemplos/registro-de-promociones-ejemplo.md` del curso.

**Repositorio:** https://github.com/djescalante/villa-nube-entrega
**Ensayado con:** ☑ mi minikube  ☐ Codespaces  ☐ salidas guardadas (`ejercicios/salidas/`)

## 1 · Las promociones

| # | Versión | Entorno | ¿Qué pasó en Argo CD? (sincronía y salud) | ¿Qué dijeron las pruebas (P1 a P4)? | Decisión | Commit |
|---|---|---|---|---|---|---|
| 1 | 1.0.0 | desarrollo y produccion | Synced · Healthy (desarrollo en 18 s; pods 1/1 y 2/2) | Produccion: 5 pasaron, 0 fallaron | Primer sync | `0116ca6` |
| 2 | 1.2.0 | desarrollo | Synced · **Healthy** | Desarrollo: 2 pasaron, 2 fallaron. P3 `POST /solicitudes → 500`; P4 `500` (se esperaba 422) | ☐ Aprobar ☑ **Rechazar** produccion | `1ab859b` (solo desarrollo) |
| 3 | 1.1.0 | desarrollo | Synced · **Degraded** en 57 s (pod nuevo 0/1: «Falta la variable CANAL_ATENCION»); el pod 1.0.0 siguió atendiendo. Con el arreglo en Git: Synced · Healthy en 9 s | Tras el arreglo: 5 pasaron, 0 fallaron (version 1.1.0) | Promover sin workflow + arreglo de configuración en Git | `a20afa3` → `17e1f79` |
| 4 | 1.1.0 | produccion | Aprobada → Synced · **Degraded** en 81 s (faltaba CANAL_ATENCION en produccion). Con el arreglo: Synced · Healthy en 54 s | Durante el Degraded: 5 pasaron, 0 fallaron con la 1.0.0 (maxUnavailable: 0 + readiness). Después: 5 de 5 | ☑ Aprobar (y arreglar la configuración que faltaba) | `707c4b2` → `a6c70b1` |

## 2 · La aprobación

- ¿Quién estaba en la lista de revisores de `produccion`? djescalante (Required reviewers, sin *Prevent self-review*)
- ¿Qué miraste **antes** de aprobar o rechazar? `bash scripts/probar-entorno.sh desarrollo`: P1 y P2 pasaban (por eso Argo CD decía *Healthy*), pero P3 y P4 daban 500
- Copia el mensaje del commit de producción (o la línea de la ejecución rechazada): ejecución https://github.com/djescalante/villa-nube-entrega/actions/runs/50488461426, «Promover a produccion» rechazada: «en desarrollo P3 (radicar) da 500 y P4 da 500. Argo CD decía Healthy, pero ningún ciudadano puede radicar». Producción siguió en 1.0.0

## 3 · Volver atrás

- ¿Qué commit revertiste? ¿Cuánto tardó Argo CD en dejar el entorno como antes? `1ab859b` (1.2.0 a desarrollo) con el revert `8716009`. Unos 55 s: depende de cada cuánto Argo CD revisa Git (hasta 30 s) más el arranque del pod
- ¿Qué **no** se devuelve con un `git revert`? (piensa en la versión 2.0.0 de la Clase 6) Los **datos**. La 2.0.0 cambia el nombre de una columna en la base de datos: el revert vuelve a la imagen 1.0.0, pero la columna sigue con el nombre nuevo y la 1.0.0 no la encuentra. Los cambios de datos necesitan su propio plan para volver atrás

## 4 · El cambio a mano

- ¿Qué cambiaste con `kubectl` y qué hizo Argo CD? `kubectl scale --replicas=5` en produccion: Argo CD lo devolvió a 2 en 1 s. `kubectl set image ... villa-nube:1.0.0`: a los 25 s ya estaba otra vez en 1.1.0 (sincronización `automated`). Ninguno de los dos quedó en el historial de Argo CD: no estaban en Git
- ¿En qué situación real te gustaría que Argo CD **no** deshiciera un cambio a mano? En una emergencia (p. ej. subir copias de noche ante un pico, o bajar una versión que rompe), mientras se prepara el commit. En vez de apagar el self-heal para siempre: pausarlo solo en esa aplicación, anotarlo (quién, por qué, hasta cuándo) y llevar el cambio a Git ese mismo día; o mejor, hacer el arreglo como `git revert`/commit, que Argo CD aplica en menos de un minuto
