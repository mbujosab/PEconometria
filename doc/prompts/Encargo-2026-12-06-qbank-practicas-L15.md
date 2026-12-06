# Aviso al banco de preguntas: correcciones en las prácticas S25-B y S26-B (06-12-2026)

Tras la auditoría de comprensión del 06-12 (`Informe-2026-12-06-auditoria-comprension-S25-B.org` y `…-S26-B.org`) se han corregido las dos prácticas del laboratorio del 11-dic. Ninguna cifra de las salidas cambia. Revisar si alguna pregunta del banco sobre estas prácticas repite lo que se ha corregido:

1. S25-B, respuesta 4: el ajuste empeora poco al imponer α+γ=1 porque la suma sin restringir, 1,051, está a 1,24 errores estándar de 1 (el aumento de la SRC es 1,54 veces 𝔰²), NO por la colinealidad. La colinealidad explica que la suma se estime con más precisión (0,041) que cada coeficiente (0,126 y 0,107) y que el reparto entre α̂ y γ̂ cambie más que la suma.
2. S25-B, respuesta 2: el error estándar de un coeficiente es 𝔰 dividido por la longitud de la parte propia; no es cierto que la precisión «no dependa del ajuste».
3. S25-B: las lecturas de las elasticidades y de α+γ llevan «aproximadamente»; el modelo restringido sale de sustituir α=1−γ; el intervalo se lee como sumas entre 0,966 y 1,135 (fuera «un 3 % decrecientes y un 13 % crecientes»); la actividad 4 se titula «Lo que el contraste no permite concluir».
4. S26-B: la razón para el logaritmo del gasto es que es una cantidad positiva de rango amplio y que importa la variación relativa (la asimetría es la razón de la lección 15 para el regresando).
5. S26-B: en el modelo nivel-log el voto varía en 6,08·log(1+p) puntos, aproximadamente 6,08·p si p es pequeño; con p=1, 4,2 puntos exactos frente a 6,1 de la aproximación.
6. S26-B: que el voto dependa solo del cociente de gastos es la restricción impuesta en el modelo restringido, no una conclusión del «no se rechaza».
7. S26-B: A obtiene más del 50 % en 83 elecciones (no «A ganó 83»); `democA` = 0 es republicano.

Añadido tras la segunda auditoría del 06-12 (`Informe-2026-12-06-auditoria-comprension-S25-B-segunda-pasada.org` y `…-S26-B-segunda-pasada.org`). Solo cambia un rótulo de salida (punto 12); ninguna cifra cambia:

8. S25-B y S26-B: el supuesto de exogeneidad se enuncia sobre V, no sobre U: «En esa lectura el término de error no es U sino V, todo lo que influye en [el valor añadido / el voto] y no está en el modelo, y el supuesto es E[V|X]=0».
9. S25-B: α̂, γ̂ y e^{1,844}=6,3 son estimaciones (de las elasticidades y del factor de escala A), no las elasticidades ni A.
10. S25-B: «los logaritmos de los dos factores están muy correlados», no «los dos regresores» (la constante es un regresor). El punto 1 de este aviso queda así: los datos determinan mejor la suma de las dos elasticidades que cada una de ellas; fuera «el reparto».
11. S25-B: F = t² con el t de una combinación de dos coeficientes; la lección 13 solo lo mostró con el t de un coeficiente y una restricción de exclusión.
12. S26-B: el rótulo de la salida `datos.txt` es ahora «A con mas del 50 % del voto (voteA > 50): 83» (antes «ganadas por A»).
13. S26-B, pregunta 6: «lee la tabla de la Actividad 2 y concluye que… ganará 4,2 puntos» (antes «la tabla» y «4 puntos»). En el modelo de la cuota y en el restringido «los dos gastos intervienen solo a través de su cociente» (el voto ajustado depende también de `prtystrA`).

## Aplicado

