# Bitácora del laboratorio

## Sesión

- Número de práctica: 1 (Vectores y movimiento)
- Commit o rama: 3f61b2f (rama master) feat: completar practica 1 de movimientos
- Datos del mock utilizados: escenario polinizadores, energiaInicial 100, viento (0, 0), flores F1 = (2, 2, néctar 30) y F2 = (5, 6, néctar 50); resultado: ruta [1, 2], distancia 5, energiaFinal 80, exito true; visual: velocidad 2, dirección (0.6, 0.8)

## Pruebas

| Caso y parámetros | Predicción antes de ejecutar | Resultado observado | Explicación o corrección |
|---|---|---|---|
| P=(2,2), Q=(5,6), v=2, dt=0.5 | Avanzará 1 unidad hacia la flor y quedará en (2.6, 2.8). | `OK Movimiento 3-4-5: <2.6, 2.8>` | Coincide con la hoja: avanza 1 u de las 5 u de distancia. |
| P=Q=(2,2), v=2, dt=0.5 | Ya está en la flor, así que no se moverá. | `OK Vector cero: <2, 2>` | La condición de llegada se revisa antes de dividir. |
| P=(0,0), Q=(0.1,0), v=2, dt=0.5 | Solo falta 0.1 unidad, así que avanzará solo eso y se detendrá justo en la flor, sin pasarse. | `OK Sin sobrepasar: <0.1, 0>` | `MathF.Min` limita el paso a la distancia restante. Sin él falla (ver Error documentado). |
| Horizontal y luego diagonal: P=(2,2), v=2; tecla 3 y luego tecla 2 | Con la tecla 3 solo se moverá hacia la derecha, sin subir ni bajar. Con la tecla 2 se moverá en diagonal, cambiando x y y al mismo tiempo. | Con la tecla 3, y se mantuvo en 2.00 y solo cambió x. Al pulsar 2, x y y cambiaron a la vez. | La dirección (1, 0) solo cambia x. Tarda más porque son 10 u en vez de 5 u. |
| Rapidez 1 y 2: de F1 a F2 | Con 1 u/s tardará el doble que con 2 u/s. La dirección y la trayectoria serán las mismas. | Con 1 u/s tardó ≈ 4.75 s y con 2 u/s ≈ 2.25 s (cronómetro manual) | 5 u / 1 u/s = 5 s y 5 u / 2 u/s = 2.5 s; la diferencia de ≈ 0.25 s es por medir a mano. Al duplicar la rapidez, el tiempo se reduce a la mitad. |

## Error documentado

1. Intento: quité `MathF.Min` de la línea 15 de `MoverHacia` (`Matematicas2D.cs`), dejando `float paso = MathF.Max(0, rapidez) * MathF.Max(0, dt);` y la original comentada, y corrí `dotnet run -- --probar`.
2. Evidencia: `ERROR Sin sobrepasar: <1, 0>, esperado <0.1, 0>` y `Errores: 1`; las otras 10 pruebas siguieron en OK. En pantalla (F1, rapidez 10.00) el agente oscila alrededor de Q sin detenerse: P = (4.91, 6.04), Q = (5.00, 6.00), Distancia = 0.102. Capturas en la sección "Evidencia: capturas" del documento de la práctica.
3. Causa: con P=(0,0), Q=(0.1,0), rapidez 2 y dt 0.5, el paso es 1 u pero solo faltan 0.1 u. `posicion + direccion * paso` se pasa 0.9 u del objetivo, y en el siguiente cuadro la dirección se invierte.
4. Corrección: restauré la línea 15 original, `float paso = MathF.Min(MathF.Max(0, rapidez) * MathF.Max(0, dt), distancia);`, y dejé comentada la temporal. `dotnet run -- --probar` volvió a dar las 11 pruebas en OK y `Errores: 0`. En pantalla, con la misma rapidez 10.00, el agente se detiene en Q: P = (5.00, 6.00) y Distancia = 0.000.
5. Explicación: el paso escalar de la hoja es min(rapidez · dt, distancia). El mínimo evita sobrepasar el destino: cuando el paso calculado supera la distancia restante, el agente avanza solo esa distancia y queda exactamente en Q.

## Datos del proyecto final

| Campo y origen | Unidad o rango | Variable gráfica | Regla de mapeo |
|---|---|---|---|
| `flores[i].x`, `flores[i].y` (escenario) | Unidades de mundo (u). Ejemplo: x de 2 a 5, y de 2 a 6 | `objetivo` (Vector2) | Se busca la flor por su id y su (x, y) es el destino. Se convierte a pantalla solo al dibujar. |
| `visual.velocidad` (respuesta) | u/s. Ejemplo: 2 | `rapidez` (float) | paso = rapidez · dt, con dt de `GetFrameTime()`; se limita con `MathF.Min`. |
| `resultado.ruta` (respuesta) | Enteros que existen en `flores`. Ejemplo: [1, 2] | Lista de objetivos | El cliente resuelve cada id con `BuscarFlor`; con J, la primera flor es la posición inicial y la última el objetivo. |

_________________________________________________________________
## Práctica 2: Matrices homogéneas 2D

### Sesión

- Número de práctica: 2 (Matrices homogéneas 2D)
- Commit o rama: `ad19e61` (rama master); `feat: completar practica 2 de transformaciones`
- Datos utilizados: puntos originales A = (1, 2), B = (0, 0), C = (-1, 2); matriz del ejemplo M = [[2, 0, 3], [0, 1, -1], [0, 0, 1]]; origen visual (80, 700) px, k = 40 px por unidad; ancla visual (8, 5)

### Pruebas

| Caso y parámetros | Predicción antes de ejecutar | Resultado observado | Explicación o corrección |
|---|---|---|---|
| Identidad aplicada a (1,2) (F2, tecla I) | Queda igual: (1, 2) | Panel: `M p = (1.00, 2.00)` | La identidad no cambia nada; coincide con la hoja. |
| M del ejemplo aplicada a (0,0) (F2, tecla E) | (3, -1) | Panel: `M(0,0) = (3.00, -1.00)` | Con (0, 0) solo queda la columna de desplazamiento. |
| M del ejemplo aplicada a (-1,2) (F2, tecla E) | (1, 1): 2·(-1) + 3 = 1 y 2 - 1 = 1 | Panel: `M(-1,2) = (1.00, 1.00)` | Coincide con el cálculo de la hoja. |
| Mouse (280,460) al mundo | (5, 6): x = (280 - 80) / 40 y y = (700 - 460) / 40 | En la captura 2 el panel dijo `Mouse mundo: 6.00, 5.00` con el mouse sobre otro punto | La misma fórmula inversa da (6, 5) para el píxel (320, 500) y (5, 6) para (280, 460). |

### Error documentado

1. Intento: en `Program.cs`, línea 213 (`DibujarMatrices`), cambié la celda `m[0,2]` de la matriz del ejemplo de 3 a 4: `{ 2, 0, 4 }`. Predije que todo se correría 1 unidad a la derecha.
2. Evidencia: con E el panel dijo `M p = (6.00, 1.00)`, `M(0,0) = (4.00, -1.00)` y `M(-1,2) = (2.00, 1.00)`, y el triángulo azul se movió 1 u a la derecha sin cambiar de forma. Ya no coincidía con la hoja, que da (5, 1). Captura 3 en la sección "Evidencia: capturas" del documento de la práctica.
3. Causa: `m[0,2]` es el desplazamiento en x. Se suma a la x de todos los puntos (w = 1) y no cambia la escala ni la forma.
4. Corrección: restauré el 3 en la línea 213. `dotnet run -- --probar` volvió a dar las 11 pruebas en OK y `Errores: 0`, y el panel volvió a dar `M p = (5.00, 1.00)`.
5. Explicación: en la matriz, la última columna de las dos primeras filas es el desplazamiento. Cambiarla mueve la figura entera, mientras que `m[0,0]` y `m[1,1]` la estiran. Un vector con w = 0 no se vería afectado por este cambio.

### Datos del proyecto final (Problema 6, residuos)

| Campo y origen | Unidad o rango | Variable gráfica | Regla de mapeo |
|---|---|---|---|
| `resultado.clasificados[i].destino` (respuesta) | Texto: reciclaje, organico o especial | Posición (x, y) del contenedor, `objetivo` (Vector2) | Cada destino es un contenedor con su posición en el mundo; el residuo se mueve hacia ella. Se convierte a pantalla solo al dibujar. |
| `residuos[i].peso` (escenario) | Número; unidad y rango por acordar con primero | Escala del objeto | Factor > 0 que se pasa a `Escala(s, s)` o al tamaño del icono. |
| `visual.velocidad` (respuesta) | Número, u/s | `rapidez` (float) | paso = rapidez · dt, con `dt` de `GetFrameTime()`; se limita con `MathF.Min`. |

_________________________________________________________________
## Práctica 3: Traslación, rotación y escalamiento

### Sesión

- Número de práctica: 3 (Traslación, rotación y escalamiento)
- Commit: (rama master); `feat: completar practica 3 de transformaciones`
- Datos utilizados: triángulo A = (1, 0), B = (-1, 1), C = (-1, -1); T(3, 2), S(2, 0.5) y R de 90 grados; ancla visual fija (8, 5); `energiaFinal` en 0, 50 y 100 (al final la dejé en 80, como estaba)

### Pruebas

| Caso y parámetros | Predicción antes de ejecutar | Resultado observado | Explicación o corrección |
|---|---|---|---|
| T(3, 2) (F3, tecla T) | A'(4, 2), B'(2, 3), C'(2, 1); en pantalla (12, 7), (10, 8) y (10, 6) | Panel: `tx = 3.00`, `ty = 2.00`; azul en (12, 7), (10, 8) y (10, 6) | Se movió 3 a la derecha y 2 arriba, sin girar ni cambiar de tamaño. |
| S(2, 0.5) (F3, tecla S) | A'(2, 0), B'(-2, 0.5), C'(-2, -0.5); en pantalla (10, 5), (6, 5.5) y (6, 4.5) | Panel: `sx = 2.00`, `sy = 0.50`; azul en (10, 5), (6, 5.5) y (6, 4.5) | Quedó el doble de largo y la mitad de alto, con el centro visual (8, 5) como punto fijo. |
| R de 90 grados (F3, tecla O) | A'(0, 1), B'(-1, -1), C'(1, -1); en pantalla (8, 6), (7, 4) y (9, 4) | Panel: `Angulo = 90.0 grados`; azul en (8, 6), (7, 4) y (9, 4) | La punta pasó de mirar a la derecha a mirar arriba. |
| Energía 0 (F3, S, J) | Factor 0.6 | Panel: `sx = 0.60, sy = 0.60`; el azul quedó más chico que el gris | Coincide con 0.6 + 0.8 · 0. |
| Energía 50 (F3, S, J) | Factor 1.0 | Panel: `sx = 1.00, sy = 1.00`; el azul quedó igual al gris | Coincide con 0.6 + 0.8 · 0.5. |
| Energía 100 (F3, S, J) | Factor 1.4 | Primer intento: `1.00` (el programa seguía con el valor anterior). Después de guardar el archivo y presionar J: `sx = 1.40, sy = 1.40` | Coincide con 0.6 + 0.8 · 1. Después de J el panel queda en PAUSA y el ángulo cambia a 53.1 grados porque J también toma la dirección del mock. |

### Error documentado

1. Intento: en `Matematicas2D.cs`, dentro de `Rotacion`, cambié `float theta = anguloGrados * MathF.PI / 180f;` por `float theta = anguloGrados;`. Predije que el 90 se tomaría como 90 radianes (unos 117 grados) y que fallarían las pruebas que usan rotación.
2. Evidencia: `dotnet run -- --probar` dio `Errores: 5`. Rotacion de 90 dio `<-0.448, 0.894>` (esperado `<0, 1>`), TRS `<3.104, 2.788>` (esperado `<4, 3>`), RTS `<-3.582, 4.916>` (esperado `<-1, 6>`), TSR `<3.104, 1.894>` (esperado `<4, 2>`) y Punto alrededor del pivote `<1.552, 2.894>` (esperado `<2, 3>`). Pivote fijo siguió en OK. En F3 con la tecla O, el triángulo azul quedó en (7.55, 5.89), (7.55, 3.66) y (9.34, 4.55) en lugar de (8, 6), (7, 4) y (9, 4). Capturas 5 y 6 en la sección "Evidencia: capturas" del documento de la práctica.
3. Causa: `MathF.Sin` y `MathF.Cos` trabajan en radianes. Sin la conversión, el 90 se usó como 90 radianes, que es un giro de unos 117 grados.
4. Corrección: regresé la línea a `float theta = anguloGrados * MathF.PI / 180f;`. `dotnet run -- --probar` volvió a dar `Errores: 0`.
5. Explicación: el usuario piensa en grados, pero Sin y Cos esperan radianes. Por eso la conversión (grados · π / 180) se hace una sola vez, dentro de `Rotacion`, justo antes de Sin y Cos. Pivote fijo no falló porque ese punto es el pivote y no se mueve con ningún ángulo.

### Datos del proyecto final (Problema 6, residuos)

| Campo y origen | Unidad o rango | Variable gráfica | Regla de mapeo |
|---|---|---|---|
| `resultado.clasificados[i].destino` (respuesta) | Texto: reciclaje, organico o especial | Traslación T(tx, ty) hacia la posición (x, y) del contenedor | Cada destino es un contenedor con su posición en el mundo; el residuo se mueve hacia ella. Se pasa a pantalla solo al dibujar. |
| Dirección de avance (se calcula a partir del destino; no viene en el contrato) | Grados (0 a 360) | Rotación R(θ) | θ = atan2(dy, dx) del residuo a su contenedor, para que el frente apunte hacia donde avanza. |
| `residuos[i].peso` (escenario) | Número en kg; el máximo se define en el programa | Escala S(f, f) | f = 0.6 + 0.8 · clamp(peso / máximo, 0, 1). A más peso, objeto más grande, entre 0.6 y 1.4. |

_________________________________________________________________
## Práctica 4: Composición y pivotes

### Sesión

- Número de práctica: 4 (Composición y pivotes)
- Commit o rama: master; mensaje: `feat: completar practica 4 de transformaciones`
- Datos utilizados: p = (1, 0); S(2, 1), R de 90 grados y T(4, 1); pivote C = (2, 2) con p = (3, 2); centro visual (8, 5) sumado solo al dibujar

### Pruebas

| Caso y parámetros | Predicción antes de ejecutar | Resultado observado | Explicación o corrección |
|---|---|---|---|
| TRS con p = (1, 0) (F4, tecla 1) | S → (2, 0); R → (0, 2); T → (4, 3) | Panel: `Orden = TRS`, resultado `(4.00,3.00)`; azul en (12, 8), (11, 4) y (13, 4) | Primero se escala, luego gira y al final se mueve. |
| RTS con p = (1, 0) (F4, tecla 2) | S → (2, 0); T → (6, 1); R → (-1, 6) | Panel: `Orden = RTS`, resultado `(-1.00,6.00)`; azul en (7, 11), (6, 7) y (8, 7) | La R va al final y gira todo alrededor del origen. |
| TSR con p = (1, 0) | R → (0, 1); S → (0, 1); T → (4, 2) | `(4.00,2.00)`, visto en el error provocado, que deja justo el orden T S R | Coincide con el cálculo de la hoja. |
| Pivote C = (2, 2), p = (3, 2), 90 grados (F4, tecla V) | p - C = (1, 0); R → (0, 1); + C → (2, 3) | Panel: `Angulo = 90.0`, `p nueva = (2.00, 3.00)`; C no se movió | Se resta C, se gira y se suma C. |

### Error documentado

1. Intento: en `Program.cs`, dentro de `DibujarComposicion`, cambié `1 => Multiplicar(t, Multiplicar(r, s)),` por `1 => Multiplicar(t, Multiplicar(s, r)),`. Predije que el punto giraría primero y luego se escalaría (orden TSR), y que el panel seguiría diciendo TRS pero daría (4, 2) en lugar de (4, 3).
2. Evidencia: con F4 el panel dijo `Orden = TRS` y `Resultado de p=(1,0): (4.00,2.00)`, y el triángulo azul quedó en (12, 7), (10, 5) y (14, 5) en lugar de (12, 8), (11, 4) y (13, 4). Captura 4 en la sección "Evidencia: capturas" del documento de la práctica. `dotnet run -- --probar` no lo detecta porque las pruebas arman su propia composición.
3. Causa: `Multiplicar(a, b)` conserva el orden algebraico: lo que va a la derecha actúa primero. Al cambiar `r` y `s` de lugar, la R pasó a actuar antes que la S, y la composición dejó de ser TRS.
4. Corrección: regresé la línea a `1 => Multiplicar(t, Multiplicar(r, s)),` y el panel volvió a dar `(4.00,3.00)`.
5. Explicación: las matrices no se pueden cambiar de orden. El orden de los argumentos de `Multiplicar` es el orden de la intención: S define el tamaño, R la orientación y T la posición. Si el orden está mal, el panel puede decir una cosa y el cálculo hacer otra.

### Datos del proyecto final (Problema 6, residuos)

| Campo y origen | Unidad o rango | Variable gráfica | Regla de mapeo |
|---|---|---|---|
| `resultado.clasificados[i].destino` (respuesta) | Texto: reciclaje, organico o especial | Traslación T(tx, ty) hacia la posición (x, y) del contenedor | T va al final de M = T R S: el residuo ya tiene su tamaño y su giro, y solo se mueve a su lugar. |
| Dirección de avance (se calcula del residuo a su contenedor; no viene en el contrato) | Grados (0 a 360) | Rotación R(θ) | θ = atan2(dy, dx). Actúa después de S y antes de T. |
| `residuos[i].peso` (escenario) | Número en kg; el máximo se define en el programa | Escala S(f, f) | f = 0.6 + 0.8 · clamp(peso / máximo, 0, 1). Actúa primero, así el tamaño cambia sin mover al residuo. |