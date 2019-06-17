# TP

Generar un juego de sudoku que muestre X cantidad de pistas, mínimo 17 y que permita jugarlo realizar las validaciones correspondientes, el juego debe mostrar la resolución como correcta o incorrecta
## Observaciones
Se esta usando como base el siguiente codigo: https://social.technet.microsoft.com/wiki/contents/articles/48312.c-oop-sudoku.aspx

El mismo contiene un Generador aleatorio de sodokus, el profesor recomendó reemplazarlo con 10 alternativas estáticas, dado que si deja el código se deberá explicar su funcionamiento, y en cierta forma este contiene la validación de datos que se debe construir

La interfaz se encuentra en ingles

Se deberá entregar un tp con la información de lo hecho, seria bueno agregar una pequeña descripción del uso de git a fin de agregar mas contenido al tp.

## Validaciones

Entrada de datos:
* No se debe poder reemplazar un numero ya fijado durante la creación del juego (Pista)
* Solamente puede introducirse valores del 1 al 9 en las celdas

Juego:
* No debe repetirse el mismo numero en una "fila"
* No debe repetirse el mismo numero en una "columna"
* No debe repetirse el mismo numero en cada "Región" o "Caja" de 3x3

GUI:
* No debe poder modificarse el tamaño de las celdas

## Estrategia del profesor
El profesor presento la siguiente estrategia de resolución:
1. Defino Nº Fijos
2. Elijo Nº
3. Elijo posición
    * Es posicion fija, No puedo
    * Es posición no fija, valido si puedo ponerlo / sobrepisa
4. Si esta completo, gane
5. Si no puedo completar o creo que me trabe, reiniciar juego o cerrar 

## Adicionales
Modo "muerte subita" : Solo pueden cometerse X cantidad de errores, luego de esos el juego termina 

Modo "Contrarreloj" : Agrega un contador de tiempo para saber cuanto se tardo en resolver el sudoku

## Pendientes
* Traducir la Gui al español
* Documentar en el código original que es lo que hace cada parte del mismo
* Modificar el generador de Sudokus para mostrar solo 10 juegos predeterminados
* Analizar la estrategia para definir que otros pasos se deben llevar a cabo (Validaciones adicionales y funcionalidades)
* Generar validación de entrada de datos
* Generar validaciones de juego 
* Generar validación de GUI
* Construir Adicionales 



