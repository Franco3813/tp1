# tp1

### ¿Por qué es conveniente incluirlo?
El archivo .gitignore es esencial para excluir archivos y carpetas innecesarios del control de versiones de Git. Esto mantiene el repositorio ligero, limpio, ordenado y, crucialmente, previene la fuga de datos confidenciales y conflictos de configuración entre desarrolladores.

### ¿Cuándo se debe hacer?
El archivo .gitignore se debe crear justo antes de realizar el primer git commit o tan pronto como se inicialice el repositorio, para asegurar que archivos innecesarios, temporales o secretos nunca se incluyan en la historia de control de versiones. Es vital para ignorar dependencias (node_modules), claves de API (.env), y archivos de configuración del sistema.

### ¿Cómo configuraría el archivo .gitignore?
Se configura creando un archivo .gitignore en la raíz del proyecto y agregando reglas para indicar qué archivos o carpetas no debe rastrear Git (por ejemplo, node_modules/, *.log, .env). Cada línea representa un patrón a ignorar

eta madre funciona