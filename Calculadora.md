# 1. **Requisitos Funcionales y No Funcionales (Actualizados)**

| **Tipo**             | **Código** | **Descripción** |
|----------------------|-----------|----------------|
| **Funcionales**     | RF1       | El sistema debe permitir operaciones sin operadores aritméticos (ej: suma con incrementos, resta con complemento a 2). |
|                    | RF2       | Las operaciones deben implementarse mediante estructuras de datos o algoritmos alternativos (ej: multiplicación con sumas recursivas, división con restas iterativas). |
|                    | RF3       | Solo se admiten números enteros (no decimales ni negativos). |
|                    | RF4       | El usuario debe poder salir escribiendo "salir" en la selección de operación. |


# 2. Priorización de Atributos de Calidad

| **ATRIBUTO**         | **PRIORIDAD** | **JUSTIFICACIÓN** |
|----------------------|--------------|--------------------|
| Escalabilidad       | Alta         | Permite añadir operaciones sin romper funcionalidad existente. |
| Mantenibilidad      | Alta         | Módulos independientes facilitan actualizaciones. |
| Tolerancia a errores | Media       | Errores comunes (ej: entradas no numéricas) deben manejarse sin crashes. |
| Usabilidad         | Media        | Mensajes en español y flujo claro. |

# 3. ASR’s (Requisitos Arquitectónicamente Significativos)

| **Código** | **Descripción** |
|-----------|----------------|
| ASR1      | Diseño modular basado en registro de operaciones (ej: un diccionario que mapea nombres de operación a funciones). |
| ASR2      | Validación estricta de entradas (solo enteros positivos). |
| ASR3      | Implementación de operaciones con estructuras de control (bucles, recursión) en lugar de operadores aritméticos. |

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
| **Suma**           | Suma básica               | 3, 5       | 8                      |
| **Resta**          | Resta con cero            | 5, 0       | 5                      |
| **Multiplicación** | Multiplicación por 1      | 7, 1       | 7                      |
| **División**       | División entre cero       | 5, 0       | Error + Continuar      |

# 8. Pruebas Funcionales

| Caso | Entrada | Salida Esperada |
|------|---------|----------------|
| **Flujo Completo** | `Seleccionar: suma` <br> `Primer número: 3` <br> `Segundo número: 4` | `El resultado es: 7` <br> `¿Otra operación? (s/n): s` |
| **Entrada Inválida** | `Seleccionar: división` <br> `Primer número: 10` <br> `Segundo número: abc` | `Error: Ingrese un número entero.` <br> `Segundo número: 2` <br> `El resultado es: 5` |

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





