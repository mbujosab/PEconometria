# Encargo: auditoría de comprensión de la práctica D de la sesión 22 (tasación con hprice1) (03-12-2026)

Lee primero `doc/prompts/Encargo-2026-12-03-auditoria-comprension-S22-comun.md` y síguelo entero:
reglas, material, la pregunta, qué buscar, contexto y formato del informe. Este fichero añade lo
específico de la práctica D.

## Qué se audita

`org-pract/S22-Prct-D-hprice1-tasacion.org`, con sus salidas en
`org-pract/S22-Prct-D-hprice1-tasacion/` y su guion en
`org-pract/guiones/S22-Prct-D-hprice1-tasacion.inp`. PDF de 11 páginas.

## Zonas tocadas desde la auditoría anterior

Esta práctica ha cambiado poco: un barrido de verbos el 02-12. Lee la práctica entera con el mismo
cuidado, y comprueba además estas líneas: 102, 290, 292, 301, 355, 385 y 397.

## Comprobaciones específicas

1. En las líneas tocadas se sustituyeron verbos coloquiales por otros («la tasación sigue bien al
   precio», «procede», «indica»). Comprueba que ninguna sustitución ha cambiado el sentido de la
   frase ni la ha dejado falsa.
2. La práctica empieza (línea 100) remitiendo a la actividad 6 de la práctica C, que se ha reescrito
   el 03-12, y la práctica C tiene ahora una actividad 7 que hace la sustitución contraria y lee
   cada asignación en términos económicos. Comprueba que lo que D dice de C sigue siendo cierto, que
   el enlace lleva a la actividad (página 7 del PDF de C, ancla `ortogonalizar`), y di si D debería
   citar también la actividad 7 o si su «lectura económica directa» de la parte propia queda bien
   presentada sin ella.
3. `assess` es «la tasación», sin decir de quién. Comprueba que no queda ninguna mención de «la
   inmobiliaria» y que «el tasador» solo aparece donde la frase necesita un sujeto.
4. La regresión de `dif` sobre la constante y el contraste que se hace con ella: comprueba que el
   texto dice qué modelo restringido es y que la cifra final (el porcentaje del precio medio) se
   obtiene de la salida.

## Qué entregas

Informe en `doc/prompts/Informe-2026-12-03-auditoria-comprension-S22-D.org`.

## Aplicado

03-12-2026, hacia las 20:00, Claude (Opus 5.5). Informe en
`doc/prompts/Informe-2026-12-03-auditoria-comprension-S22-D.org`. Recuento: 0 graves, 3 medios
(D-1, D-2, D-3), 11 leves (D-4 a D-14) y 4 incoherencias leves (I-1 a I-4). Guion ejecutado con
`gretlcli -b` en un directorio temporal: salidas idénticas a las del repositorio. No se ha editado
ninguna práctica, lección ni guion, y no se ha hecho ningún commit.

03-12-2026, decisiones del autor sobre el informe, aplicadas por Fable en la sesión principal. D-1: opción (a), cuenta por sustitución como en la actividad 6 de C y remisión a la lección 14, «Qué hacer» (página 16), en la línea 290 y en la respuesta 3; fuera la remisión a la «familia ortogonal» de la lección 10. D-2: opción (a), $417/889=0{,}469=\sqrt{1-0{,}780}$. D-3: opción (a), «cada mil dólares más de tasación corresponden a mil dólares más de precio esperado (coeficiente de `assess` igual a 1)» en los dos sitios. Leves D-4 a D-14 en bloque como proponía el informe; D-12 confirmado por el autor con el libro (Wooldridge: logaritmos, sin `colonial`, cuatro restricciones); D-9 sustituye «la tasación sigue bien al precio», fijada el 02-12; D-4 remite a la actividad 7 de C y queda a confirmar cuando se aplique la auditoría de C. Lección 14, línea 421, alineada con D-5 y D-6 (sigue en 18 páginas, mismos comienzos de página). Guion y salidas de D sin cambios (comparadas con `diff`); PDF en 11 páginas con los mismos comienzos de actividad. Aviso al banco: punto 14 de `Encargo-2026-12-03-qbank-S22-un-coche.md`. Sin commitear ni desplegar.
