selenium_project/
├──__pycache__ /
├──.pytest_cache / 
├── drivers/
│   └── chromedriver.exe     
├── pages/
│   └── login_page.py         
├── tests/
│   └── test_login.py         
├──utils /
├──venv /
├── conftest.py               
├── requirements.txt          


### 📁 `__pycache__/`

- **¿Qué es?**: Carpeta generada automáticamente por Python.
    
- **¿Para qué sirve?**: Guarda versiones compiladas de los archivos `.py` para acelerar la ejecución (`.pyc`).
    
- **¿Debería modificarla?**: ❌ No. Se ignora normalmente en `.gitignore`.

### 📁 `.pytest_cache/`

- **¿Qué es?**: Carpeta generada automáticamente por `pytest`.
    
- **¿Para qué sirve?**: Guarda información de caché como pruebas previas, resultados, etc.
    
- **¿Debería tocarla?**: ❌ No. Solo útil para `pytest`. También se ignora en `.gitignore`.

### 📁 `pages/`

- **¿Qué es?**: Carpeta donde se implementa el patrón **Page Object Model (POM)**.
    
- **¿Para qué sirve?**: Encapsula la lógica y los elementos de cada página web, para que los tests no tengan que lidiar con `find_element` directamente.
    
- **Ejemplo**:
    
    - `login_page.py`: contiene métodos para interactuar con el formulario de login.
        

> 🔍 Escalar: puedes agregar más archivos como `home_page.py`, `dashboard_page.py`, etc.
### 📁 `tests/`

- **¿Qué es?**: Carpeta donde escribes tus casos de prueba (`test_*.py`).
    
- **¿Para qué sirve?**: Cada archivo contiene funciones de prueba que usan Pytest y llaman a las clases POM.
    
- **Ejemplo**:
    
    - `test_login.py`: prueba si el login con credenciales válidas es exitoso.
        

> 🔍 Escalar: puedes crear más archivos como `test_logout.py`, `test_profile.py`, etc.

### 📁`utils/`

- **¿Qué es?**: Carpeta para utilidades y funciones comunes.
    
- **¿Para qué sirve?**: Guardas cosas reutilizables como logs, manejo de archivos, esperas explícitas personalizadas, generadores de datos, etc.
    
- **Ejemplo futuro**:
    
    - `logger.py`: para configurar un sistema de logging.
        
    - `waits.py`: para crear funciones de espera (`wait_for_element()`).
        

> 🔍 Escalar: ideal para separar lógica que se repite en muchas pruebas o páginas

### 📁 `venv/`

- **¿Qué es?**: Carpeta del entorno virtual de Python.
    
- **¿Para qué sirve?**: Aíslas tus dependencias del sistema global. Esto asegura que todos los desarrolladores trabajen con las mismas versiones de librerías.
    
- **¿Debería tocarla?**: ❌ No se sube a Git. Se recrea con `requirements.txt`.
### 📄 `conftest.py`

- **¿Qué es?**: Archivo especial de Pytest para definir **fixtures**.
    
- **¿Para qué sirve?**: Aquí defines cosas que se ejecutan antes/después de los tests, como la configuración del navegador.
    
- **Ejemplo**:
    
    - Fixture `driver`: inicializa y cierra el navegador automáticamente en cada test.
        

> 🔍 Escalar: aquí puedes incluir setup global, login antes de cada test, etc.

### 📄 `requirements.txt`

- **¿Qué es?**: Lista de todas las dependencias del proyecto.
    
- **¿Para qué sirve?**: Puedes instalar todo con un solo comando:
    `pip install -r requirements.txt`

> 🔍 Escalar: útil para despliegues, integración continua (CI), y trabajo en equipo.