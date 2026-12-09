Valhalla · Landing page de auditoría de software
	
Nombre: David Payares Bohorquez
Clan	Ubuntu
Cohorte	8
Enlaces
Repositorio: https://github.com/bohorquedev/valhalla-landing-david-payares.git
Sitio publicado: https://bohorquedev.github.io/valhalla-landing-david-payares/
Capturas
Móvil (375 px)

![Vista móvil de Valhalla a 375 px](./assets/img/screen-375.png)




Escritorio (1440 px)
![Vista de escritorio de Valhalla a 1440 px](./assets/img/screen-1440.png)


Validador W3C

Resultado del validador W3C sin errores
![Prueba w3c](./assets/img/w3c.png)

Si el validador devuelve advertencias o errores, anótalos aquí y explica por qué los dejaste o cómo los resolverás.

Decisiones técnicas

1. Elección de etiquetas HTML
Qué elegí: Al documentarme mas sobre html semantico decidi usar etiquetas recomendadas para cada parte de mi pagina, por ejemplo en los testimonios use blockquet ya que me ofrece una semantica mas explicativa para lo que se esta mostrando en vez de usar solo una etiqueta <p>, para el resto del codigo use las etiquetas por defecto para cada seccion.
Qué alternativa descarté: descarte usar listas en las preguntas frecuentes y usar un details ya que me ofrece una mejor visual de mi pagina.
Por qué: qué aporta a la accesibilidad, al SEO o a la estructura.
2. Grid o Flexbox en una sección concreta
Sección: por ejemplo, Servicios, Nosotros, Testimonios o el formulario.
Qué elegí: Grid / Flexbox.
Por qué: Use ambas en los que lo requeria, use grid en una seccion para evitar media querys y dar un codigo mas limpio
3. Menú de navegación sin JavaScript
Cómo lo resolví:carrusel horizontal con scroll-snap, nativo y sin JS. Cada tarjeta se "imanta" al soltar el dedo. .
Limitaciones que encontré: limitaciones en la interactividad de los botones del carrusel.


***Declaración de uso de IA**
¿Usé IA en este proyecto? Sí 
¿En qué?: revisar la semántica del HTML, estructurar el CSS, redactar este README, depurar un error.
¿Dónde está documentado?: En PROMPTS.MD
Qué entendí y qué modifiqué: Entendi cada linea y para que la uso, solo cambie la importacion del fonts y la regla general de la base ya que lo hizo de una forma un poco vieja y solo lo adapte a como se hace ahora.
Retos encontrados y cómo los resolví
Reto 1: CARRUSEL
Qué pasó: los botones no tiene intectatividad 
Cómo lo resolví: Al no poder usar JS en el css aplique reglas para realizar la accion con el mouse.
Qué aprendí: como realizar un carrusel sin JS
