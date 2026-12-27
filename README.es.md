# Guía de Fotografías Antiguas · ARA 5708

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5708/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5708/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Guía de Fotografías Antiguas logo">

**Guía interactiva de fotografías antiguas con orientación educativa, mitos y verdades y preguntas frecuentes.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Guía interactiva de fotografías antiguas con orientación educativa, mitos y verdades y preguntas frecuentes. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Enseña el primer paso cuidadoso, no todo el archivo: quien llega aprende terminando una caja bien hecha, con la guía abierta junto a la mesa.
- La fotografía antigua se desvanece por los bordes: tómala por los márgenes, anota nombres en una ficha aparte y digitaliza antes de que falte la última persona que recuerda.
- El progreso es información, no presión: una semana de archivo más lenta es un dato para el plan, y el cuidado con originales frágiles va antes que la prisa por el plazo.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre tu archivo, nombres, fechas o ti se envía a ningún lugar.

![Screenshot](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:57080> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinista)

Entradas (ver `exemplo/entrada.json`):

- **Temas por aprender (fotografías antiguas)** = `14.0`
- **Temas ya cubiertos** = `3.5`
- **Temas por semana** = `1.0`
- **Semanas de estudio** = `7.0`

Salidas:

- **Temas restantes**: `10.5`
- **Necesario por semana**: `1.5`
- **Proyección de cubiertos**: `10.5`
- **Progreso hasta aquí (%)**: `25.0`

```console
$ ./bin/ara5708 demo
Old Photographs Guide
{"agent": "ara5708", "name": "Old Photographs Guide", "inputs": [14.0, 3.5, 1.0, 7.0], "result": [10.5, 1.5, 10.5, 25.0]}
$ ./bin/ara5708 calculate 14.0 3.5 1.0 7.0 1
```

![Cifra principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interfaz web trilingüe |
| `GET /api/health` | `{"ok":true,"agent":"ara5708","port":57080}` |
| `GET /api/demo` | Demo determinista en JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y los specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tu archivo, nombres y notas nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: sin cuentas, sin rastreo, nada sale de este dispositivo. Los archivos personales y familiares quedan solo en este dispositivo: nombres, fechas, escaneos y notas nunca se suben. Comparte solo lo que es tuyo compartir, con consentimiento de las personas vivas nombradas. La fotografía antigua se desvanece por los bordes: tómala por los márgenes, anota nombres en una ficha aparte y digitaliza antes de que falte la última persona que recuerda.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Parte de la familia ARA (57xx · Memoria, Archivos y Preservación Digital).
