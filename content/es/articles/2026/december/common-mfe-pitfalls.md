---
title: Errores Comunes al Desarrollar Microfrontends
author:
  name: Ever Burga
  url: https://www.linkedin.com/in/everburga/
cover: /articles/2026/december/common-mfe-pitfalls-cover.webp
date: '2026-12-05T10:00:00.000Z'
description: El desarrollo de microfrontends implica incorporar patrones de microservicios y se hereda todos sus plus/contras
layout: article
seo:
  title: Errores comunes al desarrollar microfrontends
  description: Carga de remotos, despliegues canario y blue-green con SSR, y modelos compartidos que se corrompen entre microfrontends.
head:
  meta:
    - name: keywords
      content: microfrontends, native federation, module federation, angular, ssr, cdn, despliegue canario, blue-green, domain driven design
---

# Errores Comunes al Desarrollar Microfrontends

::div{.hero-breakout}
  :::div{.hero-breakout-inner}
  ![Shell y microfrontends SPA servidos desde una CDN: cada región de la pantalla viene de su propia ruta versionada](/articles/2026/december/common-mfe-pitfalls/01-spa-shell-mfes-on-cdn.webp "Shell y microfrontends SPA servidos desde una CDN: cada región de la pantalla viene de su propia ruta versionada")
  :::
::

> *"Code is a liability, not an asset."*

Los microfrontends tuvieron su destello de popularidad hace más de 10 años. Ahora que ha bajado del tren del hype, no se han vuelto tan populares como su contraparte en el backend.

Sin embargo sigue siendo una opción relativamente común en corporativo. Posiblemente debido  a la ley de Conway y la cultura que adoptan estas organizaciones.

- mfe: microfrontend
- ms: microservicio
- shell: mfe host que actúa como orquestador de los demás mfe

**Tabla de Contenido**

1. [Carga de Remotos Acoplada](#en-qu%C3%A9-momento-se-cargan-los-remotos)
2. [Corrupción de Modelos Compartidos](#corrupci%C3%B3n-de-modelos-compartidos)
3. [Conclusiones](#conclusiones)

## ¿En qué momento se cargan los remotos?

Si hablamos de angular y native federation, tenemos archivos `federation.json` para el registro de los remotos por mfe y `remoteEntry.json`
para almacenar las referencias de los assets.

Pronto vas a ver que esto se vuelve un problema de versionado y gestión de despliegues. Aquí existen las alternativas clásicas de despliegue blue-green y canario. Aunque cada una con sus desafíos.

(a) tenemos por ejemplo una aplicación shell + mfe SPA con despliegue a una CDN.

![Despliegue en una CDN: v1.2 se apila sobre v1.1 y el navegador vuelve a v1.1 cuando v1.2 falla](/articles/2026/december/common-mfe-pitfalls/02-cdn-canary-coexist-fallback.webp "Despliegue en una CDN: v1.2 se apila sobre v1.1 y el navegador vuelve a v1.1 cuando v1.2 falla")Funciona de maravilla. Salvo algunos parpadeos que afectan el CLS, pero ni modo, se agrega pantallas de carga. Quizá también SSG para los bots que buscan contenido.

Los remotos se cargan desde el navegador y se hace las solicitudes a la CDN. 

Como no hay costo en mantener un historial de versiones, el retry es directo. El navegador recuerda que en caso de un fallo debe reintentar la última versión estable. O el navegador o tu CDN.

### SSR

En otro caso, puede que tu solución amerite un despliegue en servidor.  
Razones varias:

- una capa extra de aislamiento antes llegar al backend
- SEO+
- invalidación de sesión por fraude/tiempo/detección automática

(b) podrías desplegar todo con SSR

![Arquitectura completamente SSR: el shell y cada microfrontend son servidores con sus propias réplicas](/articles/2026/december/common-mfe-pitfalls/03-full-ssr-architecture.webp "Arquitectura completamente SSR: el shell y cada microfrontend son servidores con sus propias réplicas")

Y funcionaría... y tendrías una arquitectura que te permite entregar la solución. 

Pero la carga de microfrontends implica más que tus interfaces REST. La carga de un remoteEntry.json provoca una cascada de llamadas a assets. 

![Cascada de assets: una escalera mientras se descubre qué cargar y luego una ráfaga de chunks en paralelo](/articles/2026/december/common-mfe-pitfalls/05-remote-entry-asset-cascade.webp "Cascada de assets: una escalera mientras se descubre qué cargar y luego una ráfaga de chunks en paralelo")

¿Y qué sucede cuando hacemos un rollout? Como el shell de native federation (al menos en Angular) hace un pre-load cada que inicia, tenemos una memoria stale que invita a fallos al cargar los assets del mfe canario. 

A continuación dos errores casi cómicos, para los despliegues blue-green y rollout.

![El shell SSR guarda el manifest en memoria; tras el rollout sigue apuntando a chunks que ya no existen](/articles/2026/december/common-mfe-pitfalls/06-ssr-stale-manifest-preload.webp "El shell SSR guarda el manifest en memoria; tras el rollout sigue apuntando a chunks que ya no existen")

![Reintentar sin afinidad: cada intento es una lotería sobre qué versión responde el índice y cada chunk](/articles/2026/december/common-mfe-pitfalls/08-naive-retry-routing-lottery.webp "Reintentar sin afinidad: cada intento es una lotería sobre qué versión responde el índice y cada chunk")

Aquí conviene preguntarse si de verdad necesitas SSR para toda la arquitectura. O basta con solo tener el shell en ssr de modo que volvemos a la arquitectura amigable con la CDN, solo habría que compartir un identificador del deploy entre el servidor y el navegador, lo cual es sencillo.  
(b.1)

![Shell SSR con microfrontends estáticos: el shell carga el microfrontend directo del bucket para renderizar y el navegador luego pide esa misma versión a través de la CDN](/articles/2026/december/common-mfe-pitfalls/07-ssr-shell-static-mfes-deploy-id.webp "Shell SSR con microfrontends estáticos: el shell carga el microfrontend directo del bucket para renderizar y el navegador luego pide esa misma versión a través de la CDN")

Y si de verdad necesitas SSR en los mfe. No sé, quizá para un servicio de renderizado de videos o procesamiento que no debe afectar el escalamiento de otras pantallas, podemos usar sticky sessions. Pero esto implica mantener la convivencia entre el canario y stable por más tiempo mientras se redespliega shell. 

(b.2)

![Sticky sessions: v1.2 tiene sus propias réplicas y el índice y los chunks de un usuario siempre vienen de la misma versión](/articles/2026/december/common-mfe-pitfalls/09-sticky-requests-fix.webp "Sticky sessions: v1.2 tiene sus propias réplicas y el índice y los chunks de un usuario siempre vienen de la misma versión")

La verdad, una solución poco elegante. Quizá puedas intentar almacenar los despliegues en una CDN y también usarlo como fallback. La complejidad de infraestructura crece. 

## Corrupción de Modelos Compartidos

Este es un clásico del Domain Driven Design.

Cuando decides adoptar una arquitectura de mfe, se debe ser consciente de que las fronteras entre los dominios se endurecen con una fuerza mayor que simplemente separando los dominios en carpetas o repositorios distinos. Ahora hablamos incluso de una separación física en el entorno de despliegue. 

Es así que puedes terminar manteniendo varias implemenaciones de una misma clase, pensando que así como cuando tenías un monolito, el costo de corregir la deuda técnica iba a ser mínimo. 

![Un componente compartido es dueño del carrito y solo emite eventos; cada microfrontend reconstruye su copia a su manera y terminan distintas](/articles/2026/december/common-mfe-pitfalls/10-shared-cart-shadow-copies.webp "Un componente compartido es dueño del carrito y solo emite eventos; cada microfrontend reconstruye su copia a su manera y terminan distintas")

Vale decir que incluso utilizando agentes de IA encuentro esta tarea complicada. La ventaja de particionar los dominios en mfe distintos, que permite ponerle cadenas a los agentes, los vuelve igual de rígidos al momento de refactorizar código a través de fronteras de dominio. 

## Conclusiones

- La elección de una arquitectura de software con desarrollo desacoplado implica tomar mucho más detalle al upfront-planning puesto que el costo de un error se multiplica. Ni la IA nos salva.
- Si vas a hacer mfe's con SSR... por favor convence a tu equipo de que mejor no lo hagan. Salvo sea totalmente necesario. Implica multiplicar la dificultad técnica de mantener todos los frontends alineados. Considera que además el debugging será en el servidor, y tendrás que mantener dos fuentes de errores: navegador y el servidor.
