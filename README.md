# Hangman · El Ahorcado

Miniproyecto 2: juego del ahorcado desarrollado en **Java** con **JavaFX**, aplicando una arquitectura **MVC** con una capa de persistencia en archivos de texto.

## Características

- Interfaz gráfica de escritorio con JavaFX.
- Palabra secreta elegida al azar desde `palabras.txt` (más de 400 palabras en español).
- **6 intentos** por partida.
- **Dibujo progresivo del ahorcado**: aparece una parte del muñeco por cada fallo.
- **Vidas en corazones**: corazones rojos para las vidas restantes y grises para las perdidas.
- **Teclado QWERTY virtual**:
  - Letras acertadas en **verde**.
  - Letras falladas en **gris**.
  - Letras usadas bloqueadas (no se pueden volver a pulsar).
- Juego con **teclado físico** o haciendo **clic** en el teclado virtual.
- **Modo claro / oscuro** con fondo oscuro `#161718`.
- **Historial de partidas** guardado en `historial.txt` y visible desde la aplicación.
- **Confirmación antes de cerrar** la ventana.

## Reglas del juego

1. Escribe tu nombre (no puede estar vacío ni contener comas) y pulsa **Nueva partida**.
2. Pulsa una letra o haz clic en el teclado virtual.
3. Si la letra está en la palabra, se revela en las casillas.
4. Si no está, se pierde un intento y aparece una parte del ahorcado.
5. Las letras repetidas o los caracteres inválidos **no descuentan intentos**.
6. Ganas al descubrir toda la palabra; pierdes al llegar a **6 errores**.
7. Al terminar, el resultado se guarda automáticamente en el historial.

## Estructura del proyecto

```text
Miniproyecto_2_Hangman/
├── src/
│   ├── Main.java                        # Punto de entrada (JavaFX Application)
│   ├── controlador/
│   │   └── Controlador.java             # Eventos, clics y coordinación MVC
│   ├── modelo/
│   │   ├── Partida.java                 # Reglas y estado de la partida
│   │   ├── EstadoPartida.java           # EN_CURSO, VICTORIA, DERROTA
│   │   └── ResultadoJugada.java         # ACIERTO, ERROR, REPETIDA, INVALIDA...
│   ├── vista/
│   │   ├── Vista.java                   # Interfaz gráfica y temas
│   │   └── DibujoAhorcado.java          # Dibujo del ahorcado en Canvas
│   └── persistencia/
│       ├── RepositorioPalabras.java     # Lectura de palabras.txt
│       ├── RepositorioHistorial.java    # Lectura/escritura de historial.txt
│       ├── RegistroPartida.java         # Registro de una partida
│       └── PalabrasNoDisponiblesException.java
├── palabras.txt                         # Lista de palabras del juego
├── historial.txt                        # Historial generado al jugar (ignorado por Git)
├── .gitignore
└── README.md
```

## Requisitos

- **JDK 27** (o compatible con el SDK de JavaFX usado).
- **JavaFX SDK 27.0.1.1**.
- Opcional: **Visual Studio Code** con el Extension Pack for Java.

## Cómo ejecutar

> Importante: ejecuta siempre desde la **raíz del proyecto**, porque `palabras.txt` e `historial.txt` se buscan con rutas relativas.

### Opción 1: Visual Studio Code

1. Instala el **Extension Pack for Java**.
2. Verifica que `.vscode/settings.json` y `.vscode/launch.json` apunten a la ruta correcta del SDK de JavaFX en tu equipo.
3. Abre `src/Main.java` y pulsa **F5**, o usa **Run > Launch Main**.

### Opción 2: Línea de comandos (Windows PowerShell)

```powershell
$javafx = "D:/UV/javafx-sdk-27.0.1.1/lib"
$files = Get-ChildItem -Path src -Recurse -Filter *.java | ForEach-Object { $_.FullName }

javac --module-path $javafx --add-modules javafx.controls -d out $files
java --module-path $javafx --add-modules javafx.controls -cp out Main
```

### Opción 3: Línea de comandos (Linux / macOS)

```bash
JAVAFX=/ruta/al/javafx-sdk-27.0.1.1/lib

javac --module-path "$JAVAFX" --add-modules javafx.controls -d out $(find src -name "*.java")
java --module-path "$JAVAFX" --add-modules javafx.controls -cp out Main
```

## Formato de los archivos de datos

### `palabras.txt`

Una palabra por línea, en minúsculas y codificación UTF-8:

```text
computador
algoritmo
ventana
```

Las palabras están escritas sin acentos ni `ñ` para que puedan formarse con el teclado de la A a la Z del juego.

### `historial.txt`

Cada partida se guarda en una línea con formato:

```text
nombre,palabra,resultado,errores
```

Ejemplo:

```text
lohar,ventana,Victoria,4
kirk,nube,Derrota,6
```

El archivo se crea automáticamente si no existe.

## Solución de problemas

- **`JavaFX runtime components are missing`**: agrega `--module-path` y `--add-modules javafx.controls` al ejecutar.
- **`No se puede leer el archivo de palabras`**: asegúrate de ejecutar desde la raíz del proyecto y de que `palabras.txt` exista.
- **Acentos o caracteres extraños**: guarda los archivos `.java` y `.txt` en UTF-8.
- **El historial no aparece**: el archivo `historial.txt` se genera al terminar la primera partida.

## Notas

- `historial.txt` está incluido en `.gitignore` porque es un archivo generado en tiempo de ejecución.
- La configuración de `.vscode/` también se ignora porque contiene rutas absolutas propias de cada máquina.
- Proyecto con fines académicos.
