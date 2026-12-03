# Aviso al banco de preguntas: verbos apropiados en la lección 14 y en las prácticas de la sesión 22 (02-12-2026)

Origen: barrido de verbos hecho con el autor el 02-12 en la lección 14, en las prácticas A, B, C y D de la sesión 22 y en una frase de la práctica B de la sesión 20 (commits b89736d y siguiente). No ha cambiado ninguna cifra ni ninguna afirmación de fondo, salvo en el punto 11 (añadido el 03-12); en los demás, solo la manera de decirlas. Revisa las preguntas del banco (`preguntas/*.json`, incluida `reserva/`) que usen alguna de estas redacciones y adáptalas; si no hay ninguna, anótalo en «Aplicado».

## Preguntas de reserva de las prácticas que han cambiado

Si estas preguntas están copiadas en el banco, aplica el mismo cambio:

1. Práctica B de la sesión 22, R3 («Qué no cambia»): la opción b) dice ahora «La /longitud/ de la parte propia de =nox= se divide por 8,7 y s casi no cambia»; la opción c), «El R² disminuye mucho» (antes «cae mucho»); «Evalúa» dice «qué componente del error estándar depende de la colinealidad» (antes «responde a»).
2. Práctica C de la sesión 22, R1 («VIF y significación»): la opción b) dice «Aumenta el error estándar; …» (antes «Infla»).
3. Práctica C de la sesión 22, R3 («Predicción con colinealidad»): «Evalúa» dice «que la colinealidad afecta a las coordenadas, no al ajuste…» (antes «estropea»).
4. Práctica A de la sesión 22, R2 («Factor de la varianza»): el enunciado dice ahora «Si la correlación entre dos regresores, $\boldsymbol x_2$ y $\boldsymbol x_3$, es 0,99, la varianza de cada coeficiente, respecto a la que tendría con $\rho_{\boldsymbol x_2\boldsymbol x_3}=0$…» (antes «con ρ = 0»). En esa práctica ρ es la correlación de las variables aleatorias de las que se sortean los regresores, y $\rho_{\boldsymbol x_2\boldsymbol x_3}$ la de los vectores de datos; una pregunta del banco que use ρ para la correlación entre dos regresores de datos debería escribir $\rho_{\boldsymbol x_2\boldsymbol x_3}$, como la lección 14.

## Reglas de redacción aplicadas (por si hay preguntas con la misma redacción)

5. Lo que se mide, se divide o se acorta es la /longitud/ de la parte propia, no la parte propia: «la longitud de la parte propia de =nox= se ha dividido por 8,7», «mida la longitud de la parte propia».
6. La longitud de la parte propia «se reduce al cerrarse el ángulo» (es la longitud del regresor en desviaciones por sen θ). No «se encoge con el ángulo», que puede leerse como «cuanto mayor el ángulo, menor la longitud».
7. Un coeficiente o una combinación de coeficientes «se estima con precisión» o está «bien estimada», no «se mide» ni está «bien medida».
8. Decisiones de un contraste: «el contraste F rechaza…», «ninguno de los dos contrastes t rechaza…», no «el F rechaza» ni «el t rechaza». «Se rechaza β₂ = 0 al nivel del 5 %», no «el efecto se detecta».
9. La colinealidad «afecta a» las coordenadas y «no afecta al» ajuste; no «estropea». El VIF «indica» o «no determina»; no «dice», «avisa», «dicta» ni «decide». La raíz del VIF «multiplica» el error estándar; el error estándar «aumenta», no «se infla».
10. Fuera los verbos coloquiales o metafóricos: «sube/baja/cae» (por «aumenta/disminuye/pasa a ser»), «sale negativo» (por «es negativo»), «se queda en», «se mueve» (por «cambia» o «varía»), «se nota», «poner números» (por «cuantificar»), «miran el subespacio» (por «dependen del subespacio»), «trae consigo», «desmonta», «vertebra», «descansa en», «la esconde», «le acompañan N dólares» (por «corresponden a N dólares»), «la tasación ordena bien las viviendas» (por «sigue bien al precio»).

## Cambio de interpretación en la práctica C de la sesión 22 (03-12, commit c825573)

11. Actividad 6, «Lo que debe observar»: en el modelo de =cost= sobre =miles= y =uhatAge= (la parte propia de =age=), el coeficiente de =miles=, 53,45, ya no se describe como «el efecto de las millas sin descontar nada». La interpretación sigue siendo ceteris paribus respecto de los regresores del modelo: lo que se mantiene fijo es =uhatAge=, no =age=. Como age = a0 + a1·miles + uhatAge, con =uhatAge= fijo mil millas más implican a1 = 7,43 semanas más de edad, y 53,45 ≈ −154,6 + 28,02·7,43 es el efecto de las millas a edad fija más el de esas semanas. Una pregunta u opción del banco que diga que ese coeficiente (o el de una regresión simple) es el efecto «sin mantener nada fijo» o «sin descontar nada» debe decir qué se mantiene fijo (los demás regresores del modelo) y qué cambia con el regresor (lo que lo acompaña a través de la regresión auxiliar). Este punto sí cambia una afirmación de fondo, no solo la redacción.

## Aplicado

03-12-2026. Búsqueda en todas las preguntas del banco (`preguntas/*.json`, incluida `reserva/`) y en los constructores.

- Puntos 1 a 4: el banco no tiene copiada ninguna pregunta de reserva de S22. La única ρ entre dos regresores está en L-14-SubespacioEstableCoordenadasNo (pospuesta con lo demás).
- Punto 11: ninguna pregunta dice «sin descontar nada» ni «sin mantener nada fijo».
- Puntos 5 a 10: afectan a 8 preguntas de L-14 y aparecen también en L-11, L-12, L-13 y L-15. Decisión del instructor: no se aplican este curso, ni siquiera en L-14, para hacerlo en todas las lecciones a la vez. Anotado en el TODO.org del banco, «Para el curso 2027-28», «Verbos apropiados en todo el banco». Sin cambios en el banco.
