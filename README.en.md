# Robô caixa fixa

[![Robô caixa fixa](guia/assets/banner-en.jpg)](https://inematds.github.io/robo-caixa-fixa/guia/en/)

**[Português](README.md) · [English](README.en.md) · [Español](README.es.md)**

## What it is

Anyone who wants a desktop robot often runs into the mechanical side: servos, gears, and wires. Robô caixa fixa is a 3D-printed stand that turns the Waveshare ESP32-S3 module with a 1.54-inch display into a fixed head on a base. The module stays whole, with its factory case and electronics. You need a 3D printer, Bambu Studio, filament, the module, and two screws with nuts. The design was checked on a computer, but has not been printed yet. The face on the display and the AI conversation do not exist yet: this guide covers the stand only.

## Guide and downloads

**https://inematds.github.io/robo-caixa-fixa/guia/en/**

The guide includes the STL files, a ZIP package, a 3D assembly, checks, and slicing instructions for the A1. Start with the cradle. The files are for study and have not yet been physically validated; there is no G-code or validated 3MF profile.

## How much it costs

The guide and the 3D files are free, and there is no usage fee. You pay for the Waveshare module, the filament, and two screws with nuts, and you need access to a 3D printer. Check the price on the official website or at the store before buying.

- **📦 What you use:** Bambu Studio, on your computer, prepares the two parts for the 3D printer. The guide also shows the assembly in 3D in the browser.

## What’s in the kit

This kit helps you test and adapt a 3D-printed desktop stand, with no motors, that holds the whole display module as a robot head. Here’s what you get:

**The main parts**

- **[Module cradle](estudo/berco-ESTUDO.stl)**: holds the module from below, from the sides, and from behind; it is the first part to print, to test the fit.
- **[Base with column](estudo/base-ESTUDO.stl)**: supports the robot on the desk and takes the cradle with two screws; it carries the INEMA mark in raised lettering.
- **[3D assembly](estudo/montagem-ESTUDO.glb)**: shows the base, cradle, and module already in place; the module appears as a simple block.
- **[Program that generates the stand](cad/gerar.py)**: draws the two parts, checks the measurements on the computer, and saves the files; it needs Python and 3D libraries.

**What comes with it**

- **[Design sheet](estudo/prancha-ESTUDO.png)**: shows the assembly from the front, from the side, and in perspective, with the main measurements.
- **[Verification report](estudo/verificacao.json)**: lists measurements, clearances, and fit tests done on the computer, and flags what still needs to be checked by hand.
- **[Physical design sheet (in Portuguese)](PROJETO-FISICO.md)**: explains the assembly, the measurements, the limits of the design, and the order of the next tests.
- **[Board selection sheet (in Portuguese)](DEFINICAO.md)**: compares the board types and the four versions of the module, with or without touch and battery.
- **[Measurement and source references](referencias)**: gathers the official drawing with measurements, photos of the module, and parts from an earlier robot, for reference only.
- **[Image programs](scripts)**: separate the assembled parts and create realistic images of the stand; they need Python and Blender, a 3D program.

## The process, start to finish

Who does what: 🧠 session with Nei · ⚙️ script · 🤖 `claude -p`.

1. ⚙️ Generate the parts and verification: `../robos-impressos/.venv/bin/python cad/gerar.py` (writes to `estudo/`).
2. 🧠 Copy the STL, GLB, and `verificacao.json` files from `estudo/` to `guia/downloads/` and rebuild the test ZIP, only when the geometry changes.
3. ⚙️ Export the assembled parts for rendering: `../robos-impressos/.venv/bin/python scripts/exporta_partes.py <pasta>`.
4. ⚙️ Render the guide images in Blender (CPU, ~25 min): `blender -b -P scripts/render_guia.py -- <pasta> <saida>`; convert them to `guia/assets/r-*.jpg` and `r-orto-*.webp`.
5. 🧠 PT/EN/ES banners via Codex (`gerar-banner.sh` from the projetos-landing-guia skill, live and grade styles), using the assembled render as a shape reference; check the text on each one.
6. 🧠 Write the PT guide (`guia/index.html`); ⚙️ translate it into `guia/en/` and `guia/es/` with `inema-traduz`.
7. 🤖 Independent review; check at 360 px, the images, and the 3D viewer over local HTTP.
8. 🧠 Nei’s OK, commit, and push; GitHub Pages publishes automatically.
9. 🧠 Physical test of the cradle on the A1 (pending) before releasing the final STL files.

## Project files

- [Physical project](PROJETO-FISICO.md) (in Portuguese).
- [Definition and variants](DEFINICAO.md) (in Portuguese).
- [CAD generator](cad/gerar.py).
- [Verification](estudo/verificacao.json).

Two parts and two M3 × 16 screws with nuts, to be checked at the workbench. INEMA is embossed 1.2 mm, thickened and recessed by 4 mm. The face program and AI are planned for a future stage.
## Project video

https://www.youtube.com/watch?v=BEY94Ag9BWk
