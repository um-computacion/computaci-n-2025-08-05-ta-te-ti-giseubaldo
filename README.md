TA-TE-TI EN PYTHON

Un juego clásico de Ta-Te-Ti implementado en Python con arquitectura orientada a objetos. 

🎯 Descripción
Este proyecto implementa el juego tradicional del Ta-Te-Ti en Python. El juego permite a dos jugadores competir alternadamente colocando sus fichas (X y O) en un tablero de 3x3, con el objetivo de conseguir tres fichas consecutivas en línea horizontal, vertical o diagonal.


🏗️ Arquitectura
El proyecto está diseñado siguiendo el patrón de arquitectura por capas:

CLI (Interfaz de Usuario)
    ↓
Tateti (Controlador Principal)
    ↓
Tablero + Jugador (Modelos)


🚀 Instalación

Requisitos
Python 3.6 o superior

🎮 Uso

Ejecutar el Juego
python cli.py

Flujo del Juego

Configuración: Ingresa los nombres de los jugadores
Juego: Los jugadores alternan turnos ingresando coordenadas (fila, columna)
Victoria/Empate: El juego detecta automáticamente el final
Nueva Partida: Opción de jugar múltiples partidas

Formato de Entrada
Las coordenadas van de 0 a 2 para filas y columnas
Tablero de referencia:

   0   1   2
0    |   |  
  -----------
1    |   |  
  -----------
2    |   |


📁 Estructura del Proyecto

tateti-python/
│
├── cli.py                 # Interfaz de línea de comandos
├── tateti.py             # Controlador principal del juego
├── tablero.py            # Lógica del tablero de juego
├── jugador.py            # Representación de jugadores
│
├── tests/
│   ├── test_tablero.py   # Tests para la clase Tablero
│   ├── test_jugador.py   # Tests para la clase Jugador
│   ├── test_tateti.py    # Tests para la clase Tateti
│  
│
└── README.md     

🔧 Clases y Métodos
📋 Clase Tablero
Maneja la lógica del tablero de juego.
Métodos Principales:

__init__(): Inicializa tablero vacío 3x3
poner_la_ficha(fil, col, ficha): Coloca una ficha en el tablero
verificar_ganador(): Verifica si hay un ganador
tablero_lleno(): Verifica si el tablero está completo
mostrar_tablero_bonito(): Muestra el tablero de forma visual

Excepciones:

PosOcupadaException: Se lanza cuando se intenta ocupar una casilla ya ocupada

👤 Clase Jugador
Representa a un jugador del juego.
Métodos Principales:

__init__(nombre, simbolo): Inicializa jugador con nombre y símbolo
obtener_nombre(): Retorna el nombre del jugador
obtener_simbolo(): Retorna el símbolo del jugador (X u O)

🎯 Clase Tateti
Controlador principal que coordina el juego.
Métodos Principales:

__init__(): Inicializa el juego
configurar_jugadores(): Configura los nombres de los jugadores
ocupar_una_de_las_casillas(fil, col): Procesa una jugada
obtener_jugador_actual(): Retorna el jugador del turno actual
esta_terminado(): Verifica si el juego ha terminado
reiniciar(): Reinicia el juego para una nueva partida

🧪 Tests

Ejecutar Tests Individuales
# Tests de Tablero
python -m unittest test_tablero.py 

# Tests de Jugador
python -m unittest test_jugador.py 

# Tests de Tateti
python -m unittest test_tateti.py 
