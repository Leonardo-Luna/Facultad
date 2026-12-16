Antes de que veas la longitud del "resumen":

Yo sé que es larguísimo, 190 páginas, pero tiene absolutamente TODO. T O D O.

Definiciones teóricas, prácticas, algoritmos, resoluciones paso a paso, finales resueltos, tablas comparativas, temas que se toman en los finales pero no se ven en las teorías... TODO, por si no quedó claro.

Te recomiendo que le des una chance, es llevadero y no te hace falta ver nada más, a lo mejor para entender algún algoritmo puntual te puede servir ver el video, pero lo que necesitás está acá... y más también.

En mi mesa (2do llamado Diciembre 2026) tomaron:

**1)** Defina programa concurrente, un programa paralelo y programa distribuido.

**2)** Definir la instrucción de hardware Test & Set.

**3)** Explicar los algoritmos Spin Locks, Tie-Breaker, Ticket y Bakery. Dar ventajas y desventajas (no implementar).

**4)** Definir Passing The Baton y Passing The Condition y para qué se usa cada uno. Determinar la relación entre ellos.

**5)** Explicar los mecanismos de comunicación RPC y Rendezvous.
**a.** ¿Por qué es necesario proveer sincronización en los módulos de RPC? ¿Cómo se logra?
**b.** ¿Qué elementos de la forma general de Rendezvous no se encuentran en Ada?

**6)** Explicar los paradigmas de comunicación Master/Worker, Token Passing, Servidores Replicados, Heartbeat y Probe/Echo. Indicar diferencias entre su implementación con PMA y PMS.

**7)** Ejercicio de speedup de multiplicación de matrices.
**a.** Indicar cuántoas asignaciones, sumas y productos se realizan con P = 1 y P = 8.
**b.** ¿Cuál es el tiempo de ejecución secuencial?
**c.** ¿Cuál es el speedup?
**d.** ¿Cómo podría mejorarse el speedup? Justificar.

(Del ejercicio 7 no copié el algoritmo pero los números eran muy grandes. Matriz NxN con N = 1024, P = 8 y P7 y P8 eran tres veces más lentos que los demás procesadores. Para el inciso d) pidieron que rehagamos los cálculos con la solución propuesta a modo de demostración).

Más o menos me acuerdo que era algo

first y last no me acuerdo cómo se calculaban, pero la división pareja (es decir, la primera que se hace) daba 128 filas por proceso, por lo tanto **last = 128** para P1, con ese dato ya alcanza para resolver el ejercicio.

```ts
for int i = 1 to last
	for int j = 1 to N
		a[i, j] = 0;

		for int k = 1 to N
			a[i, j] = a[i, j] + a[i, j] * a[i, j];
```

Asignaciones = 1 unidad de tiempo
Sumas = 2 unidades de tiempo
Productos = 3 unidades de tiempo
