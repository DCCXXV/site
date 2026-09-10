---
title: "Ray Tracing in One Weekend, en Odin"
date: 2026-09-10
thumbnail: "/images/posts/rtiow-final.png"
thumbnailAlt: "Render final: esferas de distintos colores y materiales sobre un plano gris"
tags: ["Odin", "Gráficos", "Ray Tracing"]
---

Llevaba tiempo queriendo aprender [Odin](https://odin-lang.org/). Leer la
documentación y hacer ejercicios simples se me hacía un poco aburrido e
innecesario, sobre todo para un lenguaje que sigue un paradigma con el que ya
estoy familiarizado. En vez de eso busqué cualquier cosa interesante de
construir que necesitara la velocidad que da un lenguaje sin recolector de
basura, y acabé en [Ray Tracing in One
Weekend](https://raytracing.github.io/books/RayTracingInOneWeekend.html). Es un
libro corto con licencia CC0 que enseña a construir un path tracer simple por
fuerza bruta. Seguí los conceptos del libro y, cuando no sabía cómo hacer algo
con la sintaxis de Odin, simplemente miraba la documentación; así aprenderlo fue
bastante rápido y además bastante divertido.

Se lo recomendaría a cualquier programador. Que no te eche para atrás el nombre
"ray tracing", las únicas matemáticas que necesitas son de nivel de bachillerato,
y el libro explica bastante bien cada fórmula que usa. Y sinceramente, creo que
si lo escribes en un lenguaje que no sea C++ será aún mejor; si no, puedes caer
en la trampa de solo copiar y pegar los bloques de código para terminar un
capítulo más rápido sin entender ni aprender nada de verdad.

## Resultado

<div class="img-file">rtiow-final.png</div>
<div class="img-frame">
    <img src="/images/posts/rtiow-final.png" alt="La escena final: una esfera mate grande y una esfera metálica rodeadas de cientos de esferas pequeñas aleatorias" />
    La escena final del libro.
</div>

<br>

Como mencioné previamente el [libro](https://raytracing.github.io/books/RayTracingInOneWeekend.html) está
gratis online. El código de mi proyecto está [en GitHub](https://github.com/DCCXXV/).
