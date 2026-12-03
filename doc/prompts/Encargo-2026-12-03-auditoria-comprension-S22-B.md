# Encargo: auditoría de comprensión de la práctica B de la sesión 22 (VIF con hprice2) (03-12-2026)

Lee primero `doc/prompts/Encargo-2026-12-03-auditoria-comprension-S22-comun.md` y síguelo entero:
reglas, material, la pregunta, qué buscar, contexto y formato del informe. Este fichero añade lo
específico de la práctica B.

## Qué se audita

`org-pract/S22-Prct-B-hprice2-vif.org`, con sus salidas en `org-pract/S22-Prct-B-hprice2-vif/` y su
guion en `org-pract/guiones/S22-Prct-B-hprice2-vif.inp`. PDF de 9 páginas.

## Zonas tocadas desde la auditoría anterior

Esta práctica ha cambiado poco: un barrido de verbos el 02-12 y la página de un enlace el 03-12.
Lee la práctica entera con el mismo cuidado, y comprueba además estas líneas: 100, 109, 123, 178,
214, 254, 286, 295, 324, 386–387 y 390.

## Comprobaciones específicas

1. En las líneas tocadas se sustituyeron verbos coloquiales por otros («se divide la longitud de la
   parte propia», «disminuye», «depende de»). Comprueba que ninguna sustitución ha cambiado el
   sentido de la frase ni la ha dejado falsa, y que la frase sigue concordando con la cifra a la que
   acompaña.
2. Respuesta 5: la restricción `100*b[nox] + 18*b[lnox] = 0`. Ejecútala con `gretlcli` en español y
   comprueba qué contrasta y qué $F$ da, y lo que el texto afirma de la versión con decimales.
3. Línea 324: el enlace a la actividad 2 de la práctica A debe llevar a la página 5 de su PDF.
4. La práctica C ha cambiado mucho el 03-12 (los datos son un solo coche; actividad 7 nueva).
   Comprueba que lo que la práctica B anuncia o da por hecho de la C, si algo, sigue siendo cierto.

## Qué entregas

Informe en `doc/prompts/Informe-2026-12-03-auditoria-comprension-S22-B.org`.

## Aplicado

03-12-2026, Claude (Opus 5.5), sesión de Claude Code. Informe en `doc/prompts/Informe-2026-12-03-auditoria-comprension-S22-B.org`. Recuento: 0 graves, 1 medio (B-1, el factor 9 frente al 8,7), 7 leves (B-2 a B-8); tres incoherencias con A, C y la lección 14, que remiten a B-1, B-5 y B-7. Ninguna práctica, lección ni guion editados; sin commits.

03-12-2026, decisiones del autor sobre el informe, aplicadas por Fable en la sesión principal. B-1: opción (a), frase al final de la actividad 4 que distingue el 8,7 del 9,10. Leves B-2 a B-8 en bloque, como proponía el informe, salvo B-4, que se aplica sin la cifra $R_j^2=0{,}09$ (daría la respuesta de la pregunta 1). B-2 verificado en Gretl por Fable (con punto decimal la línea «Restricción:» muestra `b[nox]b[lnox] = 0`; con coma decimal da F(1,502) = 53,80). Guion y salidas sin cambios (comparadas con `diff`); PDF en 9 páginas con los mismos comienzos de actividad. Aviso al banco: punto 13 de `Encargo-2026-12-03-qbank-S22-un-coche.md`. Sin commitear ni desplegar.
