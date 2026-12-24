# Robô caixa fixa

[![Robô caixa fixa](guia/assets/banner-es.jpg)](https://inematds.github.io/robo-caixa-fixa/guia/es/)

**[Português](README.md) · [English](README.en.md) · [Español](README.es.md)**

## Qué es

Quienes quieren un robot de escritorio suelen encontrarse con la parte mecánica: servos, engranajes y cables. Robô caixa fixa es un soporte impreso en 3D que convierte el módulo Waveshare ESP32-S3 con pantalla de 1,54 pulgadas en una cabeza fija sobre una base. El módulo queda completo, con su carcasa y electrónica de fábrica. Necesitas una impresora 3D, Bambu Studio, filamento, el módulo y dos tornillos con tuercas. El diseño se revisó en la computadora, pero aún no se imprimió. La cara en la pantalla y la conversación con IA todavía no existen: esta guía cubre solo el soporte.

## Guía y descargas

**https://inematds.github.io/robo-caixa-fixa/guia/es/**

La guía incluye los STL, el paquete ZIP, el montaje 3D, las verificaciones y los pasos para laminar con la A1. Empieza por la cuna. Los archivos son prototipos de estudio y todavía no se han validado físicamente; no hay G-code ni un perfil 3MF validado.

## Cuánto cuesta

La guía y los archivos 3D son gratuitos, y no se cobra por el uso. Pagas el módulo Waveshare, el filamento y dos tornillos con tuercas, y necesitas tener acceso a una impresora 3D. Revisa el precio en el sitio oficial o en la tienda antes de comprar.

- **📦 Lo que usas:** Bambu Studio, en tu computadora, prepara las dos piezas para la impresora 3D. La guía también muestra el montaje en 3D en el navegador.

## Qué incluye el kit

Este kit te ayuda a probar y adaptar un soporte de escritorio impreso en 3D, sin motores, que sostiene el módulo de pantalla completo como cabeza de robot. Para eso, recibes lo siguiente:

**Las piezas principales**

- **[Cuna del módulo](estudo/berco-ESTUDO.stl)**: sostiene el módulo por abajo, por los lados y por atrás; es la primera pieza que hay que imprimir, para probar el encaje.
- **[Base con columna](estudo/base-ESTUDO.stl)**: apoya el robot en el escritorio y recibe la cuna con dos tornillos; lleva la marca INEMA en relieve.
- **[Montaje en 3D](estudo/montagem-ESTUDO.glb)**: muestra la base, la cuna y el módulo ya en su lugar; el módulo aparece como un bloque simple.
- **[Programa que genera el soporte](cad/gerar.py)**: dibuja las dos piezas, revisa las medidas en la computadora y guarda los archivos; necesita Python y bibliotecas de 3D.

**Lo que viene incluido**

- **[Lámina del diseño](estudo/prancha-ESTUDO.png)**: muestra el conjunto de frente, de lado y en perspectiva, con las medidas principales.
- **[Informe de revisión](estudo/verificacao.json)**: enumera medidas, holguras y pruebas de encaje hechas en la computadora, y avisa lo que falta revisar a mano.
- **[Ficha del proyecto físico (en portugués)](PROJETO-FISICO.md)**: explica el montaje, las medidas, los límites del diseño y el orden de las próximas pruebas.
- **[Ficha de elección de la placa (en portugués)](DEFINICAO.md)**: compara los tipos de placa y las cuatro versiones del módulo, con o sin pantalla táctil y batería.
- **[Referencias de medida y origen](referencias)**: reúne el dibujo oficial con medidas, fotos del módulo y piezas de un robot anterior, solo para consulta.
- **[Programas de las imágenes](scripts)**: separan las piezas montadas y crean imágenes realistas del soporte; necesitan Python y Blender, un programa de 3D.

## El proceso, de principio a fin

Quién hace qué: 🧠 sesión con Nei · ⚙️ script · 🤖 `claude -p`.

1. ⚙️ Generar las piezas y la verificación: `../robos-impressos/.venv/bin/python cad/gerar.py` (guarda en `estudo/`).
2. 🧠 Copiar los archivos STL, GLB y `verificacao.json` de `estudo/` a `guia/downloads/` y rehacer el ZIP de prueba, solo cuando cambie la geometría.
3. ⚙️ Exportar las piezas ensambladas para renderizar: `../robos-impressos/.venv/bin/python scripts/exporta_partes.py <pasta>`.
4. ⚙️ Renderizar las imágenes de la guía en Blender (CPU, ~25 min): `blender -b -P scripts/render_guia.py -- <pasta> <saida>`; convertirlas a `guia/assets/r-*.jpg` y `r-orto-*.webp`.
5. 🧠 Banners PT/EN/ES con Codex (`gerar-banner.sh` de la skill projetos-landing-guia, estilos live y grade), usando el render del conjunto como referencia de forma; revisar el texto de cada uno.
6. 🧠 Escribir la guía PT (`guia/index.html`); ⚙️ traducirla a `guia/en/` y `guia/es/` con `inema-traduz`.
7. 🤖 Revisión independiente; comprobar a 360 px, las imágenes y el visor 3D por HTTP local.
8. 🧠 OK de Nei, commit y push; GitHub Pages publica automáticamente.
9. 🧠 Prueba física del soporte en la A1 (pendiente) antes de liberar los archivos STL finales.

## Archivos del proyecto

- [Proyecto físico (en portugués)](PROJETO-FISICO.md).
- [Definición y variantes (en portugués)](DEFINICAO.md).
- [Generador CAD](cad/gerar.py).
- [Verificación](estudo/verificacao.json).

Dos piezas y dos tornillos M3 × 16 con tuercas, por verificar en el banco de trabajo. INEMA en relieve de 1,2 mm, con letras engrosadas y retraídas 4 mm. El programa para el rostro y la IA quedan para una etapa futura.

## Vídeo del proyecto

https://www.youtube.com/watch?v=BEY94Ag9BWk
