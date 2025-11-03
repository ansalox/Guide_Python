# Guide_Python 🐍

¡Bienvenido a la Guía Definitiva de Python! Este repositorio está diseñado para llevarte desde cero hasta un nivel competente en Python, con un enfoque especial en un entorno de desarrollo moderno y eficiente usando Visual Studio Code.

---

## 🚀 Configuración de Python con VS Code ("Que funcione de maravilla")

Para tener una experiencia de desarrollo fluida, no basta con instalar Python. Necesitamos herramientas que formateen nuestro código, detecten errores y gestionen nuestras dependencias.

### Paso 1: Instalar Python

1.  Ve a [python.org/downloads/](https://www.python.org/downloads/).
2.  Descarga la última versión estable (generalmente el botón amarillo grande).
3.  **¡MUY IMPORTANTE!** Durante la instalación, asegúrate de marcar la casilla que dice **"Add Python to PATH"** (o "Agregar Python al PATH").
4.  Para verificar, abre una terminal (CMD, PowerShell, o Terminal) y escribe `python --version` (o `python3 --version`). Deberías ver el número de la versión instalada.

### Paso 2: Instalar Visual Studio Code

1.  Ve a [code.visualstudio.com](https://code.visualstudio.com/).
2.  Descarga e instala el editor. Es gratuito y multiplataforma.

### Paso 3: Instalar la Extensión de Python en VS Code

Esta es la pieza clave que conecta VS Code con Python.

1.  Abre VS Code.
2.  Ve al panel de Extensiones (el ícono de bloques en la barra lateral o presiona `Ctrl+Shift+X`).
3.  Busca **"Python"** (publicado por Microsoft).
4.  Haz clic en "Instalar".


### Paso 4: Crear un Entorno Virtual (Buena Práctica)

Nunca instales paquetes directamente en tu Python "global". Siempre usa un entorno virtual (`venv`) para cada proyecto.

1.  Crea una carpeta para tu proyecto (ej. `mi_proyecto_python`).
2.  Ábrela en VS Code (`File > Open Folder...`).
3.  Abre una terminal *dentro* de VS Code (`Terminal > New Terminal`).
4.  Ejecuta el siguiente comando para crear un entorno llamado `.venv`:
    ```bash
    python -m venv .venv
    ```
5.  **Activa el entorno:**
    * **En Windows (CMD/PowerShell):** `.\.venv\Scripts\activate`
    * **En macOS/Linux (bash/zsh):** `source .venv/bin/activate`
    * Sabrás que está activo porque el nombre `(.venv)` aparecerá al inicio de tu línea de terminal.

### Paso 5: Seleccionar el Intérprete de Python

Ahora, dile a VS Code que use el Python de tu entorno virtual.

1.  Presiona `Ctrl+Shift+P` para abrir la Paleta de Comandos.
2.  Escribe y selecciona **"Python: Select Interpreter"**.
3.  Elige la opción que tenga `(.venv)` en la ruta. Será algo como `./.venv/bin/python`.

### Paso 6: Configurar Formateo y Linting (La Magia ✨)

Esto hará que tu código se ordene solo al guardar y te avise de errores. Usaremos **Black** (formateador) y **Ruff** (linter súper rápido).

1.  Asegúrate de que tu entorno virtual esté activo (ver Paso 4).
2.  Instala las herramientas en tu `venv` desde la terminal de VS Code:
    ```bash
    pip install ruff black
    ```
3.  Instala las extensiones de VS Code para estas herramientas:
    * Busca e instala **"Ruff"** (de charliermarsh).
    * Busca e instala **"Black Formatter"** (de Microsoft).
4.  Finalmente, configura VS Code para que las use automáticamente. Presiona `Ctrl+Shift+P`, busca y abre **"Preferences: Open User Settings (JSON)"**. Pega lo siguiente dentro de las llaves `{ }`:

    ```json
    {
      // --- Inicio de la Configuración de Python ---

      // Formatear el código automáticamente al guardar
      "editor.formatOnSave": true,

      "[python]": {
        // Usa el formateador 'Black' para archivos Python
        "editor.defaultFormatter": "ms-python.black-formatter",
        
        // Activa las acciones de 'Ruff' (como organizar imports) al guardar
        "editor.codeActionsOnSave": {
          "source.fixAll.ruff": "explicit",
          "source.organizeImports.ruff": "explicit"
        }
      },
      
      // Habilita el 'linting' (detección de errores) de Ruff
      "ruff.lint.onSave": true,
      "ruff.lint.enabled": true
      
      // --- Fin de la Configuración ---
    }
    ```
    (Si ya tenías cosas en tu JSON, solo pega las claves sin las llaves `{}` exteriores).

**¡Listo!** Ahora, cuando crees un archivo `.py` y lo guardes (`Ctrl+S`), tu código se limpiará, ordenará y formateará automáticamente.

---

## 📚 Módulo 1: Fundamentos - Variables y Tipos de Datos

Este es el primer módulo de nuestra guía.

### ¿Qué es una Variable?

Piensa en una variable como una **caja con una etiqueta**. Es un contenedor en la memoria donde almacenamos un dato para usarlo más tarde. La "etiqueta" es el nombre que le damos a la variable.

En Python, creamos (o "declaramos") una variable usando el signo igual (`=`).

```python
# Sintaxis: nombre_variable = valor
edad = 30
saludo = "Hola, mundo"
