# Valhalla

Landing page de una empresa que audita la calidad y la seguridad del software de pymes latinoamericanas. La construí con HTML y CSS propio, empezando por la vista móvil.

- **Autor:** Juan David Henao Jaramillo
- **Clan:** Tesla
- **Cohorte:** 8
- **Repositorio público:** https://github.com/juandasan1432-commits/Prueba-Tecnica-Juan-David-Henao-.git
- **Sitio publicado:** https://juandasan1432-commits.github.io/Prueba-Tecnica-Juan-David-Henao-/

## Capturas

- **Móvil (375 px):** ![alt text](image.png)
- **Escritorio (1440 px):** ![alt text](image-1.png)
- **Validador HTML del W3C:** [Agregar captura del resultado]

## Decisiones técnicas

1. Usé `details` y `summary` en el menú móvil y las preguntas frecuentes para abrir y cerrar su contenido sin JavaScript.
2. Usé Flexbox para apilar el contenido en móvil y Grid para organizar secciones como Nosotros en dos columnas cuando hay más espacio.
3. Hice el carrusel con desplazamiento horizontal y `scroll-snap`. Los indicadores enlazan al identificador de cada testimonio.

## Puntos extra y uso de IA

- **Plus B — Uso de IA:** Sí. Usé ChatGPT para revisar el enunciado y partes del código, aclarar dudas y preparar recursos visuales. Documenté los prompts y cómo apliqué la ayuda en [PROMPTS.md](./PROMPTS.md).

## Retos y soluciones

- El botón del menú ocupaba toda la fila. Le puse `width: fit-content` para ajustarlo a su contenido y `margin-left: auto` para llevarlo a la derecha.
- Quería mostrar primero el título y luego la imagen en móvil. En pantallas más anchas usé `grid-template-areas` para poner la imagen a la derecha sin cambiar el orden del HTML.
-El carrusel se movía bien, pero la tarjeta que quedaba de principal no se pintaba de lima. Así que agregué container-type: scroll-state a cada tarjeta y usé @container scroll-state(snapped: x) para saber cuál quedó alineada al deslizar. Cuando eso pasa, le cambio el fondo a lima y el texto a oscuro para que se lea bien.

en el commit se me subio con el nombre de ramel gonzales ya que no hice git config, disculpas (mi nombre es juan david henao)
