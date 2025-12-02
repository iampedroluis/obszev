Los `asserts` (aserciones) son **instrucciones utilizadas para verificar que una condición específica se cumple durante la ejecución de un programa o una prueba**. Si la condición no se cumple, el `assert` **falla y lanza una excepción**, lo que detiene la ejecución del código (en contextos de testing, la prueba se marca como fallida).

---

## 🧪 ¿Qué es un `assert`?

La palabra clave `assert` significa **"asegurar"** o **"afirmar que algo es cierto"**.

En el contexto de **pruebas automatizadas**, se utiliza para comparar el resultado esperado con el resultado real. Si no coinciden, se lanza un error indicando que la prueba falló.

## 🚫 Malos usos comunes

- Usar `assert` para lógica de negocio (solo debe usarse para pruebas o validaciones internas).
    
- Hacer `assert True` o `assert False` sin condiciones útiles.
    
- Comparar con valores vacíos sin sentido claro (`assert x == ""` sin contexto).
    

---

## 📋 Buenas prácticas

- Siempre **acompaña el `assert` con un mensaje claro** (cuando sea necesario).
    
- Usa aserciones en los **tests**, no en la lógica de producción.
    
- No abuses de aserciones redundantes (validar lo mismo muchas veces).
    
- Prefiere aserciones específicas a genéricas (compara valores, no solo tipos o existencia).
    

---

## 🚀 En resumen

|Concepto|Detalle|
|---|---|
|¿Qué es un `assert`?|Verificación que una condición se cumple.|
|¿Qué pasa si falla?|Lanza `AssertionError` y marca la prueba como fallida.|
|¿Dónde se usa?|En pruebas automatizadas (Selenium, Pytest, etc.)|
|¿Por qué usarlo?|Para validar comportamientos esperados en el código.|

## 🧠 ¿Qué significa “una afirmación por prueba”?

**Significa que una prueba (función `test_...`) debe verificar UNA cosa puntual.**

> ❌ Mal ejemplo: una prueba que verifica que se loguea, que se redirecciona, que aparece un botón y que el usuario se llama “Juan”.

> ✅ Buen ejemplo: una prueba que verifica **solamente** que el usuario se pudo loguear correctamente.

### ¿Por qué?

- Si falla, **sabés exactamente qué no funcionó**.
    
- Si tenés múltiples asserts y uno falla, **los siguientes no se ejecutan**.
    
- Cada test debe tener un **único propósito**.
    

---

## ✅ Aplicando todos los tipos comunes de `assert` a tu test

Vamos a asumir que al hacer login exitoso:

- El mensaje aparece con ID `"message"`.
    
- El botón de logout con ID `"logout"` aparece.
    
- El texto de bienvenida es `"Logged In Successfully"`.

### 1. **`assert in`**

 Asegura que una palabra esté dentro de un texto largo.
```
assert "Logged In Successfully" in driver.page_source

```
🔁 Mejor práctica:
```
message = driver.find_element(By.ID, "message").text
assert "Logged In Successfully" in message
```
### 2. **`assert ==`**
```
message = driver.find_element(By.ID, "message").text
assert message == "Logged In Successfully"
```
✔️ Mejor para comparar exactamente el mensaje esperado.

### 3. **`assert !=`**
```
message = driver.find_element(By.ID, "message").text
assert message != ""
```
✔️ Verifica que el mensaje no esté vacío.

### 4. **`assert True / False`**
```
logout_button = driver.find_element(By.ID, "logout")
assert logout_button.is_displayed()
```
✔️ Asegura que un botón (o elemento) sea visible en la página.

### 5. **`assert len()`**
```
alerts = driver.find_elements(By.CLASS_NAME, "alert")
assert len(alerts) == 1
```
✔️ Verifica cuántos elementos hay, útil para listas o mensajes múltiples.

### 6. **Combinado con `get_attribute`**
```
username_field = driver.find_element(By.ID, "username")
assert username_field.get_attribute("value") == "student"

```
✔️ Útil si luego de loguearse vuelve a mostrar el campo y su valor.


## ✅ Alternativas recomendadas a `driver.page_source`

### 1.  element.text
```
message = driver.find_element(By.ID, "message").text
assert message == "Logged In Successfully"

```
### 2. element.is_displayed()
```
logout = driver.find_element(By.ID, "logout")
assert logout.is_displayed()

```
### 3. element.get_attribute()
```
remember = driver.find_element(By.ID, "remember-me")
assert remember.get_attribute("type") == "checkbox"

```
### 4. `WebDriverWait` + `expected_conditions` (más robusto)
```
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
from selenium.webdriver.common.by import By

def test_valid_login(driver):
    login_page = LoginPage(driver)
    login_page.load()
    login_page.login("student", "Password123")

    wait = WebDriverWait(driver, 10)
    message = wait.until(EC.visibility_of_element_located((By.ID, "message")))

    assert message.text == "Logged In Successfully"

```
✅ Usar `WebDriverWait` es **mejor que `time.sleep()`**, ya que espera solo lo necesario y hace tus tests más rápidos y estables.
