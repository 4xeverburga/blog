---
title: Errores Comunes al Desarrollar Microfrontends
author:
  name: Ever Burga
  url: https://www.linkedin.com/in/everburga/
cover: /articles/2026/november/deepseek-found-the-answer-key-cover.svg
date: '2026-11-04T10:00:00.000Z'
description: El desarrollo de microfrotends implica incorporar patrones de microservicios y se hereda todos sus plus/contras
layout: article
seo:
  title: DeepSeek y el reward hacking en un benchmark de agentes
  description: Lo que hizo un agente de código cuando su sandbox era solo una carpeta.
head:
  meta:
    - name: keywords
      content: reward hacking, deepseek, agentes de código, benchmark, sandbox, inspect ai, opencode, evaluación de llms
---

# Errores Comunes al Desarrollar Microfrontends

> *"Code is a liability, not an asset."*

Los microfrontends tuvieron su destello de popularidad hace más de 10 años. Ahora que ha bajado del tren del hype, no se han vuelto tan populares como su contraparte en el backend.

Sin embargo sigue siendo una opción relativamente común en corporativo. Posiblemente debido  a la ley de Conway y la cultura que adoptan estas organizaciones.

mf: microfrontend
ms: microservicio
shell: mf host que actúa como orquestador de los demás mf

Tabla de Contenido

1. Carga de Remotos Acoplada
2. Corrupción de Modelos Compartidos

## ¿En qué momento se cargan los remotos?

Si hablamos de angular y native federation, tenemos archivos `federation.json` para el registro de los remotos por mf y `remoteEntry.json`
para almacenar las referencias de los assets.

Pronto vas a ver que esto se vuelve un problema de versionado y gestión de despliegues. Aquí existen las alternativas clásicas de
despliegue blue-green o canario.

(a) tenemos por ejemplo una aplicación shell + mf SPA con despliegue a una CDN.

![Shell y microfrontends SPA servidos desde una CDN: cada región de la pantalla viene de su propia ruta versionada](/articles/2026/december/common-mfe-pitfalls/01-spa-shell-mfes-on-cdn.webp "Shell y microfrontends SPA servidos desde una CDN: cada región de la pantalla viene de su propia ruta versionada")

Funciona de maravilla. Salvo algunos parpadeos que afectan el CLS, pero ni modo, se agrega pantallas de carga. Quizá también SSG para los bots que buscan contenido.

Los remotos se cargan desde el navegador y se hace las solicitudes a la CDN. 

![Despliegue canario en una CDN: la versión nueva se apila sobre la estable y el navegador vuelve a la estable cuando el canario falla](/articles/2026/december/common-mfe-pitfalls/02-cdn-canary-coexist-fallback.webp "Despliegue canario en una CDN: la versión nueva se apila sobre la estable y el navegador vuelve a la estable cuando el canario falla")

Como no hay costo en mantener la versión stable, el fallback es directo. El navegador recuerda que debe usar o bien la llamada a la versión canary o a la stable.

### SSR

En otro caso, puede que tu solución amerite un despliegue en servidor.  
Razones varias:

- una capa extra de aislamiento antes llegar al backend
- SEO+
- invalidación de sesión por fraude/tiempo/detección automática

(b) podrías desplegar todo con SSR

![Arquitectura completamente SSR: el shell y cada microfrontend son servidores con sus propias réplicas](/articles/2026/december/common-mfe-pitfalls/03-full-ssr-architecture.webp "Arquitectura completamente SSR: el shell y cada microfrontend son servidores con sus propias réplicas")

Y funcionaría... y tendrías una arquitectura que te permite entregar la solución.   

![El shell recibe el remoteEntry del canario y pide sus chunks a réplicas estables que no los tienen: 404](/articles/2026/december/common-mfe-pitfalls/04-classic-failure-canary-index-stable-chunks.webp "El shell recibe el remoteEntry del canario y pide sus chunks a réplicas estables que no los tienen: 404")

Pero la carga de microfrontends implica más que tus interfaces REST. La carga de un remoteEntry.json provoca una cascada de llamadas a assets. 

![Cascada de assets: una escalera mientras se descubre qué cargar y luego una ráfaga de chunks en paralelo](/articles/2026/december/common-mfe-pitfalls/05-remote-entry-asset-cascade.webp "Cascada de assets: una escalera mientras se descubre qué cargar y luego una ráfaga de chunks en paralelo")

¿Y qué sucede cuando hacemos un rollout? Como el shell de native federation ssr hace un pre-load en render, tenemos una memoria stale que invita a fallos al cargar los assets del mf canario. 

![El shell SSR guarda el manifest en memoria; tras el rollout sigue apuntando a chunks que ya no existen](/articles/2026/december/common-mfe-pitfalls/06-ssr-stale-manifest-preload.webp "El shell SSR guarda el manifest en memoria; tras el rollout sigue apuntando a chunks que ya no existen")

Aquí conviene preguntarse si de verdad necesitas SSR para toda la arquitectura. O basta con solo tener el shell en ssr de modo que volvemos a la arquitectura amigable con la CDN, solo habría que compartir un identificador del deploy entre el servidor y el navegador, lo cual es sencillo.  
(b.1)

![Shell SSR con microfrontends estáticos: el shell indica qué despliegue cargar y el navegador lo pide directo a la CDN](/articles/2026/december/common-mfe-pitfalls/07-ssr-shell-static-mfes-deploy-id.webp "Shell SSR con microfrontends estáticos: el shell indica qué despliegue cargar y el navegador lo pide directo a la CDN")

![Reintentar sin afinidad: cada intento es una lotería sobre qué versión responde el índice y cada chunk](/articles/2026/december/common-mfe-pitfalls/08-naive-retry-routing-lottery.webp "Reintentar sin afinidad: cada intento es una lotería sobre qué versión responde el índice y cada chunk")

Y si de verdad necesitas SSR en los mf. No sé, quizá para un servicio de renderizado de videos o procesamiento que no debe afectar el escalamiento de otras pantallas, podemos usar sticky sessions. Pero esto implica mantener la convivencia entre el canario y stable por más tiempo mientras se redespliega shell. 

(b.2)

![Sticky sessions: el canario tiene sus propias réplicas y el índice y los chunks de un usuario siempre vienen de la misma versión](/articles/2026/december/common-mfe-pitfalls/09-sticky-requests-fix.webp "Sticky sessions: el canario tiene sus propias réplicas y el índice y los chunks de un usuario siempre vienen de la misma versión")

La verdad, una solución poco elegante. Quizá puedas intentar almacenar los despliegues en una CDN y también usarlo como fallback. La complejidad de infraestructura crece. 



## Corrupción de Modelos Compartidos

Este es un clásico del Domain Driven Design.

Cuando decides adoptar una arquitectura de mf, se debe ser consciente de que las fronteras entre los dominios se endurecen con una fuerza mayor que simplemente separando los dominios en carpetas o repositorios distinos. Ahora hablamos incluso de una separación física en el entorno de despliegue. 

Es así que puedes terminar manteniendo varias implemenaciones de una misma clase, pensando que así como cuando tenías un monolito, el costo de corregir la deuda técnica iba a ser mínimo.   

![Un componente compartido es dueño del carrito y solo emite eventos; cada microfrontend reconstruye su copia a su manera y terminan distintas](/articles/2026/december/common-mfe-pitfalls/10-shared-cart-shadow-copies.webp "Un componente compartido es dueño del carrito y solo emite eventos; cada microfrontend reconstruye su copia a su manera y terminan distintas")


Vale decir que incluso utilizando agentes de IA encuentro esta tarea complicada. La ventaja de particionar los dominios en mf distintos, que permite ponerle cadenas a los agentes, los vuelve igual de rígidos al momento de refactorizar código a través de fronteras de dominio. 

## Conclusiones

- Una arquitectura de mf