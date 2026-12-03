---
title: "nemsy"
rank: 2
size: large
thumbnail: "/images/projects/nemsy_hero.webp"
thumbnailAlt: "Página de inicio de nemsy"
description: "Una plataforma web colaborativa y sin anuncios para que los estudiantes compartan y encuentren apuntes y recursos universitarios. Mi Trabajo de Fin de Grado."
tags: ["Web", "Go", "SvelteKit", "PostgreSQL", "Uni"]
---

> Una plataforma web colaborativa y sin anuncios para que los estudiantes compartan y encuentren apuntes y recursos universitarios. Mi Trabajo de Fin de Grado.

## Por qué

Hasta hace relativamente poco, en España no existían plataformas bien integradas donde compartir apuntes, exámenes u otros recursos académicos; los estudiantes dependían de intercambios en persona o de grupos de mensajería sin persistencia real. En 2015 se lanzó Wuolah, una plataforma que sí se integraba con los centros educativos y permitía subir apuntes vinculados específicamente a una asignatura de un grado concreto. Sin embargo, esta plataforma presenta limitaciones significativas de rendimiento y un modelo de monetización basado en publicidad intensiva que deteriora la experiencia del usuario.

Este Trabajo de Fin de Grado describe el diseño e implementación de una aplicación web alternativa que permite a estudiantes compartir, buscar y descargar apuntes sin interferencias, con un énfasis en la rapidez y la ligereza desde el inicio. La plataforma está diseñada para integrarse con las asignaturas, estudios y centros educativos tanto de España como del extranjero. Debido a las limitaciones de tiempo y al carácter tedioso del proceso más que dificultad técnica, la integración completa solo se ha realizado sobre la UCM, aunque la arquitectura está preparada para su expansión a otros centros: únicamente sería necesario desarrollar un _web crawler_ adaptado a la página de cada uno.

Para obtener toda la información necesaria se ha utilizado una combinación de _web scraping_ y el desarrollo de un _script_ que utiliza Jetbrains SWOT, una lista de dominios de correo académicos, para conseguir todos los centros educativos y sus dominios. Los usuarios que completan el proceso de _onboarding_ podrán ver todas las asignaturas de su grado separadas por año y ver los apuntes que otros usuarios han compartido. Además, podrán buscar globalmente entre todos los apuntes de la plataforma gracias a la utilización de _Full Text Search_ que permite una búsqueda instantánea aun con millones de apuntes.

La plataforma está construida siguiendo una arquitectura cliente-servidor: un backend desarrollado en Go, elegido por su rendimiento y la solidez de su ecosistema para la construcción de APIs, un frontend en SvelteKit que proporciona una interfaz limpia y responsiva y PostgreSQL como base de datos lo que facilita ciertas funcionalidades.

Disponible en: https://nemsy.org

## Características

- **Inicio de sesión con Google** que además detecta tu universidad a partir del dominio de tu correo
- **Universidades, grados y asignaturas** que se cargan automáticamente con JetBrains SWOT y un scraper de la UCM
- **Recursos con varios archivos**, con vista previa en el navegador (PDF, imágenes, Markdown)
- **Búsqueda global** con Full Text Search de PostgreSQL, campos ponderados y soporte de tildes
- **Reportes y moderación** con panel de administración
- **Diseño para escritorio y móvil**, con vista desplegada y compacta

<div class="img-file">hero.webp</div>
<div class="img-frame">
    <a href="/images/projects/nemsy_hero.webp" class="glightbox" data-description="Página de inicio para usuarios no autenticados">
        <img src="/images/projects/nemsy_hero.webp" alt="Página de inicio para usuarios no autenticados" />
    </a>
    Página de inicio para usuarios no autenticados
</div>

<div class="img-file">desplegado.webp</div>
<div class="img-frame">
    <a href="/images/projects/nemsy_desplegado.webp" class="glightbox" data-description="Listado de recursos en modo desplegado">
        <img src="/images/projects/nemsy_desplegado.webp" alt="Listado de recursos en modo desplegado" />
    </a>
    Listado de recursos en modo desplegado
</div>

<div class="img-file">compacto.webp</div>
<div class="img-frame">
    <a href="/images/projects/nemsy_compacto.webp" class="glightbox" data-description="Listado de recursos en modo compacto">
        <img src="/images/projects/nemsy_compacto.webp" alt="Listado de recursos en modo compacto" />
    </a>
    Listado de recursos en modo compacto
</div>

<div class="img-file">busqueda.webp</div>
<div class="img-frame">
    <a href="/images/projects/nemsy_busqueda.webp" class="glightbox" data-description="Búsqueda global">
        <img src="/images/projects/nemsy_busqueda.webp" alt="Búsqueda global" />
    </a>
    Búsqueda global
</div>

<div class="img-file">recurso.webp</div>
<div class="img-frame">
    <a href="/images/projects/nemsy_recurso.webp" class="glightbox" data-description="Vista de un recurso">
        <img src="/images/projects/nemsy_recurso.webp" alt="Vista de un recurso" />
    </a>
    Vista de un recurso
</div>

<div class="img-file">compartir.webp</div>
<div class="img-frame">
    <a href="/images/projects/nemsy_compartir.webp" class="glightbox" data-description="Creación de un recurso">
        <img src="/images/projects/nemsy_compartir.webp" alt="Creación de un recurso" />
    </a>
    Creación de un recurso
</div>

<div class="img-file">onboarding.webp</div>
<div class="img-frame">
    <a href="/images/projects/nemsy_onboarding.webp" class="glightbox" data-description="Selección de universidad durante el onboarding">
        <img src="/images/projects/nemsy_onboarding.webp" alt="Selección de universidad durante el onboarding" />
    </a>
    Selección de universidad durante el onboarding
</div>

<div class="img-file">admin.webp</div>
<div class="img-frame">
    <a href="/images/projects/nemsy_admin.webp" class="glightbox" data-description="Panel de administración con reportes pendientes">
        <img src="/images/projects/nemsy_admin.webp" alt="Panel de administración con reportes pendientes" />
    </a>
    Panel de administración con reportes pendientes
</div>

## Stack

- **Backend:** Go, Chi, PostgreSQL, sqlc, almacenamiento compatible con S3 (Hetzner, minio-go)
- **Frontend:** SvelteKit, Svelte 5, TypeScript
- **Testing:** Vitest, Playwright, k6
- **Despliegue:** Docker Compose en un VPS

## Lo que aprendí

- **Diseñar primero la API REST**, el endpoint antes que la interfaz, tras descartar un enfoque inicial con GraphQL que resultó innecesario
- **SQL con tipos seguros con sqlc** y evolución del esquema mediante migraciones
- **Full Text Search en PostgreSQL** en lugar de usar un motor de búsqueda aparte
- **Transacciones con compensación** para subidas que afectan a la base de datos y al almacenamiento de objetos
- **Medir el rendimiento** con pruebas de carga en k6 y Lighthouse, superando a Wuolah en las cuatro puntuaciones de Lighthouse
- **Documentarlo todo** en una memoria completa escrita en Typst

## Enlaces

- [Sitio](https://nemsy.org)
- [Repositorio de GitHub](https://github.com/DCCXXV/nemsy)
