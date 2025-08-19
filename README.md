<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Parchís</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        /* Estilos generales del cuerpo y el contenedor del juego */
        body {
            font-family: "Inter", sans-serif;
            background: radial-gradient(circle at center, #3a0d36, #1c061a); /* Fondo oscuro similar al de la imagen */
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 1rem;
            overflow: auto; /* Permite desplazamiento si el contenido excede la pantalla */
        }
        .game-wrapper {
            background-color: #551e51; /* Fondo del área del tablero */
            border-radius: 1.5rem;
            box-shadow: 0 15px 25px -5px rgba(0, 0, 0, 0.3), 0 10px 10px -5px rgba(0, 0, 0, 0.1);
            padding: 2rem; /* Relleno alrededor del tablero */
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 1rem;
            width: 100%;
            max-width: 40rem; /* Ancho máximo para el contenedor del juego */
            margin-top: 1rem;
            margin-bottom: 1rem;
            position: relative; /* Importante para el posicionamiento relativo de sus hijos */
        }

        /* Estilos de la barra superior */
        .top-bar {
            width: 100%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            color: white;
            padding: 0.5rem 0;
            font-weight: bold;
        }

        /* Estilos del dado (un solo dado ahora) */
        .dice-container {
            /* Ahora no es absoluto, se centrará con flexbox del game-wrapper */
            /* margin-top y margin-bottom para separarlo del tablero y los mensajes */
            margin-top: 1.5rem;
            margin-bottom: 1.5rem;
            z-index: 50; /* Por encima de la mayoría de los elementos */
        }

        .dice {
            font-size: 3rem;
            font-weight: bold;
            color: #4b5563;
            width: 3.5rem;
            height: 3.5rem;
            display: flex;
            align-items: center;
            justify-content: center;
            background-color: #f9fafb;
            border: 2px solid #e5e7eb;
            border-radius: 0.75rem;
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
            transition: transform 0.1s ease-out;
            cursor: pointer; /* Indica que es clickeable */
        }
        .dice.roll-animation {
            animation: rollDice 0.5s ease-out;
        }
        @keyframes rollDice {
            0% { transform: rotateY(0deg); opacity: 0.5; }
            50% { transform: rotateY(360deg); opacity: 1; }
            100% { transform: rotateY(720deg); opacity: 1; }
        }

        /* Estilos de información del jugador (avatar y nombre) */
        .player-info {
            display: flex;
            align-items: center;
            gap: 0.5rem;
            font-size: 1.1rem;
        }
        .player-avatar {
            width: 3rem;
            height: 3rem;
            border-radius: 50%;
            background-color: #fca5a5; /* Color de fondo de placeholder */
            border: 2px solid white;
            overflow: hidden;
            display: flex;
            justify-content: center;
            align-items: center;
            color: #fff;
            font-weight: bold;
        }
        .player-avatar svg {
            width: 80%;
            height: 80%;
        }

        /* Estilos de la barra de tiempo */
        #turnTimerBar {
            width: 8rem; /* Ancho fijo para la barra */
            height: 0.5rem;
            background-color: #4b5563; /* Fondo oscuro de la barra */
            border-radius: 0.25rem;
            overflow: hidden;
            margin-top: 0.25rem;
        }

        #timerProgress {
            height: 100%;
            width: 100%; /* Empieza lleno */
            background-color: #34d399; /* Color verde para el progreso */
            transition: width 0.1s linear; /* Transición suave para el decrecimiento */
        }


        /* Diseño de la cuadrícula del tablero de Parchís */
        .parchis-board {
            display: grid;
            grid-template-columns: repeat(15, 1fr); /* Cuadrícula de 15x15 celdas */
            grid-template-rows: repeat(15, 1fr);
            width: min(35rem, 90vw); /* Tamaño fijo para el tablero, adaptable al ancho de la vista */
            height: min(35rem, 90vw); /* Altura fija, adaptable al ancho de la vista */
            aspect-ratio: 1 / 1;
            background-color: #f3f4f6; /* Base gris claro */
            border: 6px solid #4a5568; /* Contorno del tablero */
            border-radius: 0.75rem;
            box-shadow: inset 0 3px 6px rgba(0,0,0,0.1);
            position: relative; /* Para el posicionamiento absoluto de los peones */
        }

        /* Estilo genérico de celda del tablero */
        .board-cell {
            background-color: #f9fafb; /* Celda blanca por defecto */
            border: 1px solid #d1d5db; /* Bordes de celda gris claro */
            display: flex;
            justify-content: center;
            align-items: center;
            position: relative; /* Para que los peones se posicionen absolutamente dentro de las celdas */
            overflow: visible; /* Asegura que los peones pueden salirse un poco para centrarse si es necesario */
            box-sizing: border-box; /* Incluye padding y border en el tamaño total */
        }

        /* Áreas de base de inicio (grandes cuadrados para peones) */
        .home-base-area {
            display: grid;
            grid-template-columns: repeat(2, 1fr); /* 2 columnas */
            grid-template-rows: repeat(2, 1fr);    /* 2 filas */
            place-items: center; /* Centra los elementos dentro de sus celdas de cuadrícula */
            padding: 0.5rem;
            gap: 0.3rem;
            border: 3px solid #374151; /* Borde más grueso y oscuro */
            position: relative; /* Para posicionar los peones dentro */
        }
        .home-red-area { background-color: #fca5a5; grid-area: 1 / 1 / 7 / 7; } /* Top-left 6x6 */
        .home-blue-area { background-color: #93c5fd; grid-area: 1 / 10 / 7 / 16; } /* Top-right 6x6 */
        .home-yellow-area { background-color: #fde68a; grid-area: 10 / 1 / 16 / 7; } /* Bottom-left 6x6 */
        .home-green-area { background-color: #a7f3d0; grid-area: 10 / 10 / 16 / 16; } /* Bottom-right 6x6 */

        /* Área central de meta */
        .center-finish-area {
            background-color: #d1d5db;
            grid-area: 7 / 7 / 10 / 10; /* Center 3x3 */
            border-radius: 0.5rem;
            display: flex; /* Para contener las fichas ganadoras */
            flex-wrap: wrap; /* Para que las fichas se ajusten dentro */
            justify-content: center;
            align-items: center;
            gap: 0.2rem; /* Pequeño espacio entre fichas */
            font-weight: bold;
            color: #374151;
            box-shadow: inset 0 1px 3px rgba(0,0,0,0.1);
            font-size: 2.5rem;
        }
        /* .center-finish-area::after { content: '🏠'; font-size: 2.5rem; } */

        /* Colores de celdas de inicio específicas */
        .start-cell-red { background-color: #ef4444; border: 2px solid white; }
        .start-cell-blue { background-color: #3b82f6; border: 2px solid white; }
        .start-cell-yellow { background-color: #f59e0b; border: 2px solid white; }
        .start-cell-green { background-color: #10b981; border: 2px solid white; }

        /* Celdas seguras (con estrellas) */
        .safe-cell { background-color: #cbd5e0; }
        .safe-cell::after { content: '⭐'; font-size: 1.2rem; }

        /* Celdas de camino de meta (carriles de colores) */
        .goal-path-red { background-color: #fee2e2; }
        .goal-path-blue { background-color: #dbeafe; }
        .goal-path-yellow { background-color: #fffbeb; }
        .goal-path-green { background-color: #d1fae5; }
        
        /* Peones (fichas de jugador) */
        .pawn {
            width: 1.8rem;
            height: 1.8rem;
            border-radius: 50%;
            border: 2px solid white;
            box-shadow: 0 2px 4px rgba(0,0,0,0.3);
            cursor: default;
            /* Added opacity to transition for smoother re-parenting */
            transition: transform 0.2s ease-out, left 0.5s ease-out, top 0.5s ease-out, opacity 0.2s ease-out;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 0.7rem;
            position: absolute; /* Default for pawns on the board */
            z-index: 10;
        }

        /* NEW: Styles for pawns in their home base */
        .pawn.pawn-in-home {
            position: static !important; /* Override absolute for grid positioning */
            left: auto !important;
            top: auto !important;
            transform: none !important; /* Clear any transform from absolute positioning */
        }

        .pawn-red { background-color: #dc2626; }
        .pawn-blue { background-color: #2563eb; }
        .pawn-yellow { background-color: #d97706; }
        .pawn-green { background-color: #16a34a; }

        /* Resaltado para peones seleccionables */
        .pawn.movable {
            cursor: pointer;
            border: 4px dashed #374151;
            transform: scale(1.15);
        }
        .pawn.movable:hover {
            transform: scale(1.25);
        }
        .pawn.movable:active {
            transform: scale(1.08);
        }

        /* Estilos de confeti (para celebración de victoria) */
        .confetti {
            position: fixed;
            width: 10px;
            height: 10px;
            background-color: #f00;
            opacity: 0;
            animation: fall 3s ease-out forwards;
            pointer-events: none;
            border-radius: 50%;
            box-shadow: 0 0 5px rgba(0,0,0,0.2);
            z-index: 9999; /* Asegura que el confeti esté por encima de todo */
        }
        @keyframes fall {
            0% { transform: translateY(-100vh) rotate(0deg); opacity: 0; }
            10% { opacity: 1; }
            100% { transform: translateY(100vh) rotate(720deg); opacity: 0; }
        }
    </style>
</head>
<body class="flex flex-col items-center justify-center min-h-screen p-4">
    <div class="game-wrapper">
        <div class="top-bar">
            <button class="px-3 py-1 bg-gray-700 rounded-md text-sm hover:bg-gray-600 transition-colors">☰ MENÚ</button>
            <div class="player-info">
                <div class="player-avatar" id="currentPlayerAvatar">
                    <!-- Icono de persona de FontAwesome o SVG inline -->
                    <svg class="w-8 h-8 text-white" fill="currentColor" viewBox="0 0 20 20" xmlns="http://www.w3.org/2000/svg"><path fill-rule="evenodd" d="M10 9a3 3 0 100-6 3 3 0 000 6zm-7 9a7 7 0 1114 0H3z" clip-rule="evenodd"></path></svg>
                </div>
                <div class="flex flex-col items-start">
                    <span id="currentPlayerName">Jugador Rojo</span>
                    <div id="turnTimerBar" class="w-full h-2 bg-gray-300 rounded-full mt-1 overflow-hidden">
                        <div id="timerProgress" class="h-full bg-blue-500 transition-all duration-100 ease-linear"></div>
                    </div>
                </div>
            </div>
        </div>

        <div class="parchis-board">
            <!-- Áreas de Base de Inicio -->
            <div class="home-base-area home-red-area" id="homeRedArea">
                <div class="pawn pawn-red" id="pawnRed1" data-player="red" data-pawn-id="1" data-in-home="true" data-position="-1"></div>
                <div class="pawn pawn-red" id="pawnRed2" data-player="red" data-pawn-id="2" data-in-home="true" data-position="-1"></div>
                <div class="pawn pawn-red" id="pawnRed3" data-player="red" data-pawn-id="3" data-in-home="true" data-position="-1"></div>
                <div class="pawn pawn-red" id="pawnRed4" data-player="red" data-pawn-id="4" data-in-home="true" data-position="-1"></div>
            </div>
            <div class="home-base-area home-blue-area" id="homeBlueArea">
                <div class="pawn pawn-blue" id="pawnBlue1" data-player="blue" data-pawn-id="1" data-in-home="true" data-position="-1"></div>
                <div class="pawn pawn-blue" id="pawnBlue2" data-player="blue" data-pawn-id="2" data-in-home="true" data-position="-1"></div>
                <div class="pawn pawn-blue" id="pawnBlue3" data-player="blue" data-pawn-id="3" data-in-home="true" data-position="-1"></div>
                <div class="pawn pawn-blue" id="pawnBlue4" data-player="blue" data-pawn-id="4" data-in-home="true" data-position="-1"></div>
            </div>
            <div class="home-base-area home-yellow-area" id="homeYellowArea">
                <div class="pawn pawn-yellow" id="pawnYellow1" data-player="yellow" data-pawn-id="1" data-in-home="true" data-position="-1"></div>
                <div class="pawn pawn-yellow" id="pawnYellow2" data-player="yellow" data-pawn-id="2" data-in-home="true" data-position="-1"></div>
                <div class="pawn pawn-yellow" id="pawnYellow3" data-player="yellow" data-pawn-id="3" data-in-home="true" data-position="-1"></div>
                <div class="pawn pawn-yellow" id="pawnYellow4" data-player="yellow" data-pawn-id="4" data-in-home="true" data-position="-1"></div>
            </div>
            <div class="home-base-area home-green-area" id="homeGreenArea">
                <div class="pawn pawn-green" id="pawnGreen1" data-player="green" data-pawn-id="1" data-in-home="true" data-position="-1"></div>
                <div class="pawn pawn-green" id="pawnGreen2" data-player="green" data-pawn-id="2" data-in-home="true" data-position="-1"></div>
                <div class="pawn pawn-green" id="pawnGreen3" data-player="green" data-pawn-id="3" data-in-home="true" data-position="-1"></div>
                <div class="pawn pawn-green" id="pawnGreen4" data-player="green" data-pawn-id="4" data-in-home="true" data-position="-1"></div>
            </div>

            <!-- Área Central de Meta -->
            <div id="centralFinishArea" class="center-finish-area">FIN</div>

            <!-- Celdas del Tablero (15x15 grid) -->
            <!-- Top arm -->
            <div id="cell-1-7" class="board-cell" style="grid-area: 1 / 7 / 2 / 8;"></div>
            <div id="cell-1-8" class="board-cell safe-cell" style="grid-area: 1 / 8 / 2 / 9;"></div>
            <div id="cell-1-9" class="board-cell" style="grid-area: 1 / 9 / 2 / 10;"></div>
            <div id="cell-2-7" class="board-cell" style="grid-area: 2 / 7 / 3 / 8;"></div>
            <div id="cell-2-8" class="board-cell" style="grid-area: 2 / 8 / 3 / 9;"></div>
            <div id="cell-2-9" class="board-cell start-cell-blue" style="grid-area: 2 / 9 / 3 / 10;"></div>
            <div id="cell-3-7" class="board-cell" style="grid-area: 3 / 7 / 4 / 8;"></div>
            <div id="cell-3-8" class="board-cell goal-path-blue" style="grid-area: 3 / 8 / 4 / 9;"></div>
            <div id="cell-3-9" class="board-cell" style="grid-area: 3 / 9 / 4 / 10;"></div>
            <div id="cell-4-7" class="board-cell" style="grid-area: 4 / 7 / 5 / 8;"></div>
            <div id="cell-4-8" class="board-cell goal-path-blue" style="grid-area: 4 / 8 / 5 / 9;"></div>
            <div id="cell-4-9" class="board-cell" style="grid-area: 4 / 9 / 5 / 10;"></div>
            <div id="cell-5-7" class="board-cell" style="grid-area: 5 / 7 / 6 / 8;"></div>
            <div id="cell-5-8" class="board-cell goal-path-blue" style="grid-area: 5 / 8 / 6 / 9;"></div>
            <div id="cell-5-9" class="board-cell" style="grid-area: 5 / 9 / 6 / 10;"></div>
            <div id="cell-6-7" class="board-cell" style="grid-area: 6 / 7 / 7 / 8;"></div>
            <div id="cell-6-8" class="board-cell goal-path-blue" style="grid-area: 6 / 8 / 7 / 9;"></div>
            <div id="cell-6-9" class="board-cell" style="grid-area: 6 / 9 / 7 / 10;"></div>

            <!-- Right arm -->
            <div id="cell-7-10" class="board-cell" style="grid-area: 7 / 10 / 8 / 11;"></div>
            <div id="cell-7-11" class="board-cell" style="grid-area: 7 / 11 / 8 / 12;"></div>
            <div id="cell-7-12" class="board-cell" style="grid-area: 7 / 12 / 8 / 13;"></div>
            <div id="cell-7-13" class="board-cell" style="grid-area: 7 / 13 / 8 / 14;"></div>
            <div id="cell-7-14" class="board-cell safe-cell" style="grid-area: 7 / 14 / 8 / 15;"></div>
            <div id="cell-7-15" class="board-cell" style="grid-area: 7 / 15 / 8 / 16;"></div>
            <div id="cell-8-10" class="board-cell goal-path-yellow" style="grid-area: 8 / 10 / 9 / 11;"></div>
            <div id="cell-8-11" class="board-cell goal-path-yellow" style="grid-area: 8 / 11 / 9 / 12;"></div>
            <div id="cell-8-12" class="board-cell goal-path-yellow" style="grid-area: 8 / 12 / 9 / 13;"></div>
            <div id="cell-8-13" class="board-cell goal-path-yellow" style="grid-area: 8 / 13 / 9 / 14;"></div>
            <div id="cell-8-14" class="board-cell goal-path-yellow" style="grid-area: 8 / 14 / 9 / 15;"></div>
            <div id="cell-8-15" class="board-cell" style="grid-area: 8 / 15 / 9 / 16;"></div>
            <div id="cell-9-10" class="board-cell" style="grid-area: 9 / 10 / 10 / 11;"></div>
            <div id="cell-9-11" class="board-cell" style="grid-area: 9 / 11 / 10 / 12;"></div>
            <div id="cell-9-12" class="board-cell" style="grid-area: 9 / 12 / 10 / 13;"></div>
            <div id="cell-9-13" class="board-cell" style="grid-area: 9 / 13 / 10 / 14;"></div>
            <div id="cell-9-14" class="board-cell start-cell-yellow" style="grid-area: 9 / 14 / 10 / 15;"></div>
            <div id="cell-9-15" class="board-cell" style="grid-area: 9 / 15 / 10 / 16;"></div>

            <!-- Bottom arm -->
            <div id="cell-10-9" class="board-cell" style="grid-area: 10 / 9 / 11 / 10;"></div>
            <div id="cell-11-9" class="board-cell" style="grid-area: 11 / 9 / 12 / 10;"></div>
            <div id="cell-12-9" class="board-cell" style="grid-area: 12 / 9 / 13 / 10;"></div>
            <div id="cell-13-9" class="board-cell" style="grid-area: 13 / 9 / 14 / 10;"></div>
            <div id="cell-14-9" class="board-cell safe-cell" style="grid-area: 14 / 9 / 15 / 10;"></div>
            <div id="cell-15-9" class="board-cell" style="grid-area: 15 / 9 / 16 / 10;"></div>
            <div id="cell-10-8" class="board-cell goal-path-green" style="grid-area: 10 / 8 / 11 / 9;"></div>
            <div id="cell-11-8" class="board-cell goal-path-green" style="grid-area: 11 / 8 / 12 / 9;"></div>
            <div id="cell-12-8" class="board-cell goal-path-green" style="grid-area: 12 / 8 / 13 / 9;"></div>
            <div id="cell-13-8" class="board-cell goal-path-green" style="grid-area: 13 / 8 / 14 / 9;"></div>
            <div id="cell-14-8" class="board-cell goal-path-green" style="grid-area: 14 / 8 / 15 / 9;"></div>
            <div id="cell-15-8" class="board-cell" style="grid-area: 15 / 8 / 16 / 9;"></div>
            <div id="cell-10-7" class="board-cell" style="grid-area: 10 / 7 / 11 / 8;"></div>
            <div id="cell-11-7" class="board-cell" style="grid-area: 11 / 7 / 12 / 8;"></div>
            <div id="cell-12-7" class="board-cell" style="grid-area: 12 / 7 / 13 / 8;"></div>
            <div id="cell-13-7" class="board-cell" style="grid-area: 13 / 7 / 14 / 8;"></div>
            <div id="cell-14-7" class="board-cell start-cell-green" style="grid-area: 14 / 7 / 15 / 8;"></div>
            <div id="cell-15-7" class="board-cell" style="grid-area: 15 / 7 / 16 / 8;"></div>

            <!-- Left arm -->
            <div id="cell-9-6" class="board-cell" style="grid-area: 9 / 6 / 10 / 7;"></div>
            <div id="cell-9-5" class="board-cell" style="grid-area: 9 / 5 / 10 / 6;"></div>
            <div id="cell-9-4" class="board-cell" style="grid-area: 9 / 4 / 10 / 5;"></div>
            <div id="cell-9-3" class="board-cell" style="grid-area: 9 / 3 / 10 / 4;"></div>
            <div id="cell-9-2" class="board-cell safe-cell" style="grid-area: 9 / 2 / 10 / 3;"></div>
            <div id="cell-9-1" class="board-cell" style="grid-area: 9 / 1 / 10 / 2;"></div>
            <div id="cell-8-6" class="board-cell goal-path-red" style="grid-area: 8 / 6 / 9 / 7;"></div>
            <div id="cell-8-5" class="board-cell goal-path-red" style="grid-area: 8 / 5 / 9 / 6;"></div>
            <div id="cell-8-4" class="board-cell goal-path-red" style="grid-area: 8 / 4 / 9 / 5;"></div>
            <div id="cell-8-3" class="board-cell goal-path-red" style="grid-area: 8 / 3 / 9 / 4;"></div>
            <div id="cell-8-2" class="board-cell goal-path-red" style="grid-area: 8 / 2 / 9 / 3;"></div>
            <div id="cell-8-1" class="board-cell" style="grid-area: 8 / 1 / 9 / 2;"></div>
            <div id="cell-7-6" class="board-cell" style="grid-area: 7 / 6 / 8 / 7;"></div>
            <div id="cell-7-5" class="board-cell" style="grid-area: 7 / 5 / 8 / 6;"></div>
            <div id="cell-7-4" class="board-cell" style="grid-area: 7 / 4 / 8 / 5;"></div>
            <div id="cell-7-3" class="board-cell" style="grid-area: 7 / 3 / 8 / 4;"></div>
            <div id="cell-7-2" class="board-cell start-cell-red" style="grid-area: 7 / 2 / 8 / 3;"></div>
            <div id="cell-7-1" class="board-cell" style="grid-area: 7 / 1 / 8 / 2;"></div>
        </div>

        <!-- El contenedor del dado ahora está debajo del tablero -->
        <div class="dice-container" id="diceContainerWrapper">
            <div id="diceResult1" class="dice">?</div>
        </div>

        <div id="gameMessage" class="mt-4 text-xl font-semibold text-white text-center">¡Tira el dado para empezar!</div>
        <button id="resetGameButton" class="mt-4 px-8 py-3 bg-gradient-to-r from-red-500 to-pink-600 text-white text-xl font-bold rounded-full shadow-lg hover:from-red-600 hover:to-pink-700 focus:outline-none focus:ring-4 focus:ring-red-300 focus:ring-offset-2 focus:ring-offset-white transition-all duration-300 transform hover:-translate-y-1 active:scale-95">
            Reiniciar Juego
        </button>
    </div>

    <script>
        const diceResult1Element = document.getElementById('diceResult1');
        const diceContainerWrapper = document.getElementById('diceContainerWrapper');
        const gameMessageElement = document.getElementById('gameMessage');
        const parchisBoard = document.querySelector('.parchis-board');
        const resetGameButton = document.getElementById('resetGameButton');
        const currentPlayerAvatar = document.getElementById('currentPlayerAvatar');
        const currentPlayerName = document.getElementById('currentPlayerName');
        const centralFinishAreaElement = document.getElementById('centralFinishArea');
        const turnTimerBar = document.getElementById('turnTimerBar');
        const timerProgress = document.getElementById('timerProgress');
        const gameWrapper = document.querySelector('.game-wrapper');

        // Global state management object
        const gameState = {
            currentPlayerIndex: 0,
            currentDiceRoll: 0,
            waitingForPawnSelection: false,
            isBonusTurn: false, // True if player gets another turn (from 6 or 10-bonus, or 20-bonus)
            bonusMoveValue: 0, // 10 if 10-bonus, 20 if 20-bonus, 0 otherwise. Determines effective move amount.
            gameActive: true,
            consecutiveSixes: 0, // New: To track consecutive 6s for the 'three 6s' rule
            pawnMovedBySecondSix: null, // New: To store the pawn moved by the second 6 for the 'three 6s' rule
        };

        // Player definitions - Order: Red, Blue, Green, Yellow
        const players = ['red', 'blue', 'green', 'yellow'];
        const playerNames = {
            'red': 'Jugador Rojo',
            'blue': 'Jugador Azul',
            'yellow': 'Jugador Amarillo',
            'green': 'Jugador Verde'
        };
        const playerAvatarColors = {
            'red': 'bg-red-500',
            'blue': 'bg-blue-500',
            'yellow': 'bg-yellow-500',
            'green': 'bg-green-500'
        };

        // Timer variables
        let timerInterval;
        const totalTurnTime = 10;
        let timeLeft = totalTurnTime;

        const PAWN_MOVE_SPEED_MS = 200;

        // Definition of main path cells (52 cells, 0 to 51)
        const mainPathCellIds = [
            'cell-7-2', 'cell-7-3', 'cell-7-4', 'cell-7-5', 'cell-7-6', // Red horizontal
            'cell-6-7', 'cell-5-7', 'cell-4-7', 'cell-3-7', 'cell-2-7', 'cell-1-7', // Upwards
            'cell-1-8', // Corner top-middle
            'cell-1-9', 'cell-2-9', 'cell-3-9', 'cell-4-9', 'cell-5-9', 'cell-6-9', // Blue vertical
            'cell-7-10', 'cell-7-11', 'cell-7-12', 'cell-7-13', 'cell-7-14', 'cell-7-15', // Blue horizontal
            'cell-8-15', // Corner right-middle
            'cell-9-15', 'cell-9-14', 'cell-9-13', 'cell-9-12', 'cell-9-11', 'cell-9-10', // Yellow vertical
            'cell-10-9', 'cell-11-9', 'cell-12-9', 'cell-13-9', 'cell-14-9', 'cell-15-9', // Yellow horizontal
            'cell-15-8', // Corner bottom-middle
            'cell-15-7', 'cell-14-7', 'cell-13-7', 'cell-12-7', 'cell-11-7', 'cell-10-7', // Green vertical
            'cell-9-6', 'cell-9-5', 'cell-9-4', 'cell-9-3', 'cell-9-2', 'cell-9-1', // Green horizontal
            'cell-8-1' // Corner left-middle
            // Total 52 cells
        ];

        // Map start cells to their actual ID in `mainPathCellIds` for each player
        const playerStartPositionsOnMainPath = {
            'red': 'cell-7-2',
            'blue': 'cell-2-9',
            'yellow': 'cell-9-14',
            'green': 'cell-14-7'
        };

        // Entry point to goal lanes for each color (cell before entering their color)
        const playerGoalEntryPoints = {
            'red': 'cell-7-6', // Red pawn enters its goal path from this cell
            'blue': 'cell-6-9', // Blue pawn enters its goal path from this cell
            'yellow': 'cell-9-10', // Yellow pawn enters its goal path from this cell
            'green': 'cell-10-7' // Green pawn enters its goal path from this cell
        };

        // Map goal lanes for each player (6 cells)
        const playerGoalPathCellIds = {
            'red': ['cell-8-6', 'cell-8-5', 'cell-8-4', 'cell-8-3', 'cell-8-2', 'cell-8-1'],
            'blue': ['cell-6-8', 'cell-5-8', 'cell-4-8', 'cell-3-8', 'cell-2-8', 'cell-1-8'],
            'yellow': ['cell-9-13', 'cell-9-12', 'cell-9-11', 'cell-9-10', 'cell-9-9', 'cell-9-8'],
            'green': ['cell-10-8', 'cell-11-8', 'cell-12-8', 'cell-13-8', 'cell-14-8', 'cell-15-8']
        };

        // Indices (in mainPathCellIds) of safe cells (starred cells + all start cells)
        const safeCellsIndices = [
            mainPathCellIds.indexOf('cell-1-8'), // Starred cells
            mainPathCellIds.indexOf('cell-7-14'),
            mainPathCellIds.indexOf('cell-14-9'),
            mainPathCellIds.indexOf('cell-9-2'),
            // All starting cells are also safe
            mainPathCellIds.indexOf('cell-7-2'), // Red start
            mainPathCellIds.indexOf('cell-2-9'), // Blue start
            mainPathCellIds.indexOf('cell-9-14'), // Yellow start
            mainPathCellIds.indexOf('cell-14-7')  // Green start
        ].filter(index => index !== -1); // Filter out any -1s if a cell ID is not found

        const pawns = {
            red: [], blue: [], yellow: [], green: []
        };

        /**
         * Returns a pawn to its home base.
         * Sets its state to 'in home' and positions it visually within its home area grid.
         * @param {object} pawnObject The pawn object (from the 'pawns' array).
         */
        function returnPawnToHome(pawnObject) {
            pawnObject.inHome = true;
            pawnObject.position = -1; // Standard position for 'in home'
            pawnObject.element.dataset.position = -1;
            pawnObject.element.dataset.inHome = true;

            const homeBase = document.querySelector(`.home-${pawnObject.color}-area`);
            if (homeBase) {
                homeBase.appendChild(pawnObject.element);
                pawnObject.element.classList.add('pawn-in-home'); // Add class for grid positioning
                // Clear any absolute positioning styles
                pawnObject.element.style.left = '';
                pawnObject.element.style.top = '';
                pawnObject.element.style.transform = '';
            }
        }

        /**
         * Places a pawn onto a specific cell on the main board or goal path, or the central finish area.
         * Sets its state to 'on board/finished' and positions it visually.
         * @param {object} pawnObject The pawn object.
         * @param {HTMLElement} targetElement The target HTML element (board cell or central finish area).
         * @param {number} newGlobalPositionIndex The global position index (-2 for finished, 0-51 for main path, 52+ for goal path).
         */
        function placePawnOnBoard(pawnObject, targetElement, newGlobalPositionIndex) {
            pawnObject.inHome = false;
            pawnObject.position = newGlobalPositionIndex;
            pawnObject.element.dataset.position = newGlobalPositionIndex;
            pawnObject.element.dataset.inHome = false;

            pawnObject.element.classList.remove('pawn-in-home');

            // Set opacity to 0 *before* re-parenting to prevent flicker
            // Only do this if the pawn is actually changing parent (from home to board, or within board).
            const isChangingParent = (targetElement.id !== 'centralFinishArea' && pawnObject.element.parentElement !== parchisBoard);
            if (isChangingParent) {
                pawnObject.element.style.opacity = '0';
                // No need to set transition to 'none' if the CSS transition includes opacity
            }

            // Ensure the pawn element is a direct child of the parchisBoard
            // for absolute positioning to work correctly relative to it, unless it's going
            // to the central finish area (which has its own positioning).
            if (isChangingParent) {
                 parchisBoard.appendChild(pawnObject.element);
            }

            if (targetElement.id === 'centralFinishArea') {
                pawnObject.element.style.position = 'relative'; // For stacking in the central area
                pawnObject.element.style.left = '';
                pawnObject.element.style.top = '';
                pawnObject.element.style.transform = '';
                targetElement.appendChild(pawnObject.element);
                pawnObject.element.style.opacity = '1'; // Make it visible
            } else {
                pawnObject.element.style.position = 'absolute'; // Ensure absolute for board cells
                // Use requestAnimationFrame to ensure the browser has a chance to update
                // the DOM after re-parenting before we calculate its position.
                requestAnimationFrame(() => {
                    const boardRect = parchisBoard.getBoundingClientRect();
                    const cellRect = targetElement.getBoundingClientRect();

                    const pawnSizeOffset = pawnObject.element.offsetWidth / 2;
                    const targetX = (cellRect.left + (cellRect.width / 2)) - boardRect.left - pawnSizeOffset;
                    const targetY = (cellRect.top + (cellRect.height / 2)) - boardRect.top - pawnSizeOffset;

                    pawnObject.element.style.left = `${targetX}px`;
                    pawnObject.element.style.top = `${targetY}px`;
                    pawnObject.element.style.transform = 'translate(0,0)';
                    pawnObject.element.style.opacity = '1'; // Make it visible and trigger transition
                });
            }
        }

        // Function to initialize the board and pawns
        function initializeBoardAndPawns() {
            players.forEach(playerColor => {
                document.querySelectorAll(`.pawn-${playerColor}`).forEach(pawnElement => {
                    const pawnObject = {
                        element: pawnElement,
                        inHome: true,
                        position: -1, // -1 for home, -2 for finished
                        color: playerColor,
                        id: pawnElement.id
                    };
                    pawns[playerColor].push(pawnObject);
                    // Use the new function to place pawns in home initially
                    returnPawnToHome(pawnObject);
                });
            });
        }

        // Function to update the time bar
        function updateTimerBar() {
            const progress = (timeLeft / totalTurnTime) * 100;
            timerProgress.style.width = `${progress}%`;

            if (progress > 50) {
                timerProgress.style.backgroundColor = '#34d399';
            } else if (progress > 20) {
                timerProgress.style.backgroundColor = '#facc15';
            } else {
                timerProgress.style.backgroundColor = '#ef4444';
            }
        }

        // Function to start the turn timer
        function startTurnTimer() {
            clearInterval(timerInterval);
            timeLeft = totalTurnTime;
            updateTimerBar();

            // Dice is enabled here for the player to click it
            diceContainerWrapper.style.pointerEvents = 'auto'; 
            diceContainerWrapper.style.cursor = 'pointer'; // Ensure cursor indicates clickable

            timerInterval = setInterval(() => {
                timeLeft -= 0.1;
                if (timeLeft <= 0) {
                    timeLeft = 0;
                    handleTimerExpiration();
                }
                updateTimerBar();
            }, 100);
        }

        // Función para limpiar el temporizador
        function clearTurnTimer() {
            clearInterval(timerInterval);
            timeLeft = totalTurnTime;
            updateTimerBar();
            timerProgress.style.backgroundColor = '#34d399';
        }

        // Función cuando el temporizador expira
        function handleTimerExpiration() {
            clearTurnTimer();
            gameMessageElement.textContent = `¡Tiempo agotado para ${playerNames[players[gameState.currentPlayerIndex]]}!`;
            gameState.waitingForPawnSelection = false;
            document.querySelectorAll('.pawn').forEach(p => {
                p.classList.remove('movable');
                p.style.cursor = 'default';
                p.removeEventListener('click', tempPawnClickHandler);
            });
            // Reset consecutive sixes if turn ends by timeout
            gameState.consecutiveSixes = 0;
            gameState.pawnMovedBySecondSix = null;
            gameState.isBonusTurn = false; // Lose bonus turn if time runs out
            gameState.bonusMoveValue = 0;
            setTimeout(endTurn, 1500); 
        }

        // Function to animate pawn movement cell by cell
        function animatePawnMovement(pawnObject, cellsToAnimate, finalGlobalPositionIndex, finalTargetElement, callback) {
            let step = 0;

            function moveStep() {
                if (step < cellsToAnimate.length) {
                    const currentTargetCell = cellsToAnimate[step];
                    // Use placePawnOnBoard for each step of animation
                    let globalIdx = -1; // Default for unexpected cells
                    if (currentTargetCell.id === 'centralFinishArea') {
                        globalIdx = -2;
                    } else if (mainPathCellIds.includes(currentTargetCell.id)) {
                        globalIdx = mainPathCellIds.indexOf(currentTargetCell.id);
                    } else if (playerGoalPathCellIds[pawnObject.color].includes(currentTargetCell.id)) {
                        globalIdx = mainPathCellIds.length + playerGoalPathCellIds[pawnObject.color].indexOf(currentTargetCell.id);
                    }
                    placePawnOnBoard(pawnObject, currentTargetCell, globalIdx);
                    step++;
                    setTimeout(moveStep, PAWN_MOVE_SPEED_MS);
                } else {
                    // Final position update is crucial after animation
                    pawnObject.position = finalGlobalPositionIndex;
                    pawnObject.inHome = (finalGlobalPositionIndex === -1);
                    pawnObject.element.dataset.position = finalGlobalPositionIndex;
                    pawnObject.element.dataset.inHome = pawnObject.inHome;
                    
                    if (callback) {
                        callback();
                    }
                }
            }
            moveStep();
        }

        // Helper to get all pawns on a specific cell ID
        function getPawnsOnCell(cellId) {
            const allPawns = players.flatMap(color => pawns[color]);
            // Filter pawns whose parent element's ID matches the cellId
            return allPawns.filter(pawn => pawn.element.parentElement && pawn.element.parentElement.id === cellId);
        }

        // Helper to check if a barrier exists on a given cell ID
        function isBarrier(cellId) {
            // Barriers are pairs of same-colored pawns on the same non-safe cell
            if (cellId === 'centralFinishArea') return false; // Finish area cannot have barriers
            
            // Check if the cell is a safe cell based on safeCellsIndices
            const isCellGenerallySafe = safeCellsIndices.includes(mainPathCellIds.indexOf(cellId));

            if (isCellGenerallySafe) {
                return false; // Safe cells cannot form barriers that block passage (as per standard rules)
            }

            const pawnsOnCell = getPawnsOnCell(cellId);
            return pawnsOnCell.length === 2 && pawnsOnCell[0].color === pawnsOnCell[1].color;
        }

        // Function to calculate the path a pawn would traverse and its final destination
        // Returns { valid: boolean, finalTargetElement: HTMLElement, finalGlobalPosition: number, cellsToAnimate: HTMLElement[] }
        function calculatePawnTrajectory(pawn, moveAmount) {
            const playerColor = pawn.color;
            const mainPathLength = mainPathCellIds.length;
            const globalGoalEntryCellId = playerGoalEntryPoints[playerColor];
            const globalGoalEntryIndex = mainPathCellIds.indexOf(globalGoalEntryCellId); // Index in mainPathCellIds
            const goalPath = playerGoalPathCellIds[playerColor];

            let cellsToAnimate = [];
            let tempCurrentCellId = pawn.inHome ? null : pawn.element.parentElement.id; // Use parent element ID as current cell ID
            let tempCurrentPositionInMainPath = pawn.inHome ? -1 : mainPathCellIds.indexOf(tempCurrentCellId);
            let tempCurrentPositionInGoalPath = -1; // -1 if not in goal path

            if (pawn.inHome) {
                if (moveAmount !== 5) {
                    return { valid: false, reason: "Must roll 5 to leave home." }; // Rule: Must roll 5 to leave home
                }
                const startCellId = playerStartPositionsOnMainPath[playerColor];
                const startCellElement = document.getElementById(startCellId);
                cellsToAnimate.push(startCellElement);
                
                // After exiting home, pawn is on main path at its start cell
                tempCurrentCellId = startCellId;
                tempCurrentPositionInMainPath = mainPathCellIds.indexOf(startCellId);

            } else { // Pawn is already on the board or in a goal path
                // Determine initial path segment
                if (mainPathCellIds.includes(tempCurrentCellId)) {
                    tempCurrentPositionInMainPath = mainPathCellIds.indexOf(tempCurrentCellId);
                } else if (goalPath.includes(tempCurrentCellId)) {
                    tempCurrentPositionInGoalPath = goalPath.indexOf(tempCurrentCellId);
                } else {
                    return { valid: false, reason: "Invalid starting position for pawn." };
                }

                for (let i = 0; i < moveAmount; i++) {
                    let nextCellElement = null;
                    let nextCellId = null;

                    if (tempCurrentPositionInGoalPath !== -1) { // Pawn is in its goal path
                        if (tempCurrentPositionInGoalPath + 1 < goalPath.length) {
                            nextCellId = goalPath[tempCurrentPositionInGoalPath + 1];
                            nextCellElement = document.getElementById(nextCellId);
                            tempCurrentPositionInGoalPath++;
                        } else if (tempCurrentPositionInGoalPath + 1 === goalPath.length) {
                            // Reaches final goal
                            nextCellElement = centralFinishAreaElement;
                            nextCellId = 'centralFinishArea';
                            tempCurrentPositionInGoalPath++; // Mark as past goal path
                        } else {
                            return { valid: false, reason: "Overshot goal path (exact roll needed)." }; // Rule 8: Exceeds exact roll for goal path
                        }
                    } else { // Pawn is on the main path
                        const nextMainPathIndex = tempCurrentPositionInMainPath + 1;
                        // Check if the next step would lead into the goal path
                        if (mainPathCellIds[nextMainPathIndex] === globalGoalEntryCellId) { // It's moving onto the goal entry cell
                            nextCellId = globalGoalEntryCellId;
                            nextCellElement = document.getElementById(nextCellId);
                            tempCurrentPositionInMainPath++; // Stay on main path index for this cell
                        } else if (nextMainPathIndex > globalGoalEntryIndex && nextMainPathIndex <= mainPathLength + goalPath.length -1 ) {
                            // This means the pawn is past its global goal entry, so it should be in its own path
                            const stepsPastEntry = nextMainPathIndex - (globalGoalEntryIndex + 1); // +1 because entry point itself is on main path
                            if (stepsPastEntry < goalPath.length) {
                                nextCellId = goalPath[stepsPastEntry];
                                nextCellElement = document.getElementById(nextCellId);
                                tempCurrentPositionInGoalPath = stepsPastEntry;
                                tempCurrentPositionInMainPath = -1; // No longer on main path
                            } else {
                                // Overshot goal path (e.g. rolled too high to enter goal, but not exact for end)
                                return { valid: false, reason: "Overshot goal path entry." };
                            }
                        }
                        else {
                            if (nextMainPathIndex >= mainPathLength) {
                                // This means the pawn would "wrap around" the main path without entering its goal lane
                                // This is not allowed in Parchis (must enter goal lane if it passes its entry).
                                return { valid: false, reason: "Pawn tries to wrap main path (should enter goal)." };
                            }
                            nextCellId = mainPathCellIds[nextMainPathIndex];
                            nextCellElement = document.getElementById(nextCellId);
                            tempCurrentPositionInMainPath++;
                        }
                    }

                    if (!nextCellElement) {
                         return { valid: false, reason: "Calculated next cell does not exist." };
                    }

                    // Rule 7: Check for barrier on the *intermediate* cell
                    if (isBarrier(nextCellId)) {
                        return { valid: false, reason: "Barrier encountered on path." };
                    }

                    cellsToAnimate.push(nextCellElement);
                    tempCurrentCellId = nextCellId; // Update for next iteration
                }
            }

            let finalTargetElement = cellsToAnimate[cellsToAnimate.length - 1];
            let finalGlobalPosition;
            if (finalTargetElement.id === 'centralFinishArea') {
                finalGlobalPosition = -2;
            } else if (mainPathCellIds.includes(finalTargetElement.id)) {
                finalGlobalPosition = mainPathCellIds.indexOf(finalTargetElement.id);
            } else if (goalPath.includes(finalTargetElement.id)) {
                finalGlobalPosition = mainPathLength + goalPath.indexOf(finalTargetElement.id);
            } else {
                finalGlobalPosition = -1; // Should not happen for valid moves
            }

            // Rule 8: Exact roll to finish - specific check for final goal entry
            // This needs to be checked when the pawn is about to enter the final square.
            // If the move takes it to 'centralFinishArea', ensure it's exact.
            if (pawn.position >= mainPathLength && finalGlobalPosition === -2) {
                const currentGoalPathIndex = pawn.position - mainPathLength;
                if (currentGoalPathIndex + moveAmount !== goalPath.length) {
                    return { valid: false, reason: "Must roll exact number to enter final goal." };
                }
            }


            return {
                valid: true,
                finalTargetElement: finalTargetElement,
                finalGlobalPosition: finalGlobalPosition,
                cellsToAnimate: cellsToAnimate
            };
        }


        // Function to determine if a pawn can move
        function pawnCanMove(pawn, moveAmount, isFiveRoll) {
            const currentPlayerColor = players[gameState.currentPlayerIndex];
            const pawnsInHomeForCurrentPlayer = pawns[currentPlayerColor].filter(p => p.inHome).length > 0;

            // Rule 1: If 5 and pawns in home, non-home pawns cannot move
            if (!pawn.inHome && isFiveRoll && pawnsInHomeForCurrentPlayer) {
                return false;
            }
            // Rule 1: If in home, must roll 5
            if (pawn.inHome && moveAmount !== 5) {
                return false;
            }

            // Cannot move if already finished
            if (pawn.position === -2) {
                return false;
            }

            const trajectory = calculatePawnTrajectory(pawn, moveAmount);

            if (!trajectory.valid) {
                return false;
            }

            // Rule 6: Check destination cell for max two pawns
            // This check applies to all cells except the start cells when a pawn is *entering* it from home.
            const targetCellId = trajectory.finalTargetElement.id;
            const isTargetCellAStartCell = Object.values(playerStartPositionsOnMainPath).includes(targetCellId);

            if (trajectory.finalGlobalPosition !== -2) { // Don't check goal area for 2 pawns
                const pawnsOnTargetCell = getPawnsOnCell(targetCellId);
                
                // If the target cell is a start cell AND the current pawn is coming from home,
                // it's allowed to land on an occupied start cell (capture rule).
                // Otherwise, normal barrier rules apply.
                if (pawn.inHome && isTargetCellAStartCell) {
                    // This specific case is handled by checkAndEatOpponentPawns, no blockage here
                    // Still cannot land if already 2 pawns of *same* color for some reason, but that's less likely.
                    // For now, allow entry if from home to own start, as capture is next step.
                } else if (pawnsOnTargetCell.length >= 2) {
                    // If not a special "from home to start" case, prevent landing on cells with 2 pawns
                    return false;
                }
            }
            
            return true;
        }


        // Function to get movable pawns for the current player
        function getMovablePawns(effectiveMoveAmount, isFiveRoll) {
            const currentPlayerColor = players[gameState.currentPlayerIndex];
            const currentPlayerPawns = pawns[currentPlayerColor];
            let candidatePawns = [];

            // Rule 1: Prioritize 5 for pawns in home
            if (isFiveRoll) {
                const pawnsInHome = currentPlayerPawns.filter(p => p.inHome);
                if (pawnsInHome.length > 0) {
                    // If a 5 is rolled AND there are pawns in home, ONLY those pawns are movable.
                    return pawnsInHome.filter(pawn => pawnCanMove(pawn, effectiveMoveAmount, isFiveRoll));
                }
            }

            // If not a 5-from-home scenario OR no pawns in home, consider all pawns
            currentPlayerPawns.forEach(pawn => {
                if (pawnCanMove(pawn, effectiveMoveAmount, isFiveRoll)) {
                    candidatePawns.push(pawn);
                }
            });

            return candidatePawns;
        }


        // Function to roll the die
        const rollDice = () => {
            if (!gameState.gameActive || gameState.waitingForPawnSelection) return;

            gameState.currentDiceRoll = Math.floor(Math.random() * 6) + 1;
            let effectiveMoveAmount = gameState.currentDiceRoll;
            
            // Handle consecutive 6s
            if (gameState.currentDiceRoll === 6) {
                gameState.consecutiveSixes++;
            } else {
                gameState.consecutiveSixes = 0; // Reset if not a 6
                gameState.pawnMovedBySecondSix = null; // Clear the pawn tracking
            }

            if (gameState.consecutiveSixes === 3) {
                gameMessageElement.textContent = `¡Has sacado tres 6s consecutivos!`;
                
                if (gameState.pawnMovedBySecondSix && gameState.pawnMovedBySecondSix.position !== -2) {
                    // Check if the pawn is NOT already in the goal path
                    const pawnCurrentGlobalPos = gameState.pawnMovedBySecondSix.position;
                    const pawnColor = gameState.pawnMovedBySecondSix.color;
                    const goalPathStartGlobalIndex = mainPathCellIds.length; // Index where goal paths start
                    
                    if (pawnCurrentGlobalPos < goalPathStartGlobalIndex) { // If it's on main path
                        returnPawnToHome(gameState.pawnMovedBySecondSix);
                        gameMessageElement.textContent += ` La ficha ${playerNames[pawnColor]} movida con el segundo 6 vuelve a casa.`;
                    } else { // It's in the final goal path
                        gameMessageElement.textContent += ` La ficha ya estaba en el pasillo final, se queda ahí.`;
                    }
                } else if (gameState.pawnMovedBySecondSix && gameState.pawnMovedBySecondSix.position === -2) {
                     gameMessageElement.textContent += ` La ficha ya estaba en la meta final, se queda ahí.`;
                } else {
                    gameMessageElement.textContent += ` No se identificó la ficha del segundo 6 para devolver.`;
                }

                gameState.consecutiveSixes = 0; // Reset for next turn
                gameState.pawnMovedBySecondSix = null;
                gameState.isBonusTurn = false; // No bonus turn from this
                gameState.bonusMoveValue = 0;
                diceResult1Element.textContent = gameState.currentDiceRoll; // Show the 6
                diceContainerWrapper.style.pointerEvents = 'none'; // Disable dice temporarily
                diceContainerWrapper.style.cursor = 'default';
                setTimeout(endTurn, 2500); // End turn after message
                return; // Exit the function, no pawn movement this turn
            }


            // Rule 4: If 6 and all pawns out of home, move 7 spaces (only applies if not 3 consecutive 6s)
            const currentPlayerColor = players[gameState.currentPlayerIndex];
            const currentPlayerPawns = pawns[currentPlayerColor];
            const allPawnsAreOut = currentPlayerPawns.every(p => !p.inHome && p.position !== -2); // Check if all are on board or finished

            if (gameState.currentDiceRoll === 6 && allPawnsAreOut) {
                effectiveMoveAmount = 7;
                gameMessageElement.textContent = `Has sacado un ${gameState.currentDiceRoll} y todas tus fichas están fuera. ¡Avanzas 7 casillas!`;
            } else {
                gameMessageElement.textContent = `Has sacado un ${gameState.currentDiceRoll}.`;
            }

            diceResult1Element.textContent = '?';
            diceResult1Element.classList.add('roll-animation');
            diceContainerWrapper.style.pointerEvents = 'none'; // Disable dice during roll animation
            diceContainerWrapper.style.cursor = 'default'; // Change cursor during animation

            setTimeout(() => {
                diceResult1Element.textContent = gameState.currentDiceRoll;
                diceResult1Element.classList.remove('roll-animation');
                // diceContainerWrapper.style.pointerEvents is handled by startTurnTimer/endTurn

                let movablePawns = getMovablePawns(effectiveMoveAmount, gameState.currentDiceRoll === 5);
                
                if (movablePawns.length > 0) {
                    gameState.waitingForPawnSelection = true;
                    gameMessageElement.textContent += ` Haz clic en un peón para moverlo.`;
                    highlightMovablePawns(movablePawns);
                    diceContainerWrapper.style.pointerEvents = 'none'; // Disable dice during pawn selection
                    diceContainerWrapper.style.cursor = 'default';
                } else {
                    gameMessageElement.textContent = `No hay movimientos posibles para ${playerNames[currentPlayerColor]}.`;
                    gameState.isBonusTurn = false; // No re-roll if blocked
                    gameState.bonusMoveValue = 0; // Clear any pending bonus if any
                    setTimeout(endTurn, 1500); // Wait a bit before switching turn
                }

            }, 700);
        };

        // Highlight movable pawns
        function highlightMovablePawns(movablePawns) {
            document.querySelectorAll('.pawn').forEach(p => {
                p.classList.remove('movable');
                p.style.cursor = 'default';
                p.removeEventListener('click', tempPawnClickHandler);
            });

            movablePawns.forEach(pawn => {
                if (pawn.element.style.display !== 'none') {
                    pawn.element.classList.add('movable');
                    pawn.element.style.cursor = 'pointer';
                    pawn.element.addEventListener('click', tempPawnClickHandler);
                }
            });
        }

        // Temporary click handler for highlighted pawns
        function tempPawnClickHandler(event) {
            const clickedElement = event.currentTarget;
            const pawnObject = pawns[players[gameState.currentPlayerIndex]].find(p => p.element === clickedElement);

            let moveAmountToUse = gameState.bonusMoveValue > 0 ? gameState.bonusMoveValue : gameState.currentDiceRoll;

            // Re-check rule 4 if it's the current roll that grants 7, not a bonus 10.
            const currentPlayerPawns = pawns[players[gameState.currentPlayerIndex]];
            const allPawnsAreOut = currentPlayerPawns.every(p => !p.inHome && p.position !== -2);
            if (gameState.currentDiceRoll === 6 && allPawnsAreOut && gameState.bonusMoveValue === 0) {
                moveAmountToUse = 7;
            }

            if (pawnObject && gameState.waitingForPawnSelection && clickedElement.classList.contains('movable')) {
                // Perform a final check before moving, in case rules interacted unexpectedly
                if (pawnCanMove(pawnObject, moveAmountToUse, gameState.currentDiceRoll === 5)) {
                     handlePawnMovement(pawnObject, moveAmountToUse);
                } else {
                    gameMessageElement.textContent = `Movimiento inválido para esta ficha con ${moveAmountToUse}. Intenta otra.`;
                    highlightMovablePawns(getMovablePawns(moveAmountToUse, gameState.currentDiceRoll === 5));
                }
            }
        }


        // Main pawn movement logic (now handles cell-by-cell animation)
        function handlePawnMovement(pawnObject, moveAmount) {
            clearTurnTimer();
            gameState.waitingForPawnSelection = false;

            document.querySelectorAll('.pawn').forEach(p => {
                p.classList.remove('movable');
                p.style.cursor = 'default';
                p.removeEventListener('click', tempPawnClickHandler);
            });

            // Store pawn for 3 consecutive 6s rule if this is the second 6
            if (gameState.currentDiceRoll === 6 && gameState.consecutiveSixes === 2) {
                gameState.pawnMovedBySecondSix = pawnObject;
            } else if (gameState.currentDiceRoll !== 6) {
                gameState.pawnMovedBySecondSix = null; // Clear if no longer rolling 6s
            }

            const playerColor = pawnObject.color;
            const trajectory = calculatePawnTrajectory(pawnObject, moveAmount);

            if (!trajectory.valid) {
                console.error("Invalid trajectory calculated:", trajectory.reason);
                gameMessageElement.textContent = `Error: Movimiento inválido para ${playerColor}. (${trajectory.reason})`;
                endTurn();
                return;
            }

            animatePawnMovement(pawnObject, trajectory.cellsToAnimate, trajectory.finalGlobalPosition, trajectory.finalTargetElement, () => {
                const didCaptureOccur = checkAndEatOpponentPawns(pawnObject, trajectory.finalTargetElement.id);

                if (trajectory.finalGlobalPosition === -2) { // Pawn reached final goal
                    gameMessageElement.textContent = `¡Peón ${playerColor.charAt(0).toUpperCase() + playerColor.slice(1)} llegó a la meta final! 🎉`;
                    launchConfetti();
                    checkWinCondition(); // This sets gameActive = false if all 4 pawns finished

                    // Rule 9: 10-space bonus move (if not game end, and not a 20-bonus already in progress)
                    if (gameState.gameActive && gameState.bonusMoveValue !== 20) { 
                        gameState.bonusMoveValue = 10;
                        gameState.isBonusTurn = true; // This player gets a bonus turn for 10
                        gameState.currentDiceRoll = 0; // Clear the dice roll as it's a bonus move now
                        diceResult1Element.textContent = '?'; // Reset dice visually for the bonus move

                        let movablePawnsForBonus = getMovablePawns(gameState.bonusMoveValue, false);

                        if (movablePawnsForBonus.length > 0) {
                            gameMessageElement.textContent += ` Ahora avanza 10 casillas con otra de tus fichas por llegar a la meta.`;
                            gameState.waitingForPawnSelection = true;
                            highlightMovablePawns(movablePawnsForBonus);
                            startTurnTimer(); // Restart timer for bonus move selection
                        } else {
                            gameMessageElement.textContent += ` No hay fichas para mover 10 casillas. Turno terminado.`;
                            gameState.isBonusTurn = false; // No bonus move possible
                            gameState.bonusMoveValue = 0;
                            setTimeout(endTurn, 1500); // End turn as no bonus move could be made
                        }
                    } else {
                        // Game ended, or 20-bonus is already taking precedence, no further bonus
                        endTurn();
                    }
                } else if (didCaptureOccur) { // Only check for 20-bonus if capture occurred and pawn didn't reach goal
                    gameState.bonusMoveValue = 20; // Set 20-space bonus
                    gameState.isBonusTurn = true; // This player gets another turn
                    gameState.currentDiceRoll = 0; // Clear the dice roll as it's a bonus move now
                    diceResult1Element.textContent = '?'; // Reset dice visually for the bonus move

                    let movablePawnsForBonus = getMovablePawns(gameState.bonusMoveValue, false);

                    if (movablePawnsForBonus.length > 0) {
                        gameMessageElement.textContent += ` ¡Tienes un avance de 20 casillas por la captura! Elige otra ficha.`;
                        gameState.waitingForPawnSelection = true;
                        highlightMovablePawns(movablePawnsForBonus);
                        startTurnTimer();
                    } else {
                        gameMessageElement.textContent += ` No hay fichas para mover 20 casillas. Turno terminado.`;
                        gameState.isBonusTurn = false;
                        gameState.bonusMoveValue = 0;
                        setTimeout(endTurn, 1500);
                    }
                } else {
                    // Normal move completed, no capture, no goal reached
                    // Rule 5: Player who rolled an initial 6 plays again (and it's not a bonus move previously triggered)
                    if (gameState.currentDiceRoll === 6 && gameState.bonusMoveValue === 0 && !gameState.isBonusTurn) {
                        gameState.isBonusTurn = true; // Set flag to give another turn
                        gameMessageElement.textContent += ` ¡Has sacado un 6! Juegas de nuevo.`;
                        setTimeout(endTurn, 1500); // Proceed to end turn logic which handles isBonusTurn
                    } else {
                        gameState.isBonusTurn = false; // Reset for next turn
                        gameState.bonusMoveValue = 0; // Clear any bonus values
                        setTimeout(endTurn, 1500); // Proceed to end turn logic
                    }
                }
            });
        }

        // Function to check and eat opponent pawns
        // Returns true if a capture occurred, false otherwise.
        function checkAndEatOpponentPawns(movedPawn, finalCellId) {
            let captureHappened = false;

            // Find pawns on the target cell, excluding the pawn that just moved there
            const pawnsOnTargetCell = getPawnsOnCell(finalCellId).filter(p => p.id !== movedPawn.id);
            
            // Check if the target cell is a start cell for *any* player
            const isTargetCellAStartCell = Object.values(playerStartPositionsOnMainPath).includes(finalCellId);
            // Check if the target cell is a safe cell (starred)
            const isTargetCellStarredSafe = safeCellsIndices.includes(mainPathCellIds.indexOf(finalCellId)) && !isTargetCellAStartCell; // Exclude start cells from this definition of "starred safe" to apply special rule

            if (isTargetCellStarredSafe) {
                // If it's a standard starred safe cell, no capture, even if opponents are there.
                gameMessageElement.textContent += ` Casilla segura.`;
                return false;
            }

            // Rule: Capture on exit square (own start cell)
            const movedPawnStartCellId = playerStartPositionsOnMainPath[movedPawn.color];
            if (finalCellId === movedPawnStartCellId) {
                const opponentPawnsOnStart = pawnsOnTargetCell.filter(p => p.color !== movedPawn.color);
                
                if (opponentPawnsOnStart.length > 0) {
                    // "la última ficha que hubiera llegado a la casilla" - simplified to just capture one.
                    // For simplicity, we'll eat the first opponent pawn found. True "last to arrive" would require more state.
                    const pawnToEat = opponentPawnsOnStart[0];
                    returnPawnToHome(pawnToEat);
                    gameMessageElement.textContent += ` ¡${movedPawn.color.charAt(0).toUpperCase() + movedPawn.color.slice(1)} salió y comió una ficha ${pawnToEat.color} en su salida!`;
                    captureHappened = true;
                }
            } else {
                // Normal capture logic for non-start, non-starred safe cells on main path
                if (!mainPathCellIds.includes(finalCellId)) return false; // Only captures on main path
                
                // If it's not a safe cell (neither start nor starred safe), then a capture is possible
                const opponentPawns = pawnsOnTargetCell.filter(p => p.color !== movedPawn.color);

                if (opponentPawns.length > 0) {
                    const pawnToEat = opponentPawns[0]; // Eat the first opponent pawn found
                    returnPawnToHome(pawnToEat);
                    gameMessageElement.textContent += ` ¡${movedPawn.color.charAt(0).toUpperCase() + movedPawn.color.slice(1)} comió una ficha ${pawnToEat.color}!`;
                    captureHappened = true;
                }
            }
            return captureHappened;
        }

        // Function to check win condition
        function checkWinCondition() {
            const currentPlayerColor = players[gameState.currentPlayerIndex];
            const pawnsInGoal = pawns[currentPlayerColor].filter(p => p.position === -2);

            if (pawnsInGoal.length === 4) {
                gameMessageElement.textContent = `¡El ${playerNames[currentPlayerColor]} ha ganado el juego! 🎉🎉🎉`;
                launchConfetti();
                gameState.gameActive = false;
                clearTurnTimer();
                diceContainerWrapper.style.pointerEvents = 'none';
                document.querySelectorAll('.pawn').forEach(p => {
                    p.classList.remove('movable');
                    p.style.cursor = 'default';
                    p.removeEventListener('click', tempPawnClickHandler);
                });
            }
        }

        // Switch to the next player's turn or let current player play again
        function endTurn() {
            clearTurnTimer();
            gameState.waitingForPawnSelection = false; // Ensures pawn selection flag is reset
            document.querySelectorAll('.pawn').forEach(p => {
                p.classList.remove('movable');
                p.style.cursor = 'default';
                p.removeEventListener('click', tempPawnClickHandler);
            });

            if (gameState.gameActive) { // Only proceed if game is still active
                if (!gameState.isBonusTurn) { // Only switch player if not a bonus turn
                    gameState.currentPlayerIndex = (gameState.currentPlayerIndex + 1) % players.length;
                }
                // Reset bonus states if turn is actually switching or a bonus turn was just handled
                if (!gameState.isBonusTurn || gameState.bonusMoveValue === 10 || gameState.bonusMoveValue === 20) { 
                    gameState.isBonusTurn = false;
                    gameState.bonusMoveValue = 0;
                    // Keep consecutiveSixes for current player if they have another turn from a 6.
                    // Otherwise, reset if turn is actually switching.
                    if (gameState.currentDiceRoll !== 6 || gameState.bonusMoveValue !== 0) { // If it was NOT a 6, or it was a bonus move, reset consecutive 6s
                        gameState.consecutiveSixes = 0;
                        gameState.pawnMovedBySecondSix = null;
                    }
                    gameState.currentDiceRoll = 0; // Clear dice for new player or if bonus consumed
                    diceResult1Element.textContent = '?'; // Visual reset
                } else if (gameState.isBonusTurn && gameState.currentDiceRoll === 6) {
                    // It's a 6-reroll bonus turn, keep isBonusTurn true, dice value visible, and consecutiveSixes.
                }
                
                startNewTurn(); // Start turn for the next player (or current if bonus)
            } else {
                // Game has ended, stop any further turn logic
                diceContainerWrapper.style.pointerEvents = 'none';
                diceContainerWrapper.style.cursor = 'default';
            }
        }

        // Starts a new turn (either for next player or current player for bonus)
        function startNewTurn() {
            clearTurnTimer();
            const nextPlayerColor = players[gameState.currentPlayerIndex];
            
            currentPlayerAvatar.classList.remove(...Object.values(playerAvatarColors));
            currentPlayerAvatar.classList.add(playerAvatarColors[nextPlayerColor]);
            currentPlayerName.textContent = playerNames[nextPlayerColor];

            // Dice result is kept if it's a bonus turn, otherwise reset.
            if (!gameState.isBonusTurn || (gameState.bonusMoveValue !== 0)) { // If it's a bonus move (10 or 20), dice should be '?'
                diceResult1Element.textContent = '?';
            } else if (gameState.isBonusTurn && gameState.currentDiceRoll !== 0) { // Keep previous roll visible for 6-reroll
                 diceResult1Element.textContent = gameState.currentDiceRoll;
            }
            
            let message = `Turno de ${playerNames[nextPlayerColor]}.`;
            if (gameState.bonusMoveValue === 10) {
                message += ` ¡Mueve 10 casillas!`;
            } else if (gameState.bonusMoveValue === 20) {
                 message += ` ¡Mueve 20 casillas!`;
            } else if (gameState.isBonusTurn && gameState.currentDiceRoll === 6) {
                message += ` ¡Juegas de nuevo! Tira el dado.`;
            } else {
                message += ` ¡Tira el dado!`;
            }
            gameMessageElement.textContent = message;


            diceContainerWrapper.style.pointerEvents = 'auto'; // Enable dice for new turn
            diceContainerWrapper.style.cursor = 'pointer'; // Ensure cursor indicates clickable
            if (gameState.bonusMoveValue === 10 || gameState.bonusMoveValue === 20) {
                // If it's a bonus move, skip dice roll and go straight to pawn selection
                gameState.waitingForPawnSelection = true;
                highlightMovablePawns(getMovablePawns(gameState.bonusMoveValue, false)); // No 5-roll context for bonus moves
                diceContainerWrapper.style.pointerEvents = 'none'; // Dice disabled during bonus pawn selection
                diceContainerWrapper.style.cursor = 'default';
                startTurnTimer();
            } else {
                startTurnTimer(); // Start timer for the new turn
            }
        }

        // Confetti setup and launch
        const confettiColors = ['#ff6f61', '#6b5b95', '#88b04b', '#f7cac9', '#92a8d1', '#f0a8c2'];
        const launchConfetti = () => {
            const confettiCount = 50;
            for (let i = 0; i < confettiCount; i++) {
                const confetti = document.createElement('div');
                confetti.classList.add('confetti');
                confetti.style.left = Math.random() * 100 + 'vw';
                confetti.style.backgroundColor = confettiColors[Math.floor(Math.random() * confettiColors.length)];
                confetti.style.animationDelay = Math.random() * 0.8 + 's';
                document.body.appendChild(confetti);
                confetti.addEventListener('animationend', () => {
                    confetti.remove();
                });
            }
        };

        // Function to reset the game
        function resetGame() {
            gameState.gameActive = true;
            gameState.currentPlayerIndex = 0;
            gameState.currentDiceRoll = 0;
            gameState.waitingForPawnSelection = false;
            gameState.isBonusTurn = false;
            gameState.bonusMoveValue = 0;
            gameState.consecutiveSixes = 0; // Reset new state variables
            gameState.pawnMovedBySecondSix = null; // Reset new state variables

            clearTurnTimer();

            players.forEach(playerColor => {
                pawns[playerColor].forEach(pawnObject => {
                    returnPawnToHome(pawnObject); // Use new function to place pawns back in home visually
                });
            });

            currentPlayerAvatar.classList.remove(...Object.values(playerAvatarColors));
            currentPlayerAvatar.classList.add(playerAvatarColors['red']);
            currentPlayerName.textContent = playerNames['red'];

            diceResult1Element.textContent = '?'; // Reset dice on full game reset
            
            document.querySelectorAll('.confetti').forEach(c => c.remove());
            document.querySelectorAll('.pawn').forEach(p => {
                p.classList.remove('movable');
                p.style.cursor = 'default';
                p.removeEventListener('click', tempPawnClickHandler);
            });

            startNewTurn(); // Start the first turn properly
        }

        // Initialization on window load
        window.addEventListener('load', () => {
            initializeBoardAndPawns();
            resetGame();
            diceContainerWrapper.addEventListener('click', rollDice); 
            resetGameButton.addEventListener('click', resetGame);
        });
    </script>
</body>
</html>
