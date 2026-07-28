# LinOLS
LinOLS es un software de chiptuning gratuito y de código abierto, similar a WinOLS.

# LinOLS - Software de Chiptuning

LinOLS es un software de chiptuning gratuito y de código abierto. Permite el mapeo y remapeo avanzado de ECU para sintonización y optimización, similar a WinOLS. LinOLS está construido con Python y proporciona una interfaz gráfica de usuario para facilitar la interacción y visualización de datos.

## Características

- Mapeo y remapeo avanzado de ECU.
- Graficado y visualización de datos con `matplotlib`.
- Personalizable para adaptarse a diversas necesidades de sintonización de ECU.

## Cómo ejecutar LinOLS fácilmente
Puedes descargar un `executable` que se encuentra en el mapa `executable` de este repositorio.

Y luego simplemente ejecútalo con `./LinOLS`.

Importante: Si instalas el ejecutable, lo único que necesitas descargar es `zenity`, si aún no lo tienes.

## Prerrequisitos

### Requisitos del Sistema

- **Sistema Operativo**: Basado en Linux (Ubuntu, Arch u otras distribuciones).
- **Python 3**: Asegúrate de tener instalado Python 3.x.
  - Verifica si Python está instalado: `python3 --version`
  - Si no está instalado, puedes instalarlo usando el gestor de paquetes de tu sistema.

### Dependencias Requeridas

#### Dependencias de Python

- **matplotlib**: Una librería de graficado para Python utilizada para la representación gráfica.
  
  Para instalar `matplotlib`, usa `pip`:
  ```bash
  pip install matplotlib
  ```

- **customtkinter**: Una librería de GUI para Python utilizada para crear aplicaciones de interfaz gráfica.
  
  Para instalar `customtkinter`, usa `pip`:
  ```bash
  pip install customtkinter
  ```

- **tkinter**: Una librería de GUI para Python utilizada para crear aplicaciones de interfaz gráfica.

  Para instalar `tkinter`, usa el `gestor de paquetes` de tu distro:
  
  Distros basadas en Arch:
  ```bash
  sudo pacman -S tk
  ```
  Distros basadas en Ubuntu/Debian:
  ```bash
  sudo apt install python3-tk
  ```
  Distros basadas en Fedora:
  ```bash
  sudo dnf install python3-tkinter
  ```

#### Otras Dependencias

- **zenity**: Un paquete para distros Gnu/Linux utilizado para crear elementos como diálogos de archivos.

  Para instalar `zenity`, usa el `gestor de paquetes` de tu distro:
  
  Distros basadas en Arch:
  ```bash
  sudo pacman -S zenity
  ```
  Distros basadas en Ubuntu/Debian:
  ```bash
  sudo apt install zenity
  ```
  Distros basadas en Fedora:
  ```bash
  sudo dnf install zenity
  ```

## Cómo ejecutar LinOLS
Cuando hayas instalado todas las dependencias y estén funcionando correctamente, puedes ejecutar LinOLS usando el siguiente comando:
```bash
python3 main.py
```

## Cómo crear un ejecutable
Para crear un ejecutable, debes usar `pyinstaller`, una librería de Python para crear ejecutables.
Puedes instalar `pyinstaller` usando `pip`:
```bash
pip install pyinstaller
```
Una vez que tengas instalado pyinstaller, puedes ejecutar este comando en el `"directorio de LinOLS"`:
```bash
pyinstaller --onefile --windowed --hidden-import='PIL._tkinter_finder' main.py
```

## Acceso Directo de Escritorio
Si lo deseas, puedes usar la plantilla de acceso directo de escritorio proporcionada llamada: `LinOLS.desktop`.
  
También puedes encontrar un icono llamado: `icon.png`.

Lo único que necesitas editar es `Exec` e `Icon`.

## Instrucciones
### Pestaña de Texto (Text Tab)
Puedes seleccionar múltiples números manteniendo presionado el `clic izquierdo` y luego arrastrando el ratón. Solo puedes arrastrar de arriba hacia abajo.

`16-bit Lo-Hi and 16-Bit Hi-Lo` sirven para cambiar el orden de los bytes; cambiar el modo BORRARÁ cualquier cambio realizado.

El botón `Selected: #` sirve para mostrar cuántos números tienes seleccionados actualmente.

El cuadro `Columns box` se utiliza para cambiar el número de columnas.

El cuadro `Shift box` se utiliza para cambiar el valor de desplazamiento, lo que básicamente mueve cada valor x veces hacia la derecha.

`Text to 2D` se utiliza para mostrar dónde se encuentran el valor o los valores seleccionados en el modo 2D.

`Copy` se utiliza para copiar valores a Excel o LibreCalc.

`Paste` se utiliza para pegar valores desde Excel o LibreCalc en tu archivo.

`Undo` para deshacer cualquier cambio.

`Redo` para rehacer cualquier cambio.

### Pestaña 2D (2D Tab)
Puedes seleccionar un número en el lienzo 2D y automáticamente se te mostrará ese número en el modo de texto.
  
`<` mueve un cuadro hacia la izquierda.
  
`>` mueve el cuadro hacia la derecha.
  
`<<` mueve un poco hacia la izquierda. 

`>>` mueve un poco hacia la derecha. 
  
`Update` actualizará el modo 2D con los datos más recientes del modo de texto.

`Value: #` te mostrará qué valor tienes seleccionado en el modo 2D.

`%` actualiza la ubicación del modo 2D a la que se ingrese en el cuadro de entrada.

`-` y `+` aumentan o disminuyen el valor en uno.

### Menú de Archivo (File Menu)
`Open` - Abre un archivo nuevo.
  
`Save` - Guarda todo en un archivo nuevo.

### Menú de Opciones (Options Menu)
`Find` se puede utilizar para buscar un número específico en tu archivo.

`Import` se utiliza para importar un archivo ya creado al actual.

`Difference` se utiliza para mostrarte las diferencias realizadas en tu archivo.

`Value Changes` se utiliza para cambiar múltiples números a la vez.
  
### Atajos
Modo de edición - E
  
Diálogo de Valor - Shift + 5 (También accesible a través del menú de Opciones)
