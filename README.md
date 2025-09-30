# m6ae2-abp2 - Formulario Reactivo con Vue.js y Bootstrap

Este proyecto es un formulario interactivo desarrollado con **Vue.js 3** y **Bootstrap 5**, que permite al visitante seleccionar su nivel de estudios mediante botones de radio y elegir un día de la semana mediante un menú desplegable (`<select>`). Los valores seleccionados se muestran en tiempo real, aprovechando la reactividad de Vue.js.

## 📋 Descripción

El formulario contiene dos secciones claramente diferenciadas:

1. **Nivel de estudios**  
   Cuatro opciones predefinidas:  
   - Media Completa  
   - Universitaria Incompleta  
   - Universitaria Completa  
   - Técnica  
   Por defecto, la opción **"Media Completa"** está seleccionada al cargar la página.  
   Al hacer clic en cualquier radio, se actualiza inmediatamente el mensaje que muestra el nivel elegido.

2. **Día de la semana**  
   Un control `<select>` con los siete días de la semana.  
   La primera opción está deshabilitada y muestra el texto *"Elige una opción"*.  
   Al seleccionar un día, se muestra cuál fue elegido en un mensaje dinámico.

Ambos valores se gestionan mediante propiedades reactivas en el componente `ContactFormComponent`.

## 🛠️ Tecnologías utilizadas

- **Vue.js 3** (con Vite)
- **Bootstrap 5** (vía clases CSS en el template)
- **HTML5**
- **CSS3**
- **ES6+**
- **npm**

## 🚀 Cómo ejecutar el proyecto

1. Asegúrate de tener instalado [Node.js](https://nodejs.org/es/download) (versión 16 o superior).
2. Clona o descarga este repositorio.
3. Abre la terminal en la carpeta del proyecto.
4. Instala las dependencias:

5.   Se creó el proyecto en Vue.js utilizando `Vite` con el siguiente comando
 ```
 npm create vite@latest nombre_proyecto
 ```
 Luego instalamos las dependencias utilizando npm
```
npm install
```
Ejecutamos el servidor de desarrollo

```
npm run dev
```
6. Abre tu navegador en http://localhost:5173 (o el puerto que indique Vite).

## 🧩 Estructura del proyecto
-   App.vue: Componente raíz que carga ContactFormComponent.
-   ContactFormComponent.vue:
    -   Contiene la lógica y la interfaz del formulario.
    -   Usa v-for para renderizar dinámicamente las opciones de estudios y días de la semana.
    -   Emplea v-model para enlazar los controles de formulario con los datos reactivos:
        -   selectedEstudio (para los radios)
        -   selectedDay (para el `<select>`)

## 🔍 Detalles de implementación
-   Los radio buttons comparten el mismo `name="nivelEstudio"` para garantizar selección única, y usan `:value` dinámico desde el array `estudios`.
-   El `<select>` incluye una opción deshabilitada (`disabled`) con `value=""` para forzar una selección explícita.
-   Los mensajes de resultado se actualizan automáticamente gracias a la reactividad de Vue.
-   Se aplican clases de Bootstrap como `form-check`, `form-select`, `bg-light`, `border`, `rounded`, y `mb-3` para un diseño limpio y responsive.
## 🎨 Estilo aplicado
-   Contenedor centrado (`max-width: 500px, margin: 2rem auto`).
-   Fondo claro en las secciones (`bg-light`).
-   Tipografía moderna (`'Segoe UI', sans-serif`).
-   Mensajes de resultado con énfasis visual (`<strong>`) y truncado de texto (aunque el estilo `.text-truncate` está comentado en CSS, el comportamiento se mantiene por el contenedor limitado).
## 📚 Referencias
-   Vue.js 3 - Form Input Bindings
-   Bootstrap 5 - Forms
-   Vite

## 🙌 Créditos
Desarrollado por: Gonzalo Urrutia

Curso: Bootcamp de Desarrollo de Aplicaciones Front-end Trainee de la UNAB.