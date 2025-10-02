Hola!! Bienvendo al Juego de Batalla_Naval

**DESCRIPCIÓN GENERAL**

El programa implementa una versión básica del juego de Batalla Naval en C++.
Se utilizan tres clases principales:

**Casilla** → Representa cada celda del tablero (puede estar vacía, contener un barco, ser impactada, etc.).

**Barco** → Representa un barco definido por sus coordenadas dentro del tablero.

**Tablero** → Representa el tablero de juego (matriz de casillas) y administra la colocación de barcos y la visualización.

**MAIN** → Este es el programa principal, crea un tablero, muestra su estado inicial, solicita al usuario las coordenadas de un barco y finalmente lo coloca en el tablero.



**CLASES Y MÉTODOS**

🔹 _CLASE CASILLA_
Descripción: Modela una celda del tablero con diferentes estados.

Atributos privados:
int estado;
0: Impacto (rojo)
1: Sin impacto (blanco)
2: Barco (gris)
3: Mar vacío (azul)

Métodos públicos:

Casilla(); → Constructor: inicializa el estado como 3 (mar vacío).
void MarcarImpacto(); → Cambia el estado a 0.
void PonerBarco(); → Cambia el estado a 2.
void MarcarSinImpacto(); → Cambia el estado a 1.
void Mar(); → Cambia el estado a 3.
void Mostrar(bool tipo); → Imprime en consola la casilla con colores.

tipo = true → tablero propio (se muestran barcos).
tipo = false → tablero enemigo (los barcos se muestran como mar).



🔹 _CLASE BARCO_

Descripción: Representa un barco dentro del tablero.
Atributos públicos:
int coordenadas[2][4]; → Matriz que guarda las posiciones del barco en el tablero (4 segmentos).

Métodos públicos:
Barco(); → Constructor: solicita al usuario que ingrese las coordenadas x, y de las 4 posiciones del barco.




🔹 _CLASE TABLERO_

Descripción: Representa el tablero del juego (20x20 casillas).
Atributos privados:

bool tipo; → Indica el tipo de tablero (propio o enemigo).
Atributos públicos:
Casilla Core[20][20]; → Matriz de 20x20 que contiene las casillas del tablero.

Métodos públicos:
Tablero(bool tipo_); → Constructor: inicializa el tablero con mar (estado = 3).
void Mostrar(); → Muestra todo el tablero en consola.
void PonerBarco(Barco b); → Coloca un barco en el tablero usando sus coordenadas.


**FUNCIONAMIENTO DEL PROGRAMA**

Se crea un tablero de juego propio (Tablero juego(true);).
Se muestra el tablero vacío en consola.
Se crea un barco (Barco b;), el cual solicita al usuario las coordenadas de sus posiciones.
Se coloca el barco en el tablero (juego.PonerBarco(b);).
Se vuelve a mostrar el tablero con el barco colocado.


<img width="440" height="595" alt="image" src="https://github.com/user-attachments/assets/b9fbfe04-272a-432c-b811-c285cd89ba29" />


**POSIBLES MEJORAS**

1. Implementar un sistema de turnos entre dos jugadores.
2. Agregar detección de impactos y hundimiento de barcos.
3. Mejorar la interfaz de usuario (ejemplo: imprimir coordenadas A-J y 1-10).
4. Guardar y cargar partidas desde archivos.
