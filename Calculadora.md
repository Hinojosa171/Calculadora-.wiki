1. **Requisitos Funcionales y No Funcionales (Actualizados)**

| **Tipo**             | **Código** | **Descripción** |
|----------------------|-----------|----------------|
| **Funcionales**     | RF1       | El sistema debe permitir operaciones sin operadores aritméticos (ej: suma con incrementos, resta con complemento a 2). |
|                    | RF2       | Las operaciones deben implementarse mediante estructuras de datos o algoritmos alternativos (ej: multiplicación con sumas recursivas, división con restas iterativas). |
|                    | RF3       | Solo se admiten números enteros (no decimales ni negativos). |
|                    | RF4       | El usuario debe poder salir escribiendo "salir" en la selección de operación. |
| **No Funcionales** | RNF1      | **Escalabilidad**: Nuevas operaciones deben integrarse sin modificar código existente (ej: añadir factorial como módulo independiente). |
|                    | RNF2      | **Tolerancia a fallos**: Errores (ej: división entre cero) no deben detener el programa. |
|                    | RNF3      | **Mantenibilidad**: Código organizado en módulos separados para cada operación. |
