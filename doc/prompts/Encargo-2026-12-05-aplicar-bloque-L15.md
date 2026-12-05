# Encargo: aplicar el bloque aprobado de la auditoría de la lección 15 (05-12-2026)

Trabaja en español. Editas un solo fichero de lección: `org-lessons/S23-Lecc15.org`. No toques
ningún otro `.org` de lecciones ni de prácticas, ni la figura, ni la Guía. NO hagas commit, push ni
despliegue.

## Contexto

El autor ha aprobado en bloque las correcciones menores de la auditoría. Están descritas, con cita y
texto propuesto, en `doc/prompts/Informe-2026-12-04-auditoria-L15.org` (apartados A a E y «Lectura
sin contexto»). Los números de línea del informe (`L15:NNN`) son del 04-12 y se han movido unas
pocas líneas: localiza siempre por la frase citada, no por el número.

En el `.org`, `* Título` es una transparencia (texto escueto, tiene límite de altura) y
`*** Título` son los apuntes del mismo apartado. Las preguntas y respuestas van de «* Preguntas de
repaso» a «* COMMENT».

Antes de escribir, comprueba que no existe `org-lessons/.#S23-Lecc15.org` (lock de Emacs: el autor
tiene el fichero abierto). Si existe, para e informa.

## Qué aplicar

Del informe, EXACTAMENTE estos puntos, con el texto que el informe propone:

- A7, A8 (las dos sustituciones), A9, A10 (tres sitios), A12 (las cuatro: frase nueva en los
  apuntes, frase de la transparencia 9, «se calculan igual», «incluida la constante»), A13.
- B1 (dos sitios), B2, B3 (dos líneas).
- C2, C4 (solo la de la línea 62), C5 (dos sitios), C7 (dos glosas), C8, C10.
- D1, D3, D4 (las dos), D5, D6, D8 (las seis), D9 (las dos), D10, D12, D13 (solo quitar
  «$e^{\Delta}-1$» como propone; no reordenar la lista), D14.
- E1, E2, E3, E4, E5, E6.

Y estos, cuyo texto exacto doy aquí porque el informe no lo fija:

- **G4** (apuntes de Cobb–Douglas): «el producto varía en la fracción $\alpha\,p$» → «el producto
  varía aproximadamente en la fracción $\alpha\,p$»; «el producto aumenta en la fracción
  $(\alpha+\gamma)\,p$» → «el producto aumenta aproximadamente en la fracción $(\alpha+\gamma)\,p$».
- **C9** (apuntes de «Nivel-log», párrafo que empieza «El modelo en niveles, =price= sobre
  =sqrft=, da $0{,}1402$»): tras «cada pie cuadrado adicional supone $140$ dólares más» añade el
  inciso « (en lo que sigue, ``pie'' es pie cuadrado)». Mira cómo quedan los dos puntos de la frase
  y, si el inciso la rompe, ponlo como frase aparte al final del párrafo anterior.
- **D7**, tres frases:
  - «una pregunta razonable (no la única: podría contrastarse cualquier otro valor que la teoría
    sugiriese) es si la elasticidad es unitaria: si un 1 % más…» → «una pregunta razonable es si la
    elasticidad es unitaria, es decir, si un 1 % más…». Y añade, como frase siguiente a la que
    termina esa pregunta: «Podría contrastarse cualquier otro valor que la teoría sugiriese.»
  - «La segunda: los datos son de sección cruzada: $25$ estados en un mismo año.» → «La segunda es
    que los datos son de sección cruzada: $25$ estados en un mismo año.» Mira cómo empieza «La
    primera» en ese párrafo y deja las dos con la misma construcción.
  - «Pero la esperanza de $e^{U}$ es mayor que $1$: los valores de $U$ por encima de cero suman al
    precio más de lo que restan los valores por debajo: con $U=0{,}3$…» → «Pero la esperanza de
    $e^{U}$ es mayor que $1$, porque los valores de $U$ por encima de cero suman al precio más de lo
    que restan los valores por debajo: con $U=0{,}3$…».
- **D11**: parte en dos párrafos (línea en blanco) el párrafo de los apuntes de «Log-log» justo
  antes de «La elasticidad no depende de las unidades de $x$ ni de $y$.», y el de los apuntes de
  «Previsión» justo antes de «La previsión de la esperanza se obtiene multiplicando». No cambies
  ninguna palabra.

## Qué NO tocar

Ya están decididos y aplicados (lista completa en el apartado «Aplicado» del informe; léelo): A1,
A2, A3, A4, A5, A6, A11, B4, C1, G1/D2, G3, G5, G6, D15, las seis frases que calificaban la
aproximación y la figura. C3 y C6 se rechazaron: no unifiques «variación»/«cambio» ni
«previsión»/«predicción». G7, G8 y G9 no llevan cambio.

Si una frase que debes sustituir ya no está como la cita el informe porque una de esas decisiones la
cambió (pasa al menos con D13, A10 en la recapitulación, C2 y C5 en el párrafo de la tabla de
apertura, y E1 en la respuesta 5), aplica el cambio pedido sobre el texto actual conservando lo ya
decidido, y anótalo. Si no puedes hacerlo sin reescribir más de lo pedido, no lo apliques y anótalo.

No reescribas nada que no esté en la lista, aunque te parezca mejorable. No cambies fórmulas ni
cifras salvo donde un punto lo pide expresamente (A8, B1, B2).

Reglas de redacción, por si dudas en un ajuste: `doc/prompts/GuiaDeEstilo.org` (frase directa, sin
incisos, sin lenguaje coloquial; la constante es un regresor; `$\mathit 1$` en el modelo
poblacional).

## Después de editar

1. Compila solo la lección: `make org-lessons/S23-Lecc15.pdf org-lessons/S23-Lecc15.html
   org-lessons/S23-Lecc15.ipynb org-lessons/S23-Lecc15.slides.html`. Comprueba con `ls -la` que los
   cuatro ficheros tienen fecha nueva (un ancla interna inexistente aborta la exportación en
   silencio).
2. Mide las transparencias: `python3 doc/tools/medir-transparencias.py 0
   org-lessons/S23-Lecc15.slides.html`. Límite 700 px. Medidas previas a tu trabajo: t0 677, t1 681,
   t2 530, t3 623, t3.2 661, t4 602, t5 631, t6 697, t6.2 545, t7 623, t8 643, t9 551, t10 682. Si
   alguna supera 700, NO recortes texto por tu cuenta: informa de cuál y por cuánto.
3. Saltos de página del PDF: `pdfinfo` para el número de páginas (antes: mira el de
   `git show HEAD:org-lessons/S23-Lecc15.pdf`) y `pdftotext -layout` para detectar páginas que
   empiecen o acaben con una línea suelta de párrafo, un título sin texto debajo o una tabla
   separada de la frase que la presenta. Solo informa; no arregles.
4. Enlaces: `python3 doc/tools/comprobar-paginas.py` (sin argumentos comprueba todo) y recoge lo que
   diga sobre enlaces `#page=` hacia o desde la lección 15.

## Qué entregas

Añade al final de `doc/prompts/Informe-2026-12-04-auditoria-L15.org` un apartado
`* Aplicado en bloque (agente, 05-12)` con: una línea por punto aplicado (identificador y, si te
desviaste del texto propuesto, cómo y por qué); los puntos no aplicados y el motivo; el resultado de
los cuatro pasos de verificación con sus cifras.

Tu respuesta final: lo mismo en breve (aplicados, desviaciones, no aplicados, medidas de
transparencias, páginas del PDF, saltos de página dudosos, enlaces).
