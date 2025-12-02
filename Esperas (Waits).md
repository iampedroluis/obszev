En Selenium, **las esperas (waits)** son fundamentales para asegurar que los elementos del DOM estén disponibles o en el estado correcto antes de interactuar con ellos. Usarlas correctamente **previene errores como `ElementNotInteractableException`, `NoSuchElementException` o `TimeoutException`**.

## 🎯 ¿Por qué son necesarias las esperas?

Las aplicaciones web modernas utilizan JavaScript para cargar elementos dinámicamente. Esto significa que un elemento puede **no estar presente o listo inmediatamente** cuando se carga la página.

Por eso, Selenium ofrece mecanismos de espera que permiten **sincronizar las pruebas con el estado real de la aplicación**.

.

## 🧩 Tipos de esperas en Selenium

### 1. ⏱️ Esperas Implícitas (`implicit wait`)

Una espera **global y automática** que le indica a Selenium que espere un tiempo definido **antes de lanzar una excepción**, al buscar un elemento.

#### 🔧 Uso:
```
driver.implicitly_wait(10)  # Espera hasta 10 segundos antes de fallar

```
> Aplica a **todas las búsquedas** (`find_element`, `find_elements`) durante la sesión del WebDriver.

#### ✅ Ventajas:

- Fácil de usar.
    
- Se aplica automáticamente en todo el flujo.
    

#### ⚠️ Desventajas:

- No es específica para condiciones.
    
- Puede hacer que las pruebas sean más lentas si se usa junto con esperas explícitas.
    
- Menor control sobre el flujo de espera.
    

---

### 2. ⌛ Esperas Explícitas (`explicit wait`)

Permiten esperar de forma **condicional** hasta que se cumpla una condición específica (por ejemplo, que un elemento sea visible o esté clickeable).

#### 📦 Requiere:
```
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

```
🔧 Uso típico:
```
wait = WebDriverWait(driver, 10)
elemento = wait.until(EC.visibility_of_element_located((By.ID, "username")))

```
#### 🎯 Condiciones comunes en `expected_conditions`:

|Condición|Uso en el código|
|---|---|
|`visibility_of_element_located`|El elemento está visible|
|`element_to_be_clickable`|El elemento está habilitado y se puede hacer clic|
|`presence_of_element_located`|El elemento está en el DOM, no necesariamente visible|
|`text_to_be_present_in_element`|Se espera un texto específico dentro de un elemento|
|`title_is` / `title_contains`|Esperar que el título de la página cambie|
|`url_contains`|Esperar que la URL contenga cierto texto|
|`alert_is_present`|Espera que aparezca una alerta|

#### ✅ Ventajas:

- Precisas y controladas.
    
- Permiten esperar de forma eficiente por condiciones reales.
    

#### ⚠️ Desventajas:

- Requieren más configuración que las implícitas.
    
- No se recomienda mezclar con esperas implícitas.

## ✅ Buenas prácticas con esperas

|Buenas prácticas|
|---|
|✅ Usa **esperas explícitas** para condiciones específicas|
|✅ Define un tiempo razonable (5–15 segundos)|
|✅ Utiliza `WebDriverWait` con `expected_conditions` en lugar de `sleep()`|
|✅ Centraliza la configuración de espera usando fixtures de Pytest (conftest.py)|
|✅ No mezcles esperas implícitas y explícitas en el mismo script|
|✅ Nombra bien tus funciones o helpers de espera|
|✅ Maneja excepciones (`TimeoutException`) si el elemento no aparece|

## 🧱 Comparación resumen

|Tipo de espera|Se aplica a todo|Condicional|Recomendado|Comentario|
|---|---|---|---|---|
|Implícita|✅ Sí|❌ No|⚠️ No siempre|Básica, poco control|
|Explícita|❌ No|✅ Sí|✅ Sí|Precisa y flexible|
|Forzada (`sleep`)|❌ No|❌ No|❌ Nunca|Solo para debugging temporal|
