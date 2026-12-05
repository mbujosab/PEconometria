# Aviso al banco de preguntas: auditoría de la lección 15 del 04/05-12-2026

Origen: auditoría frase a frase de la lección 15 (`org-lessons/S23-Lecc15.org`), decisiones del autor del 05-12 (informe: `doc/prompts/Informe-2026-12-04-auditoria-L15.org`, apartado «Aplicado»). Cambios sin commitear todavía al escribir este aviso. Revisa las preguntas del banco (`preguntas/*.json`, incluida `reserva/`) afectadas por los puntos siguientes y adáptalas; si no hay ninguna, anótalo en «Aplicado».

## Criterio nuevo: la aproximación no se califica

1. La lección ya no dice que la aproximación $\log(1+p)\approx p$ «es buena por debajo del 10 %», ni que «es mala», «no sirve» o que el cálculo exacto «es obligado». El autor: lo correcto es el cálculo exacto; cuánto error es tolerable depende del objetivo del analista y el curso no lo fija. La lección da ahora el tamaño del error: sustituir $\log(1+p)$ por $p$ lo sobrestima en un 0,5 % con $p=0{,}01$, un 2,5 % con $p=0{,}05$, un 4,9 % con $p=0{,}10$ y un 23 % con $p=0{,}5$. Busca en el banco «buena», «mala», «no sirve», «obligado», «válida», «por debajo del 10 %», «cambios pequeños», «error apreciable» junto a «aproximación», y sustituye el juicio por el tamaño del error o por la comparación de las dos cifras. Una opción cuya corrección dependa de un umbral («la aproximación vale porque el cambio es menor del 10 %») debe rehacerse.

## Preguntas de repaso de la lección

2. Pregunta 5 (nivel-log, coeficiente $-10951$, un 10 % más de contaminación): el enunciado dice ahora «…con las mismas habitaciones, tiene, con la aproximación, un precio mediano:». La opción correcta sigue siendo «Unos $1095$ dólares menor». La respuesta dice: «unos $10951\times0{,}1=1095$ dólares menos (con la aproximación; el cálculo exacto, con $\log(1{,}10)=0{,}0953$, da $1044$ dólares)».
3. Respuesta 3: «ninguna transformación de $x$» pasa a «de $X$», como en el enunciado.
4. Comentario de las preguntas: «el mismo dato da elasticidades distintas» pasa a «los mismos datos dan elasticidades distintas».

## Cuentas escritas con operandos redondeados

5. Si alguna pregunta reproduce estas cuentas, que use la forma nueva: el $t$ de la elasticidad unitaria es $(-0{,}9535+1)/0{,}1167=0{,}40$; la suma de Cobb–Douglas es $1{,}05$ con dos decimales y $1{,}051$ «con todos los decimales» (no $0{,}805+0{,}245=1{,}051$); el factor de corrección es $e^{0{,}286^2/2}=1{,}0417$ y la previsión corregida $19667$ dólares, sin escribir el producto $18879\cdot1{,}0417$ (que da $19666$). Ninguna cifra final ha cambiado.

## Términos

6. Los $R^2$ de regresandos distintos no se comparan «porque cada uno es la fracción que el ajuste recoge de la variación de su regresando, y los regresandos son distintos».
7. Con el mismo regresando (`price` sobre `sqrft` y sobre `lsqrft`) los $R^2$ sí son comparables; el mayor es el del modelo en niveles ($0{,}621$ frente a $0{,}563$) y «no basta para decidir».
8. $\mathrm E(e^{U})=e^{\sigma^2/2}$ se enuncia «con $U$ normal de esperanza cero».
9. La figura de la lección escribe «log» (antes «ln») y la curva del modelo nivel-log va con trazo discontinuo. Si alguna pregunta describe la figura por el color, añade el trazo.
10. «Variación»/«cambio» y «previsión»/«predicción» se dejan como sinónimos: no hace falta unificarlos.

## Aplicado

(lo rellena la sesión del banco)
