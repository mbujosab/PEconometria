# Encargo: auditoría de comprensión de la lección 15 (modelos con logaritmos) (04-12-2026)

Trabaja en español. NO edites ninguna lección ni práctica: solo lees y escribes un informe.

## Qué hay que auditar

La lección 15, entera:

- `org-lessons/S23-Lecc15.org` (783 líneas).
- Su figura, que el alumno ve en el documento: `org-lessons/img/S23-Lecc15/NubeNox_fila.png`. Ábrela.
  El código que la genera está en `org-lessons/img/S23-Lecc15/figuras-S23-Lecc15.org`.

Cada apartado del `.org` tiene dos capas. El texto bajo el encabezado de primer nivel (`* Título`)
es la transparencia: el guion que el profesor proyecta y comenta en clase. El texto bajo el
encabezado de tercer nivel con el mismo título (`*** Título`) son los apuntes: la explicación
completa que el alumno lee por su cuenta. Audita las dos capas, y también las doce preguntas de
repaso con sus respuestas (líneas 495–767). La sección final «* COMMENT ipynb y slides» no se
publica: ignórala.

## La pregunta

¿Entenderá un estudiante esta lección leyendo los apuntes por su cuenta, de principio a fin? El
autor pide que cada frase se exprese con claridad y corrección, para que el alumno pueda
entenderlo todo.

Lee como ese estudiante: segundo o tercer curso de un grado de Economía, ha seguido el curso hasta
la lección 14 inclusive (contrastes $t$ y $F$, colinealidad) y ha hecho las prácticas hasta la
sesión 22. No ha visto la lección 16 ni las prácticas de las sesiones 25 y 26. No conoce la jerga
econométrica más allá de lo que el curso le ha dado. Sabe derivar y conoce el logaritmo y la
exponencial del bachillerato, pero no los usa con soltura.

Lo que el curso le ha dado está en `org-lessons/` (`S01-Lecc01.org` a `S21-Lecc14.org`; las más
citadas desde la lección 15 son la 5, la 8, la 9, la 10, la 11, la 12, la 13 y la 14) y en el
apéndice `org-lessons/Apendice-geometria.org`. Cuando la lección diga «la lección N», «como se vio»
o remita a una práctica, abre ese fichero y comprueba que allí está lo que se le atribuye, con el
mismo nombre y la misma notación. Consulta esos ficheros siempre que necesites saber si un término
o un símbolo ya se le ha explicado, en lugar de suponerlo.

Busca, en concreto:

1. Pasos que el texto da por sabidos y el alumno no sabe: un término o un símbolo usados sin
   definición ni remisión (por ejemplo «en niveles», «forma funcional», «semielasticidad»,
   «tanto por uno», «parte propia», «sección cruzada», «convexa»), o una remisión que no lleva a
   donde dice o que atribuye a otra lección algo que esa lección no dice.
2. Frases que no se entienden a la primera lectura: referentes sin antecedente claro («esta
   cantidad», «esa tabla», «lo mismo», «esa idea»), frases o párrafos demasiado largos,
   afirmaciones que el alumno no puede comprobar con lo que tiene delante, identidades o
   aproximaciones enunciadas sin la condición bajo la que valen.
3. Errores de contenido: afirmaciones estadísticas, algebraicas o económicas falsas o imprecisas.
   Rehaz cada derivación paso a paso (la aproximación $\log(1+p)\approx p$ y el cálculo exacto en
   cada una de las cuatro formas; la elasticidad de cada forma; el modelo restringido de
   Cobb–Douglas; la mediana y la esperanza de $e^{U}$; lo que se afirma del cambio de unidades).
   Di en el informe cuáles has rehecho.
4. Cifras. Recalcula cada número de la lección a partir de los demás que la lección da, y cotéjalo
   con la salida del guion `org-lessons/img/S23-Lecc15/S23-Lecc15-cifras.inp`. Ejecútalo con
   `gretlcli -b` en una COPIA dentro de `/tmp/claude-1000/s/149841530048/scratchpad/agente-l15/`
   (créalo), nunca en su carpeta. Atiende en particular a las cuentas escritas con operandos
   redondeados cuyo resultado no coincide con el que el texto da. Si para una cifra no encuentras
   salida, dilo; no la des por buena ni por mala.
5. Figura frente a texto: que cada recta, curva, color y cifra que el texto y el pie nombran esté
   en la figura, que lo que el texto dice que se ve se vea, y que la figura no muestre nada que el
   texto no explique.
6. Incoherencias internas: entre los apuntes y su transparencia (una dice algo que la otra
   contradice, o la transparencia usa un símbolo que los apuntes no definen), entre apartados (la
   misma cosa nombrada de dos maneras, el mismo símbolo con dos sentidos, dos afirmaciones de
   distinta fuerza sobre lo mismo), y entre la lección y las lecciones anteriores.
7. Preguntas de repaso y respuestas: si cada pregunta se puede contestar con lo que la lección ha
   dado; si la opción marcada como correcta lo es y es la única; si la explicación de la respuesta
   contesta lo que se pregunta y coincide con el texto actual de la lección.

No hagas una revisión de estilo general ni propongas reescribir lo que se entiende. Si una
derivación es falsa o le falta un paso, señálalo con tu comprobación; no propongas reorganizar la
lección. Sé estricto con lo que es un problema real para el alumno y deja fuera las preferencias.

## Contexto para no señalar falsos problemas

- Audita el `.org`. El PDF y el HTML de `org-lessons/` están compilados, pero la fuente es el `.org`.
- NO abras `doc/prompts/Informe-2026-11-23-auditoria-L15.org`,
  `doc/prompts/Informe-2026-11-23-auditoria-comprension-L15.org`,
  `doc/prompts/Revision-2026-10-07-L15.org` ni `doc/prompts/Informe-2026-12-04-auditoria-L15.org`:
  son lecturas anteriores o paralelas y se quiere una lectura no condicionada por ellas.
- Las transparencias son escuetas a propósito: son el guion de la clase y la explicación completa
  está en los apuntes. Que una transparencia no explique algo no es un hallazgo si los apuntes del
  mismo apartado lo explican. Sí lo es que contradiga a los apuntes o use un símbolo que la lección
  no ha definido.
- La lección anuncia las lecciones 16 y 17. Este curso alguna no se imparte; esos anuncios se dejan
  como están.
- Decisiones del autor que no se reabren: $\hat y$ es el ajuste en niveles en la tabla de
  elasticidades y la previsión del logaritmo en «Previsión» (el texto lo avisa); la cautela de
  Cobb–Douglas usa $V$ para el término de error del modelo empírico; «$E[\,Y\mid\boldsymbol X\,]$
  evaluada en ese barrio»; con `hprice2` se escribe `price` cuando se le aplica media, mediana o
  esperanza, porque el dato de cada barrio ya es un precio mediano; los ejemplos del nivel-log usan
  casas de 1000 y 4000 pies cuadrados aunque el rango observado sea 1171–3880.
- Las reglas de redacción del curso están en `doc/prompts/GuiaDeEstilo.org`, por si quieres saber
  por qué algo está escrito de cierta manera. Algunas que afectan a esta lección: las decisiones de
  un contraste no se enuncian de forma tajante y llevan su nivel; las hipótesis son sobre
  coeficientes, no sobre regresores; la lectura de un coeficiente no usa verbos causales («a un año
  más de educación le acompaña…»), salvo con la superficie y el precio de una vivienda; la
  constante es uno de los regresores; la esperanza condicional se escribe en cursiva,
  $E[\cdot\mid\boldsymbol X]$, y la no condicional en redonda, $\mathrm E(\cdot)$; media se dice de
  datos y esperanza de variables aleatorias; un $t$ no se escribe como cociente de valores
  redondeados. Un incumplimiento de estas reglas sí es un hallazgo (leve, salvo que confunda).

## Qué entregas

Escribe el informe en `doc/prompts/Informe-2026-12-04-auditoria-comprension-L15.org` (org-mode, en
español). Modelo de formato: `doc/prompts/Informe-2026-11-27-auditoria-comprension-L14-sin-contexto.org`
(mira solo su estructura). Contenido:

- Un apartado «Veredicto»: si un alumno entiende la lección sola, los obstáculos principales si los
  hay, y el recuento de hallazgos por gravedad.
- Un apartado «Hallazgos», ordenados de más a menos grave y numerados (G1…, M1…, L1…). Gravedad:
  grave = el alumno no puede seguir o aprende algo falso; media = se atasca o malentiende; leve.
  Cada hallazgo con: las líneas, la frase o la fórmula citadas literalmente, por qué es un problema
  para ese alumno, qué has comprobado (la cuenta rehecha, la salida cotejada, el fichero y la línea
  de la lección anterior consultada) y una corrección concreta propuesta en una o dos frases.
  Distingue siempre lo comprobado de lo que es una apreciación tuya.
- Un apartado «Comprobado sin hallazgo»: la lista de derivaciones rehechas, cifras cotejadas y
  remisiones seguidas que han resultado correctas, para que se sepa qué se ha mirado.

Al terminar, resume: el veredicto, el número de hallazgos por gravedad y los graves y medios en una
línea cada uno, con su línea del fichero.
