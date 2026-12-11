
# UI Kit - Sistema de Rescate y Adopción Animal

## 1. Descripción del proyecto

Este proyecto consiste en el desarrollo de una biblioteca de componentes visuales (UI Kit) para un sistema de gestión de rescate y adopción animal.

Su finalidad es mantener un diseño organizado, sencillo, accesible y reutilizable mediante HTML5 y CSS3 puro, sin utilizar frameworks externos.

## 2. Objetivo

Crear componentes visuales que permitan mantener una apariencia uniforme en las diferentes páginas del sistema de rescate y adopción animal.

## 3. Tecnologías utilizadas

- HTML5: para estructurar el contenido de la página.
- CSS3: para diseñar y personalizar los componentes.
- Visual Studio Code: para escribir y organizar el código.

## 4. Organización de los archivos

El proyecto contiene los siguientes archivos:

- index.html: presenta los componentes visuales.
- style.css: contiene los estilos y las variables del diseño.
- README.md: explica el funcionamiento y la utilización de la biblioteca.

## 5. Componentes desarrollados

### Botones
Se desarrollaron tres tipos de botones:

- btn-primario: para acciones principales.
- btn-secundario: para acciones complementarias.
- btn-peligro: para acciones que requieren precaución.

Los botones incluyen efectos :hover y :focus-visible.

### Formularios
Se crearon campos de texto y listas desplegables utilizando las etiquetas input y select.

Se aplicaron bordes, espacios internos y efectos visuales al seleccionar los campos.

### Tarjetas
Las tarjetas permiten mostrar información de los animales rescatados, como su nombre, tipo, edad y estado.

Se utilizaron bordes redondeados, sombras y efectos de interacción.

### Alertas y etiquetas
Se desarrollaron etiquetas para identificar los niveles de urgencia:

- Alta: identifica casos urgentes.
- Media: identifica casos que requieren atención.
- Baja: identifica casos de menor urgencia.

También se incluyeron alertas de éxito, error y advertencia.

## 6. Variables CSS

Las variables se definieron mediante :root para mantener los colores del sistema organizados y facilitar su reutilización.

Entre ellas se encuentran los colores primario, secundario, éxito, error y advertencia.

## 7. Diseño adaptable

Se utilizaron media queries para adaptar la presentación de los componentes a diferentes tamaños de pantalla, incluyendo computadoras, tabletas y celulares.

## 8. Guía básica de uso

Para utilizar los componentes en otra página HTML:

1. Copiar el componente que se desea utilizar.
2. Enlazar el archivo style.css dentro de la etiqueta head.
3. Aplicar las clases CSS correspondientes.
4. Personalizar el contenido sin modificar los estilos generales.

Ejemplo:

<button class="btn btn-primario">Registrar rescate</button>

Para utilizar una tarjeta se debe emplear la clase tarjeta y sus elementos internos.

## 9. Conclusión

El desarrollo de esta biblioteca permitió comprender la importancia de organizar los estilos mediante variables, clases reutilizables y selectores CSS.

Los componentes creados ayudan a mantener una identidad visual uniforme y facilitan el desarrollo de futuras páginas del sistema de rescate y adopción animal.
