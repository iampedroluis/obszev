## 1️⃣ Preparación del entorno
### 1.1 Instalar Python
Descargar e instalar la versión más reciente de Python desde:  
🔗 https://www.python.org/downloads/

### 1.2 Verificar la instalación
Ejecuta en la terminal:
```
python --version
```
### 1.3 Crear una carpeta para tu proyecto
```
mkdir selenium_project
cd selenium_project
```
### 1.4 Crear un entorno virtual
```
python -m venv venv
```
### 1.5 Activar el entorno virtual
En Windows:
```
source venv\Scripts\activate
```

## 2️⃣ Instalación de dependencias

### 2.1 Instalar Selenium
```
pip install selenium
```
### 2.2 Instalar [[Pytest]]
```
pip install pytest
```
### 2.3 Guardar dependencias en `requirements.txt`
```
pip freeze > requirements.txt
```
## 3️⃣ [[Estructura recomendada]] del proyecto
```
selenium_project/
├── drivers/                  # WebDrivers manuales (opcional si usas WebDriverManager)
│   └── chromedriver.exe
├── pages/                    # Page Object Model (POM)
│   └── login_page.py
├── tests/                    # Casos de prueba
│   └── test_login.py
├── utils/                    # Funciones reutilizables
├── venv/                     # Entorno virtual
├── conftest.py               # Configuración de pytest
├── requirements.txt          # Dependencias

```
## ✅ Próximos pasos sugeridos

- Implementar tu primera clase Page Object (`login_page.py`) en la [[Carpeta Pages]]
    
- Escribir un test con Pytest en `test_login.py`
    
- Añadir fixtures reutilizables en `conftest.py`
    
- Ejecutar pruebas con:
```
	pytest
```
