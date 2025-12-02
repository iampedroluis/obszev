Carpeta `pages/` — ¿Qué es y para qué sirve?
### ✔ Propósito:

La carpeta `pages/` contiene todos los **Page Objects** de tu proyecto.

> Un **Page Object** es una clase que representa una página web o una sección reutilizable de una aplicación. Centraliza los **elementos de la UI** y las **acciones** que se pueden hacer en esa página.

---

## 🎯 Beneficios del patrón POM
| Ventaja            | Descripción                                                                               |
| ------------------ | ----------------------------------------------------------------------------------------- |
| **Reutilización**  | Evitás duplicar código al tener toda la lógica de una página en un solo lugar.            |
| **Mantenibilidad** | Si cambia un selector, lo cambiás en un solo archivo.                                     |
| **Legibilidad**    | Las pruebas (en `tests/`) se leen como un flujo de negocio: `.login()`, `.submit()`, etc. |
| **Escalabilidad**  | Podés agregar fácilmente más páginas y tests sin romper otros componentes.                |
🧩 Estructura típica del archivo en `pages/` (ej: `login_page.py`)
```
from selenium.webdriver.common.by import By

class LoginPage:
    def __init__(self, driver):
        self.driver = driver
        self.username_input = (By.ID, "username")
        self.password_input = (By.ID, "password")
        self.login_button = (By.ID, "submit")

    def load(self):
        self.driver.get("https://practicetestautomation.com/practice-test-login/")
    
    def login(self, username, password):
        self.driver.find_element(*self.username_input).send_keys(username)
        self.driver.find_element(*self.password_input).send_keys(password)
        self.driver.find_element(*self.login_button).click()

```
🧠 Explicación **línea por línea**
📌 Línea 1:
```
from selenium.webdriver.common.by import By
```
Se importa la clase `By`, que es una forma estándar de indicar cómo vas a encontrar un elemento (`By.ID`, `By.XPATH`, `By.CLASS_NAME`, etc.). Mejora la legibilidad y reduce errores.

📌 Clase: `LoginPage`
```
class LoginPage:
```
Se define una clase llamada `LoginPage`, que representa **una única página web** (en este caso, la página de login). En POM, cada clase representa una vista/página.

📌 Constructor: `__init__`
```
def __init__(self, driver):
    self.driver = driver

```
Se guarda el **driver** de Selenium como una variable de instancia. Esto permite que todos los métodos de la clase interactúen con el navegador.

📌 Selectores (atributos):
```
self.username_input = (By.ID, "username")
self.password_input = (By.ID, "password")
self.login_button = (By.ID, "submit")
```
Cada uno de estos atributos contiene una **tupla** con el **método de localización** y el **valor**. Es una forma muy elegante y limpia de definir tus elementos.
Por ejemplo:
- `By.ID` busca por el atributo HTML `id`.
- Estas tuplas luego se usan con `find_element(*self.username_input)`.

📌 Método: `load()`
```
def load(self):
    self.driver.get("https://practicetestautomation.com/practice-test-login/")

```
Este método simplemente abre la URL de la página. Su objetivo es centralizar la navegación, así no tenés URLs en tus tests directamente.

📌 Método: `login(username, password)`
```
def login(self, username, password):
    self.driver.find_element(*self.username_input).send_keys(username)
    self.driver.find_element(*self.password_input).send_keys(password)
    self.driver.find_element(*self.login_button).click()

```
- Este método abstrae el proceso completo de login en un solo paso.
    
- Usa `find_element(*self.username_input)` para desestructurar la tupla `(By.ID, "username")`.
    
- El método:
    
    1. Escribe el usuario.
        
    2. Escribe la contraseña.
        
    3. Hace clic en el botón de login.
        

Este nivel de abstracción permite que el test solo diga:
```
login_page = LoginPage(driver)
login_page.load()
login_page.login("usuario", "contraseña")

```

## ✅ Buenas prácticas con POM, Selenium y Pytest

### 📌 Convenciones en `pages/`:

- Los archivos deben llamarse `nombre_page.py` (ej. `login_page.py`, `registro_page.py`).
    
- Cada archivo debe contener **una sola clase Page Object**.
    
- Usá nombres claros y descriptivos para los métodos, por ejemplo `fill_username()`, `submit_form()`, `login()`, etc.
    

### 📌 Buenas prácticas con Selenium:

- Siempre usá `By` en lugar de strings crudos.
    
- Centralizá los selectores como atributos (como en tu ejemplo).
    
- Usá `WebDriverWait` si esperás elementos dinámicos (no lo necesitas aquí, pero es clave en proyectos reales).
    
- Evitá poner `driver.get(...)` directamente en los tests: hacelo en `.load()` dentro del Page Object.
    

### 📌 Buenas prácticas con Pytest:

- Nombrá los tests como `test_<comportamiento>`.
    
- Separá `setup/driver` en `conftest.py`.
    
- Usá `assert` en los tests, no dentro del Page Object.
    
- Cada test debe probar **una sola cosa**.

