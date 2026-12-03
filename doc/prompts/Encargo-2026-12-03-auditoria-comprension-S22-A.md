# Encargo: auditoría de comprensión de la práctica A de la sesión 22 (Montecarlo de la colinealidad) (03-12-2026)

Lee primero `doc/prompts/Encargo-2026-12-03-auditoria-comprension-S22-comun.md` y síguelo entero:
reglas, material, la pregunta, qué buscar, contexto y formato del informe. Este fichero añade lo
específico de la práctica A.

## Qué se audita

`org-pract/S22-Prct-A-colinealidad-montecarlo.org`, con sus salidas en
`org-pract/S22-Prct-A-colinealidad-montecarlo/` y su guion en
`org-pract/guiones/S22-Prct-A-colinealidad-montecarlo.inp`. PDF de 10 páginas.

## Zonas tocadas desde la auditoría anterior

Lee la práctica entera con el mismo cuidado, y comprueba además que cada frase de estas líneas es
correcta, se entiende y encaja con el texto vecino, con el código, con la salida y con las preguntas
y respuestas que tratan lo mismo: líneas 100, 102, 106, 109, 112, 115, 125, 127, 139, 192–206,
209–215, 217, 219, 228, 290, 295, 303, 329, 335, 337 y 351.

## Comprobaciones específicas

1. Actividad 1, apartado «Cómo se calcula cada columna» (nuevo, líneas 192–206). El autor lo pidió
   porque un alumno que no ha programado no podía saber cómo se calcula cada número de la tabla sin
   interpretar el código. Comprueba, columna por columna, que la definición coincide con lo que hace
   el guion (qué se calcula una vez por fila y qué con las réplicas, el divisor de `mcov`, el valor
   de $t_c$, los grados de libertad, el porcentaje), que la notación $\hat\beta_2^{(r)}$,
   $\bar\beta_2$, $\rho$, $\rho_{\boldsymbol x_2\boldsymbol x_3}$ y $\tilde{\boldsymbol x}_2$ está
   definida antes de usarse y es la de la lección 14, y que el alumno descrito puede entender cada
   entrada. Di también si, con ese apartado, sobra o falta algo en el párrafo que explica el código
   (línea 127) y en «Lo que debe observar».
2. Di si queda claro para ese alumno que los regresores se sortean una sola vez para cada ρ y solo
   la perturbación cambia de una réplica a otra, y dónde lo entiende.
3. La actividad 2 está ahora en la página 5 del PDF. Comprueba los cuatro enlaces que llegan a ella
   (`org-lessons/S21-Lecc14.org` línea 294, `org-pract/S20-Prct-A-hprice2-restricciones.org` línea
   495, `org-pract/S22-Prct-B-hprice2-vif.org` línea 324 y `org-pract/S22-Prct-C-ramanathan-coches.org`
   línea 349) y cualquier otro enlace `#page=` hacia esta práctica.
4. Actividad 2: comprueba que las tres figuras y `histogramas.txt` dicen lo que el texto afirma
   (ejes, centros, escala, correlación).

## Qué entregas

Informe en `doc/prompts/Informe-2026-12-03-auditoria-comprension-S22-A.org`.

## Aplicado

- Fecha: 03-12-2026.
- Quién: Claude (Fable 5.2), en una sesión de Claude Code, sin abrir informes ni encargos anteriores de
  `S22`, `L14` o `qbank`.
- Informe: `doc/prompts/Informe-2026-12-03-auditoria-comprension-S22-A.org`.
- Recuento: 0 graves, 3 medios (A-1, A-2, A-3) y 10 leves (A-4 a A-13), más 2 observaciones de
  coherencia (X-1 con la lección 14, X-2 con la práctica B). Diez de los trece caen en zonas tocadas.
- Nada aplicado: no se ha editado ninguna práctica, lección ni guion, y no se ha hecho ningún commit.

03-12-2026, decisiones del autor sobre el informe, aplicadas por Fable en la sesión principal. A-1: opción (a), los regresores en desviaciones con la notación de la línea 100. A-2: opción (a), columna `var(b3)` en el guion y en la tabla y cuenta completa con los tres sumandos (resuelve también A-4, A-8 y A-9). A-3: opción (a), los tres sitios (y la misma precisión de la semilla en la respuesta 1). Leves A-5, A-6 (con `tc` en el primer `printf` del guion), A-7, A-10, A-11, A-12 y A-13 (la pista se queda en la identidad), en bloque. X-2 queda para la auditoría de la práctica B. `montecarlo.txt` cambia en la primera línea y en la columna nueva; `histogramas.txt` es idéntico. Figura de la nube al 0,66 del ancho para que el PDF siga en 10 páginas, con la actividad 2 en la página 5. Aviso al banco: punto 12 de `Encargo-2026-12-03-qbank-S22-un-coche.md`. Sin commitear ni desplegar.
