# Ajedrez + Mente — primer prototipo

## Qué incluye
- Acceso mediante código anónimo.
- Actividades de demostración: memoria de trabajo, atención, control inhibitorio, flexibilidad cognitiva, planificación y dos tareas de ajedrez.
- Exportación CSV de los resultados guardados en el navegador.

## Limitaciones importantes
Esta primera versión es un prototipo local. Los datos se guardan en `localStorage` del navegador/dispositivo donde se completa la actividad. No se envían a una base de datos central, no hay autenticación de administrador y no sirve todavía para recoger datos de un estudio con 50–100 participantes en distintos dispositivos.

Las tareas son demostraciones educativas, no pruebas psicológicas validadas. Antes de usarla en una investigación real, hay que revisar las tareas, su dificultad, la equivalencia de las versiones y la protección de datos.

## Publicación de prueba en GitHub Pages
1. Crea un repositorio público en GitHub.
2. Sube `index.html` a la raíz del repositorio.
3. En Settings > Pages, elige Deploy from a branch.
4. Selecciona la rama `main` y la carpeta `/ (root)`, y guarda.
5. Espera a que GitHub muestre el enlace publicado.

## Próxima fase
Conectar Supabase con políticas de seguridad adecuadas, panel privado de administración, almacenamiento central de resultados y exportación de datos. No publiques claves secretas en el código del navegador.
