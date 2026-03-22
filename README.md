# GreenTech MVP Sostenible

## 1. Problemas detectados en la versión original
La versión entregada incluía varias ineficiencias claras:

- **Bootstrap completo** solo para estilos muy básicos de layout y botón.
- **Font Awesome completo** para un único icono.
- **Google Fonts** para cargar Montserrat en múltiples pesos.
- **jQuery** solo para ejecutar un `ready()` y añadir un footer.
- **Moment.js** solo para mostrar el año actual.
- Dependencias externas que aumentan peticiones HTTP, tiempo de descarga, tiempo de parseo y trabajo del navegador.
- CSS mezclado con clases de framework, lo que dificulta la trazabilidad de la optimización.

## 2. Refactorización aplicada

### 2.1 Eliminación de dependencias externas
Se han eliminado:

- Bootstrap CSS y JS
- Font Awesome
- jQuery
- Moment.js
- Google Fonts

### 2.2 Sustitución por tecnologías nativas
Se ha sustituido todo por:

- **HTML5 semántico**
- **CSS nativo** con variables y estilos propios
- **Tipografía del sistema** para evitar descargas externas
- **SVG inline** para el icono del botón
- **JavaScript nativo mínimo** para insertar el año actual

### 2.3 Mejoras de sostenibilidad web
- Menor número de peticiones HTTP.
- Menor cantidad de bytes transferidos.
- Menor uso de CPU para parseo y ejecución de JavaScript.
- Menor dependencia de terceros.
- Mejor adaptación a dispositivos modestos o con conectividad limitada.


## 3. Decisiones técnicas justificadas

### Uso de CSS nativo
Permite controlar solo lo necesario y evita cargar miles de líneas no usadas.

### Uso de fuentes del sistema
Evita dependencias externas, reduce latencia y mejora la privacidad del usuario.

### Reemplazo de iconos externos por SVG inline
Un único SVG inline pesa muy poco y elimina la necesidad de cargar una librería completa.

### Reemplazo de jQuery y Moment.js por JavaScript nativo
La funcionalidad requerida era mínima. Añadir librerías completas para una tarea tan simple es técnicamente desproporcionado.


