# 1. **Requisitos Funcionales**

| **Tipo**             | **Código** | **Descripción** |
|----------------------|-----------|----------------|
| **Funcionales**     | RF1       | El sistema debe realizar las cuatro operaciones aritméticas fundamentales (suma, resta, multiplicación y división ) sin usar los operadores aritméticos tradicionales (+, -, *, /). |
|                    | RF2       | Las operaciones deben implementarse utilizando estructuras de datos  como listas o bucles. |
|                    | RF3       | El programa debe recibir los datos de entrada desde la línea de comandos (stdin) y devolver el resultado en la salida estándar (stdout). |
|                    | RF4       | El usuario debe poder seleccionar entre las operaciones disponibles (suma, resta, multiplicación, división) y salir del programa escribiendo "salir". |
|                    | RF5       | El programa debe manejar correctamente números negativos y cero. |
|                    | RF6       | El diseño debe permitir la adición de nuevas operaciones (como factorial, raíz cuadrada, etc.) sin modificar el núcleo existente. |

# 2. Priorización de Atributos de Calidad

| **ATRIBUTO**         | **PRIORIDAD** | **JUSTIFICACIÓN** |
|----------------------|--------------|--------------------|
| Escalabilidad       | Alta         | El sistema debe ser fácilmente extensible para incluir nuevas operaciones. |
| Mantenibilidad      | Alta         | El código debe estar organizado en módulos separados para facilitar actualizaciones y correcciones. |
| Tolerancia a errores | Media       | El programa debe manejar entradas inválidas (ej: texto en lugar de números) y errores (ej: división entre cero) sin detenerse. |
| Usabilidad         | Media        | El programa debe tener un flujo claro y mensajes en español para guiar al usuario. |

# 3. ASR’s (Requisitos Arquitectónicamente Significativos)

| **Código** | **Descripción** |
|-----------|----------------|
| ASR1      | Diseño modular basado en un registro de operaciones  (operations_registry) que mapea nombres de operaciones a funciones. |
| ASR2      | Validación estricta de entradas para garantizar que solo se acepten números enteros. |
| ASR3      | Implementación de operaciones mediante estructuras de datos  (listas) y algoritmos alternativos. |
| ASR4      | Manejo de errores para casos límite (ej: división entre cero, entradas negativas). |

# 4. Escenarios de Calidad

| **Escenario** | **Estímulo** | **Respuesta Esperada** |
|--------------|------------|----------------------|
| **Escenario 1: Adición de una nueva operación (Ej: Factorial)** | El cliente solicita añadir "factorial". | - Crear un módulo `factorial.py` con la función. <br> - Registrar la operación en el diccionario central. <br> - Sin cambios en el núcleo del programa. |
| **Escenario 2: Entrada inválida (Ej: "abc" en lugar de número)** | Usuario ingresa texto no numérico. | - Mensaje: "Error: Ingrese un número entero válido." <br> - El programa solicita reingresar el valor. |

# 5. Decisiones Arquitectónicas Clave

| Concepto | Descripción | Ejemplo |
|----------|------------|---------|
| **Patrón Registry (Registro de Operaciones)** | Un diccionario central (`operations_registry`) almacena operaciones como funciones. | ```python operations = {    "suma": suma_con_incrementos,<    "resta": resta_con_complemento,    "multiplicacion": multiplicacion_con_sumas,    "division": division_con_restas,} ``` |
| **Beneficio del Patrón Registry** | Nuevas operaciones pueden añadirse fácilmente registrando su función en el diccionario. | N/A |
| **Validación de Entradas** | Se usa una función `validar_entero()` con `try/except` para verificar entradas numéricas. | ```python def validar_entero(valor):    try:        return int(valor)    except ValueError:        print("Error: Ingrese un número entero.")        return None ``` |
| **Algoritmos Alternativos** | Métodos alternativos para realizar operaciones matemáticas sin operadores aritméticos. | N/A |
| **Suma (con incrementos en un bucle)** | En lugar de `+`, se usa un bucle que incrementa `a` paso a paso. | ```python def suma(a, b):    for _ in range(b):        a += 1  # Alternativa: a = a.__add__(1) o bitwise    return a ``` |
| **Multiplicación (sumas sucesivas)** | Se usa la suma repetida en lugar del operador `*`. | ```python def multiplicacion(a, b):    resultado = 0    for _ in range(b):        resultado = suma(resultado, a)  # Reutiliza la función de suma    return resultado ``` |



# 6. Uso de GitHub

## **Estructura de Repositorio**

| **Directorio / Archivo** | **Descripción** |
|-------------------------|----------------|
| `/calculadora`          | Directorio raíz del proyecto. |
| `/operations/`          | Contiene los módulos de cada operación. |
| `operations/suma.py`    | Implementación de la operación de suma. |
| `operations/resta.py`   | Implementación de la operación de resta. |
| `...`                  | Otros módulos de operaciones. |
| `main.py`              | Flujo principal del programa. |
| `tests/`               | Directorio con pruebas unitarias. |
| `wiki/`                | Documentación técnica detallada. |

## **Branching Strategy**
| **Rama** | **Descripción** |
|---------|----------------|
| `main`  | Versión estable del código. |
| `feature/nueva_operacion` | Ramas para añadir nuevas operaciones. |

# 7. Plan de Pruebas Unitarias

| **OPERACIÓN**       | **CASO DE PRUEBA**        | **ENTRADA** | **SALIDA ESPERADA**     |
|---------------------|--------------------------|------------|------------------------|
| **Suma**           | Suma positiva             | 5, 3       | 8                      |
| **Suma**           | Suma mixsta               | 5, -9      | -4                     |
| **Resta**          | Resta positiva            | 10, 5      | 5                      |
| **Resta**          | Resta negativa            | -4, 5      | -9                     |
| **Multiplicación** | Multiplicación positiva   | 3, 4       | 12                     |
| **Multiplicación** | Multiplicación negativa   | -3, 4      | -12                    |
| **División**       | División positiva         | 10, 2       | 5                     |
| **División**       | División entre cero       | 5, 0       | Error + Continuar      |


# 8. Pruebas Funcionales

`$ python main.py
Seleccione operación (suma, resta, multiplicacion, division, salir): suma
Ingrese el primer número: 5
Ingrese el segundo número: -9
El resultado es: -4
Seleccione operación (suma, resta, multiplicacion, division, salir): salir
¡Hasta luego!`

# 9. Demostración del Software

## Ejemplo de Código para Suma (sin operadores aritméticos)
```python
def suma(a, b):
    resultado = [0] * b  # Creamos una lista de tamaño "b"
    for _ in range(b):
        resultado.append(1)  # Agregamos "b" unos a la lista
    return len(resultado) + a  # La longitud de la lista representa la suma

def resta(a, b):
    resultado = [1] * a  # Creamos una lista de tamaño "a"
    for _ in range(b):
        if resultado:  # Si la lista no está vacía
            resultado.pop()  # Eliminamos un elemento
    return len(resultado)  # La longitud de la lista representa la resta

def multiplicacion(a, b):
    resultado = []
    for _ in range(b):
        resultado.extend([1] * a)  # Agregamos "a" unos "b" veces
    return len(resultado)  # La longitud de la lista representa la multiplicación

def division(a, b):
    if b == 0:
        print("Error: División entre cero.")
        return None
    contador = 0
    while a >= b:
        a = resta(a, b)  # Usamos la función de resta definida anteriormente
        contador += 1
    return contador
---------------------------------------------------------------------------
$ python main.py
Seleccione operación (suma, resta, multiplicacion, division, salir): suma
Ingrese primer número: 5
Ingrese segundo número: 3
El resultado es: 8
Seleccione operación (suma, resta, multiplicacion, division, salir): salir
¡Hasta luego!





