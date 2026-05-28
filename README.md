# 📘 Proyecto StudyFlow

##  Descripción
StudyFlow es un laboratorio de pruebas de interacción en JavaScript, HTML y CSS.  
El objetivo es **aprender a detectar y corregir errores intencionales** en el código, mejorando la lógica de validación, filtros y contadores de una aplicación de gestión de tareas académicas.



##  Estructura del proyecto
- **index.html** → Contiene la estructura del formulario y la lista de tareas.  
- **styles.css** → Define los estilos visuales de la aplicación.  
- **script.js** → Lógica principal: validaciones, creación de tareas, filtros y contadores.  
- **.gitignore** → Configuración para subir solo la carpeta del proyecto y el README.  
- **README.md** → Este documento de bitácora y guía.



##  Funcionalidades principales
- Agregar tarea con nombre, asignatura, fecha y prioridad.  
- Validaciones para evitar campos vacíos o fechas inválidas.  
- Cambiar estado entre pendiente y completada.  
- Eliminar tarea de la lista.  
- Filtros para mostrar todas, solo pendientes o solo completadas.  
- Contadores que muestran el total, pendientes y completadas.  
- Mensajes de retroalimentación al usuario.



##  Errores detectados y correcciones
1. **Estado inicial de la tarea**  
   - Antes: `completada: true` → todas nacían completadas.  
   - Ahora: `completada: false` → nacen como pendientes.

2. **Cambiar estado**  
   - Antes: `tarea.completada = false` → siempre quedaba pendiente.  
   - Ahora: `tarea.completada = !tarea.completada` → alterna correctamente.

3. **Eliminar tarea**  
   - Antes: `splice(indice + 1, 1)` → borraba la tarea equivocada.  
   - Ahora: `splice(indice, 1)` → borra la correcta.

4. **Filtros invertidos**  
   - Antes: pendientes devolvía completadas y viceversa.  
   - Ahora: lógica corregida.

5. **Contadores cruzados**  
   - Antes: pendientes mostraba completadas y viceversa.  
   - Ahora: cada contador refleja lo correcto.

6. **Limpiar completadas**  
   - Antes: borraba todas las tareas.  
   - Ahora: elimina solo las completadas.



##  Bitácora de aprendizaje
- **Día 1**: Revisión del código y detección de errores intencionales.  
- **Día 2**: Corrección de estado inicial y alternancia de tareas.  
- **Día 3**: Ajuste de filtros y contadores.  
- **Día 4**: Mejora del botón “Limpiar completadas”.  
- **Día 5**: Documentación en README y preparación de entrega.



##  Cómo probar el proyecto
1. Clona el repositorio o descarga los archivos.  
2. Abre `index.html` en tu navegador.  
3. Completa el formulario y agrega tareas.  
4. Usa los botones para completar, eliminar o filtrar.  
5. Observa los contadores y mensajes de retroalimentación.



##  Conclusión
Este proyecto permitió practicar la **detección de errores en JavaScript** y comprender mejor cómo funcionan los eventos, validaciones y manipulación del DOM.  
La bitácora refleja el proceso de aprendizaje y las correcciones realizadas.
