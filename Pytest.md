## **Reglas de nombramiento en Pytest**
### 1. **Nombre de los archivos**

- Los archivos deben comenzar con `test_` o terminar con `_test.py`
    
    **Ejemplos válidos**:
    
    - `test_login.py` ✅
        
    - `login_test.py` ✅
        
    - `check_login_test.py` ✅
        
    
    **Ejemplos inválidos** (no se ejecutarán automáticamente):
    
    - `login.py` ❌
        
    - `checklogin.py` ❌
        

---

### 2. **Ubicación de los archivos**

- Por convención, se colocan en una carpeta llamada `tests/`, pero **Pytest no lo exige**.
    
- Lo importante es que el archivo esté en una ubicación donde Pytest pueda encontrarlo desde el punto donde ejecutás `pytest`.
    
    **Recomendación estándar**:
	    selenium_project/
		└── tests/
		    ├── test_login.py
		    ├── test_signup.py

### 3. **Nombre de las funciones**

- Las funciones de prueba dentro del archivo también deben empezar con `test_`.
```
def test_valid_login():
    ...

def test_invalid_password():
    ...
```
### 4. **Ejecución de tests**

Desde la raíz de tu proyecto (`selenium_project/`), corrés:

```
pytest
```

Pytest buscará:

- Archivos que coincidan con `test_*.py` o `*_test.py`
    
- Dentro de esos archivos, funciones que empiecen con `test_`

## 🚀 Tip extra: correr un solo archivo o función

- Ejecutar un archivo específico:
```
pytest tests/test_login.py
```
- Ejecutar una función específica dentro de un archivo:
```
pytest tests/test_login.py::test_valid_login
```

|Requisito|¿Obligatorio?|Recomendado|
|---|---|---|
|Archivos `test_*.py`|✅ Sí|✅ Sí|
|Carpeta `tests/`|❌ No|✅ Sí|
|Funciones `test_`|✅ Sí|✅ Sí|

#### 1. Ejecutar múltiples archivos directamente:

Desde la raíz del proyecto, simplemente ponés los nombres de los archivos separados por espacio:

```
pytest tests/test_login.py tests/test_registro.py
```
Esto ejecutará **solamente esos dos archivos**, sin importar si hay más tests en otras partes.

#### 2. Ejecutar todos los tests dentro de la carpeta

Si querés correr **todos los archivos `test_*.py` dentro de la carpeta `tests/`**, usás:

```
pytest tests/
```
#### 3. Ejecutar con comodines

Podés usar comodines con Pytest:

```
pytest tests/test_*.py
```
Este comando ejecuta todos los archivos que empiecen con `test_` dentro de `tests/`.

#### 4. Combinar filtros por nombre

Si tus archivos están bien nombrados (como `test_login.py`, `test_registro.py`, etc.), también podés filtrar por nombre de función o por expresión:

```
pytest -k "login or registro"
```
Esto ejecuta todas las funciones de prueba cuyo nombre contenga `"login"` o `"registro"`.

| Objetivo                             | Comando                                             |
| ------------------------------------ | --------------------------------------------------- |
| Ejecutar todos los tests             | `pytest`                                            |
| Ejecutar todos los tests en `tests/` | `pytest tests/`                                     |
| Ejecutar 2 archivos específicos      | `pytest tests/test_login.py tests/test_registro.py` |
| Ejecutar con comodines (`test_*.py`) | `pytest tests/test_*.py`                            |
| Ejecutar funciones por nombre        | `pytest -k "login or registro"`                     |