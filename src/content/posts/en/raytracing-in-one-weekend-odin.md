---
title: "Ray Tracing in One Weekend, in Odin"
date: 2026-09-10
thumbnail: "/images/posts/rtiow-final.png"
thumbnailAlt: "Final render: spheres with random colors and materials on a grey plane"
tags: ["Odin", "Graphics", "Ray Tracing"]
---

I'd been wanting to learn [Odin](https://odin-lang.org/) for a while. Reading the documentation and doing simple exercises felt a bit boring and unnecessary, especially for a programming language that follows a paradigm that I'm already familiar with. Instead of doing that I searched for anything cool to build that needs the speed that a non garbage collected language has and ended up with [Ray Tracing in One Weekend](https://raytracing.github.io/books/RayTracingInOneWeekend.html). It's a short CC0 licensed book that teaches how to build a simple brute-force path tracer. I followed the concepts shown in the book and when I didn't understand how to do something with the Odin syntax I just looked at the documentation, this made learning it quite fast while also being quite fun.

I'd recommend this to any programmer. Don't let the "ray tracing" name put you off, the only math you need is high school level, and the book explains every formula it uses quite well. And honestly, I believe that if you write it in a language other than C++ it will be even better, otherwise you may fall into the trap of just copy and pasting the blocks of code to end a chapter faster and not actually understanding or learning anything.

## Result

<div class="img-file">rtiow-final.png</div>
<div class="img-frame">
    <img src="/images/posts/rtiow-final.png" alt="The final scene: a big matte sphere and a metal sphere surrounded by hundreds of small random spheres" />
    The final scene from the book.
</div>

<br>

As previously mentioned the [book](https://raytracing.github.io/books/RayTracingInOneWeekend.html) is
free online. My code is [on GitHub](https://github.com/DCCXXV/).
