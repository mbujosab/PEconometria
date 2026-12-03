# Parte común de los cuatro encargos de auditoría de comprensión de la sesión 22 (03-12-2026)

Este fichero no se ejecuta solo. Lo leen los cuatro encargos
`Encargo-2026-12-03-auditoria-comprension-S22-A.md`, `…-S22-B.md`, `…-S22-C.md` y `…-S22-D.md`, uno
por práctica. Cada encargo dice qué práctica se audita, qué zonas se han tocado y dónde se escribe
el informe; aquí está lo que comparten.

## Reglas

Trabaja en español. NO edites ninguna práctica, lección ni guion: solo lees y escribes un informe.
No hagas commits ni toques git.

No abras ningún informe ni encargo de `doc/prompts/` cuyo nombre contenga `S22`, `L14` o `qbank`,
salvo este fichero y el encargo de tu práctica. Hay auditorías anteriores de estas prácticas (27-11),
ya aplicadas, y avisos al banco de preguntas que resumen los cambios: la lectura tiene que ser
independiente de todo eso. Además de esos dos ficheros, de `doc/prompts/` solo puedes abrir
`GuiaDeEstilo.org` y el modelo de formato que se cita al final.

Audita los ficheros tal como están en el directorio de trabajo. Los PDF y HTML compilados están
junto a los `.org`.

## Material

Las cuatro prácticas de Gretl de la sesión 22 (colinealidad):

- `org-pract/S22-Prct-A-colinealidad-montecarlo.org`
- `org-pract/S22-Prct-B-hprice2-vif.org`
- `org-pract/S22-Prct-C-ramanathan-coches.org`
- `org-pract/S22-Prct-D-hprice1-tasacion.org`

Las salidas de Gretl que cada práctica incluye con `#+include:` están en el directorio del mismo
nombre sin extensión (ficheros `.txt` y `.png`). Léelas y abre las figuras: el alumno las ve en el
documento. Los guiones completos están en `org-pract/guiones/S22-Prct-*.inp`. La sección
«* COMMENT Banco de preguntas de reserva» de cada práctica no se publica: ignórala.

Auditas una sola práctica, la de tu encargo, pero lee las otras tres para juzgar la coherencia
entre ellas.

## La pregunta

¿Entenderá un estudiante esta práctica leyéndola por su cuenta, después de las anteriores de la
sesión (orden A, B, C, D)?

Lee como ese estudiante: segundo o tercer curso de un grado de Economía, con poca base matemática,
ha seguido el curso hasta la lección 14 inclusive (contraste $t$, intervalo de confianza, contraste
$F$, colinealidad) y ha hecho las prácticas hasta la sesión 20. NO ha visto las lecciones 15 y 16.
No conoce la jerga econométrica más allá de lo que el curso le ha dado, NO ha programado nunca, y
usa Gretl solo desde este curso.

Lo que el curso le ha dado está en `org-lessons/` (`S01-Lecc01.org` a `S21-Lecc14.org`; la lección
de esta sesión es `S21-Lecc14.org`, y el apéndice citado es `org-lessons/Apendice-geometria.org`) y
en las prácticas anteriores de `org-pract/` (S04 a S20). Consulta esos ficheros cuando necesites
saber si un término, un símbolo o un comando ya se le ha explicado, en lugar de suponerlo. En las
lecciones, el texto bajo `* Título` es la transparencia y el texto bajo `*** Título` son los apuntes.

Busca, en concreto:

1. Pasos que el texto da por sabidos y el alumno no sabe: un término, un símbolo, un comando o una
   opción de Gretl usados sin explicación ni remisión, o una remisión que no lleva a donde dice.
   Para cada remisión a una lección, a una práctica o al apéndice, abre el destino y comprueba que
   allí está lo que se le atribuye, con el mismo nombre y la misma notación. Comprueba todos los
   enlaces: que el ancla del HTML existe (`CUSTOM_ID` en el `.org` de destino) y que la página
   `#page=` del PDF es la del pasaje o la actividad citados (usa `pdftotext -f N -l N`). Comprueba
   también los enlaces que llegan a tu práctica desde las lecciones, desde otras prácticas y desde
   `index.org`.
2. Frases que no se entienden a la primera lectura: referentes sin antecedente claro («ello», «esa
   diferencia», «lo mismo», «los demás»), frases demasiado largas, afirmaciones que el alumno no
   puede comprobar con lo que tiene delante.
3. Saltos entre el código, la salida y el comentario: algo que el texto dice que se ve en la salida
   y no se ve (o se ve con otra cifra u otro rótulo); una línea de código que el texto no explica;
   una salida que nadie comenta; una cifra del texto que no coincide con la salida. Comprueba las
   cifras una a una contra los `.txt`, y recalcula las que el texto deriva de otras (cocientes,
   raíces del VIF, $1/(1-R_j^2)$, estadísticos $t$, cuadrados, porcentajes, intervalos, identidades).
4. Si un alumno que no ha programado puede saber cómo se ha calculado cada número de una tabla o de
   una línea de salida sin tener que interpretar el código: que el texto lo diga con palabras o con
   una fórmula.
5. Coherencia con la lección 14: el mismo objeto con el mismo nombre («parte propia», «regresión
   auxiliar», «factor de inflación de la varianza (VIF)», los títulos de los apartados que las
   prácticas citan), las mismas cifras para los mismos modelos, y ninguna afirmación de la práctica
   que choque con lo que la lección dice.
6. Contradicciones entre las cuatro prácticas (la misma cosa nombrada de dos maneras, una
   afirmación que choca con otra), y dentro de la tuya entre el cuerpo, los objetivos, las preguntas
   y las respuestas. Busca los sitios donde una frase nueva convive con una frase vecina, una
   pregunta o una respuesta que siguen diciendo lo de antes.
7. Errores de contenido: afirmaciones estadísticas, algebraicas, geométricas o econométricas falsas
   o imprecisas, e identidades enunciadas sin la condición bajo la que valen.
8. Sitios donde el alumno previsiblemente se atascará al ejecutar el guion en Gretl. Ejecuta el
   guion de tu práctica con `gretlcli -b` sobre una copia en un directorio temporal fuera del
   repositorio (no escribas nada en `org-pract/`) y compara sus salidas con los `.txt`. Comprueba
   también que el `.inp` coincide con los bloques de código del `.org`.
9. Preguntas de interpretación y sus respuestas: si la pregunta se puede contestar con lo que la
   práctica ha dado, y si la respuesta contesta lo que se pregunta.

No hagas una revisión de estilo general ni propongas reescribir lo que se entiende. No propongas
cambios en las matemáticas de las lecciones. Sé estricto con lo que es un problema real para el
alumno y deja fuera las preferencias.

## Contexto para no señalar falsos problemas

- La práctica D usa una variable que vale 0 o 1 y la A una simulación de Montecarlo; las dos cosas
  se han usado o explicado en prácticas anteriores o en el propio texto. Comprueba dónde antes de
  señalarlo.
- En la práctica A, la correlación de los vectores sorteados (columna `corr`) no coincide con el ρ
  elegido, y por eso los VIF de su tabla no son los de la tabla de la lección 14. Es deliberado y el
  texto lo dice. «El mundo artificial» se usa también en la práctica A de la sesión 16 y se deja.
- Las prácticas anuncian lecciones posteriores (15 y 16). Este curso alguna no se imparte; esos
  anuncios se dejan como están.
- Las prácticas son tutoriales de Gretl: cada bloque de código va precedido de la descripción de sus
  comandos y seguido de su salida y de un «Lo que debe observar» con cifras. Un comando ya explicado
  en una práctica anterior puede ir solo con un enlace a esa actividad. Los hiperenlaces solo van en
  la primera mención de cada destino dentro de un apartado.
- El guion completo añade a algunas órdenes opciones para guardar las salidas y los gráficos
  (`outfile`, `--output=`, `--plot=`) y un `printf "%s", readfile(...)` tras cada `end outfile`; el
  texto lo dice. No es una discrepancia entre el `.inp` y el bloque que se muestra.
- El nombre del fichero de la práctica C (`…-ramanathan-coches`) no se cambia.
- Las reglas de redacción del curso están en `doc/prompts/GuiaDeEstilo.org`. Algunas que afectan a
  estas prácticas: el curso no dice que un contraste o un intervalo sean «compatibles» con un valor;
  al leer una salida concreta se dice «se rechaza / no se rechaza al nivel α»; las hipótesis son
  sobre coeficientes, no sobre regresores; la constante es uno de los regresores; la geometría
  (ángulo, proyección, ortogonal) se aplica a vectores de datos, no a listas de variables
  aleatorias; condicionar no es fijar; «muestra» son los datos y «muestra aleatoria» la lista de
  variables aleatorias; «media» es de los datos, «valor esperado» de una variable aleatoria;
  $\widehat\beta$ debe decir en cada uso si es el estimador o la estimación; el curso dice «$R^2$
  ajustado» («corregido» solo como rótulo de Gretl); los grados de libertad son «del residuo» y «del
  ajuste»; el texto no usa lenguaje coloquial ni personifica; se mide, se divide o se acorta la
  /longitud/ de la parte propia, no la parte propia; un coeficiente «se estima con precisión», no
  «se mide»; los números que el texto nombra tienen que estar en la salida o figura a la que
  acompañan, o en la práctica o lección que cita. Un incumplimiento de estas reglas sí es un
  hallazgo (leve, salvo que confunda).

## Qué entregas

Escribe el informe en el fichero que indica tu encargo (org-mode, en español). Modelo de formato:
`doc/prompts/Informe-2026-11-18-auditoria-comprension-S18.org` (mira solo su estructura). Contenido:

- Un párrafo inicial con el estado leído (fecha y hora de los ficheros) y la lista de lo comprobado
  de forma sistemática sin hallazgo (cifras cotejadas, enlaces seguidos, guion ejecutado, las
  comprobaciones específicas del encargo), para que se sepa qué se ha mirado.
- Un apartado «Veredicto»: si un alumno entiende la práctica sola, cuál es el obstáculo principal si
  lo hay, y el recuento de hallazgos por gravedad.
- Los hallazgos, numerados con la letra de la práctica (A-1, A-2, …), ordenados de más a menos
  grave, y un apartado final de incoherencias con las otras tres prácticas y con la lección 14. Cada
  hallazgo con: gravedad (grave = el alumno no puede seguir o aprende algo falso; media = se atasca
  o malentiende; leve), el fichero y la línea, la frase o el código citados literalmente, por qué es
  un problema para ese alumno, qué has comprobado, y una corrección concreta propuesta en una o dos
  frases. Marca con «(zona tocada)» los hallazgos que caigan en las líneas que lista tu encargo.
- Distingue siempre lo que has comprobado (una cifra cotejada contra la salida, un comando buscado
  en las prácticas anteriores) de lo que es una apreciación tuya.

Al terminar, resume en el chat: el veredicto, el número de hallazgos por gravedad, los graves y
medios en una línea cada uno, con fichero y línea, y lo que no hayas podido comprobar. Rellena
después el apartado «Aplicado» de tu encargo (fecha, quién, fichero del informe y recuento).
