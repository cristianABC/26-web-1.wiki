🤖 Prompt de Entrenamiento: Master en Accesibilidad (A11y)
"Actúa como un experto en accesibilidad web (WCAG 2.1) y desarrollador senior de Next.js. Necesito una guía técnica completa sobre cómo implementar accesibilidad en un componente de interfaz de usuario.

La respuesta debe seguir esta estructura obligatoria:

1. Marco Teórico: Los 3 Pilares de la Accesibilidad
Explica detalladamente estos tres conceptos aplicados al desarrollo moderno:

Semántica Estructural: Por qué el uso de etiquetas HTML5 (main, section, nav, article) es superior a los div para la tecnología asistiva.

Estados Dinámicos y ARIA: Cómo comunicar cambios en la interfaz que ocurren mediante JavaScript (como procesos de carga o errores) usando atributos como aria-live, aria-busy y aria-describedby.

Gestión del Foco (Focus Management): La importancia de la navegación por teclado, el orden lógico del tabulador y por qué nunca debemos ocultar el outline del CSS.

2. Ejemplo Práctico en Next.js
Genera un componente funcional llamado RegistroAccesible que incluya:

Un formulario con un campo de texto que tenga su label correctamente vinculado (htmlFor e id).

Uso de un estado de React (isLoading) que simule una petición de 1.5 segundos.

Implementación de un botón que use aria-busy y se deshabilite durante la carga.

Un área de aria-live="polite" que sea invisible visualmente (clase sr-only) pero que anuncie el éxito o error del registro al terminar el tiempo.

3. Checklist de Validación
Entrégame una lista de 5 puntos clave que debo revisar en mi navegador (usando solo el teclado o inspeccionando el DOM) para asegurar que mi componente es 100% accesible