# ⛺ ARA 6110 · Planificador · Campamento

[![CI](https://github.com/allyxzs/ara6110/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6110/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara6110/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara6110/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara6110/)

## Acerca de
Agente local-first y trilingüe de ocio para **Campamento** en el rol de **Planificador**. **Función:** Campamentos con ruta y estructura. Planifica fechas, tareas, presupuesto y recordatorios de tu tiempo libre.

- ⛺ Campamentos con ruta y estructura
- ⛺ Campamento: define la fecha objetivo y trabaja hacia atrás
- ⛺ Deja espacio en el plan para descanso y sorpresas
- ⛺ Revisa antes el clima, horarios y reglas locales

## Captura
![ARA 6110 screenshot](docs/screenshot.png)

## Demostración
![ARA 6110 demo](docs/demo.gif)

## Cómo usar
Abre la página en vivo, elige English, Português o Español (la elección se guarda) y usa las herramientas de la página. Tus entradas se guardan automáticamente en este navegador: los datos de viaje, ubicación, fotos y familia nunca salen de este dispositivo.

## Privacidad y límites
Privado por diseño: los datos de viaje, ubicación, fotos y familia nunca salen de este dispositivo. Sin cuentas y sin rastreo: todo se guarda solo en tu navegador (localStorage). Herramienta educativa de ocio: revisa siempre pronósticos oficiales de clima y marea, reglas del parque y orientación de seguridad antes de ir, y respeta las reglas locales y la naturaleza.

## Desarrollo
Crystal is the primary language: the tested core lives in `src/ara6110.cr` with specs in `spec/ara6110_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
