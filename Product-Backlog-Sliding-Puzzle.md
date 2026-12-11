<html>
<body>
<!--StartFragment--><h2>Proyecto: Sliding Puzzle Diario con Mascotas <em>(nombre tentativo)</em></h2>
<p><strong>Documento vivo</strong> — complementa al Project Charter. Mientras el charter define el <em>para qué</em> y los límites del proyecto, este backlog define el <em>qué exactamente</em> se construye, en qué orden y con qué criterio de “terminado”.</p>
<p><strong>Framework de estimación:</strong> Story Points, escala Fibonacci (1, 2, 3, 5, 8, 13…)<br>
<strong>Framework de priorización:</strong> MoSCoW (Must / Should / Could / Won’t have por ahora)</p>
<hr>
<h2>Definition of Ready (DoR)</h2>
<p>Checklist transversal — se aplica a <strong>toda</strong> historia de usuario antes de que el equipo la tome para trabajar en un sprint (evita arrancar algo mal definido y trabarse a mitad de camino):</p>
<ul>
<li>[ ]  La historia tiene criterios de aceptación claros</li>
<li>[ ]  No depende de otra historia todavía sin resolver</li>
<li>[ ]  El equipo entiende el “para qué” (valor) de la historia</li>
<li>[ ]  Está estimada (story points asignados)</li>
</ul>
<h2>Definition of Done (DoD)</h2>
<p>Checklist transversal — se aplica a <strong>toda</strong> historia de usuario antes de considerarla “hecha”, sin importar a qué épica pertenezca:</p>
<ul>
<li>[ ]  Código revisado por al menos otro colaborador (peer review)</li>
<li>[ ]  Funciona correctamente en desktop y mobile</li>
<li>[ ]  Sin bugs críticos conocidos</li>
<li>[ ]  Desplegado en el ambiente accesible públicamente</li>
<li>[ ]  Cumple todos los criterios de aceptación definidos en la historia</li>
</ul>
<hr>
<h2>FASE 1 — MVP</h2>
<h3>Épica E1 — Motor de juego (sliding puzzle 4x4)</h3>

ID | Historia de usuario | Criterios de aceptación | SP | Prioridad
-- | -- | -- | -- | --
US1.1 | Como jugador, quiero ver un tablero 4x4 con piezas desordenadas al entrar, para poder empezar a jugar | El tablero se genera con un estado siempre resoluble (nunca una combinación imposible); 15 piezas + 1 espacio vacío | 5 | Must
US1.2 | Como jugador, quiero mover una pieza adyacente al espacio vacío tocándola, para ir resolviendo el puzzle | Solo piezas adyacentes al hueco son movibles; funciona con clic (desktop) y touch (mobile) | 5 | Must
US1.3 | Como jugador, quiero que el juego detecte automáticamente cuando resolví el puzzle, para saber que gané | Se compara el estado actual contra el estado resuelto tras cada movimiento; se dispara un evento de victoria apenas se cumple | 3 | Must
US1.4 | Como jugador, quiero ver mi cantidad de movimientos y el tiempo transcurrido mientras juego, para tener referencia de mi desempeño | El contador de movimientos incrementa con cada movimiento válido; el cronómetro arranca en el primer movimiento y se detiene al resolver | 3 | Must


<hr>
<p><em>Documento vivo — se actualizará sprint a sprint. </em></p>
<!-- notionvc: e1e39dff-5e08-4fc3-b16a-fac863ab3b87 --><!--EndFragment-->
</body>
</html>
