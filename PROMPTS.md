# Uso de IA · Valhalla

Usé ChatGPT como apoyo puntual para entender el enunciado, revisar el HTML y el CSS, corregir bloques y recrear recursos visuales. El PDF de la prueba fue mi referencia principal. Estos son cinco ejemplos de solicitudes que hice durante la prueba


## 1. Documentar las variables del CSS

**Objetivo.** tener todos los estilos de mi css en el `:root` y documentados con que funcion hacia cada uno.

**Prompt exacto**

> creame el root con los estilos que estan definidos en el pdf y documenta su funcion

**Técnica.** Pedí una explicación breve, usando mi pdf como contexto para mi CSS.

**Respuesta y decisión.** La IA puso un comentario encima de cada variable. Conservé los colores y radios del PDF y le falto agregarme el `--font-family`, en el momento de revisar el root lo detecte y lo corregi  

## 2. Crear la imagen de Nosotros

**Objetivo.** Conseguir una imagen para Nosotros que se pareciera a la del pdf.

**Prompt exacto**

> chat hazme un favor ya voy en el sobre nosotros  ahora te muestro como voy y me corriges si tengo erroes, me vas a crear esa imagen que esta en el pdf en ese apartado nosotros, que sea identica 

**Técnica.** entregue como referencia el pdf y le indique en que seccion estaba la img.

**Respuesta y decisión.** La IA creo la imagen del programador frente a los monitores. En mi HTML puse la imagen entre el título y la descripción, con texto alternativo

## 3. Crear los íconos de Servicios

**Objetivo.** Tener los tres íconos de la referencia como archivos SVG separados.

**Prompt exacto**

> chat mira los iconos del pdf y creame esos mismos iconos en svg identicos

**Técnica.** Di una referencia visual y le dije que formato queria que fueran los iconos.

**Respuesta y decisión.** La IA creo los iconos en svg identicos a los de la referencia. Los usé con `alt=""` porque son decorativos y el nombre de cada servicio aparece al lado.

## 4. explicar como mejorar el responsive

**Objetivo.** apoyarme en la IA para mejorar mi responsive y dejarlo de una forma mas optima

**Prompt exacto**

> chat mira lo que llevo del responsive (codigo responsive), me falta mas que todo en modo tablet que puedo agregar para que cumpla con el pdf ayudame urg

**Técnica.** le di mi codigo para que tuviera contexto y la referencia era quedar como las intrucciones del pdf

**Respuesta y decisión.** me devolvio varias sugerencias, que debatimos su por que, le pedi que me explicara dos lineas en especifico (" grid-template-areas:"title image" --- "details image";" y   "grid-column: 1 / -1;") al comprender com funcionaban las agregue a mi responsive y las documente 


## Otros apoyos

También consulté dudas sobre el ancho del botón del menú, las capas del fondo del hero, la etiqueta oculta de los formularios, la validación de correo, el acordeón, el carrusel y el footer. Pedí ejemplos de HTML y CSS para adaptar secciones a los textos de Valhalla. La IA también creó una img de guia para ver como tenia que quedar el resultado final

## Reflexión
Cuando le pedi el root le falto agregar el font family y lo detecte revisando antes de ponerlo en mi codigo.
