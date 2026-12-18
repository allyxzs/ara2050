<p align="center"><img src="assets/demo.gif" alt="ARA 2050 demo" width="720"></p>

<p align="center"><img src="assets/logo.svg" alt="ARA 2050 logo" width="120"></p>

# ARA 2050 — Planificador de Privacidad de IA Local

**Mantén el modelo en tu máquina y los datos dentro de la bóveda.**

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

![CI](https://github.com/allyxzs/ara2050/actions/workflows/ci.yml/badge.svg)

## Qué hace

Puntúa tareas de IA local por sensibilidad de datos, capacidad sin conexión y uso de RAM, para decidir qué queda en el dispositivo y qué nunca debe salir de casa.

- Dark premium dashboard with its own visual metaphor (vault), accent #34d399
- Trilingual interface EN (default) / PT / ES with saved preference
- CLI + local JSON API, deterministic offline demo, chart SVG from the code itself

## Interfaz

![ARA 2050](assets/print.png)

## Gráfico generado por el propio código

![chart](assets/grafico.svg)

## Cómo ejecutar

Sin dependencias externas. Solo biblioteca estándar. (Python)

```bash
./bin/ara2050 demo
./bin/ara2050 plan exemplo/items.json
./bin/ara2050 grafico assets/grafico.svg
./bin/ara2050 serve   # http://127.0.0.1:20500
make check
```

## Demo determinística

```text
ARA 2050 — Planificador de Privacidad de IA Local (demo, 2026-12-18)
- Notes summarizer        90.0  high
- Voice transcriber       86.8  high
- Photo tagger            82.5  high
- Email triage            80.6  high
- Code assistant          73.8  moderate
- Image generator         49.3  watch
average 77.2 · top Notes summarizer · 6 items
```

## Ejemplo de entrada

See [`exemplo/items.json`](exemplo/items.json) — Datos ficticios y fijos (fecha de referencia 2026-12-18), totalmente sin conexión. Cada elemento tiene nombre y tres campos numéricos: `sensitivity` (Sensibilidad tratada (0-10)), `offline_pct` (Capacidad sin conexión %), `ram_gb` (Uso de RAM GB).

## API local

| Method | Ruta | Descripción |
|---|---|---|
| GET | `/api/health` | `{"ok":true,"agente":"ara2050","porta":20500}` (comprobación de salud) |
| GET | `/api/demo` | resumen de la demo determinística |
| POST | `/api/plan` | analiza elementos y devuelve el resumen clasificado `{"items":[...]}` |

## Pruebas

```bash
make test
make check   # tests + chart byte-for-byte diff + demo + example
```

## Privacidad

Funciona solo en `127.0.0.1`, sin conexión, sin telemetría, sin CDN y sin nube. Tus datos nunca salen de tu máquina. La interfaz es trilingüe (EN por defecto, PT, ES) con la preferencia guardada en `localStorage`.

## Límites honestos

Planifica límites; no audita modelos, no garantiza privacidad ni sustituye una revisión de seguridad. Revisa licencias, telemetría y actualizaciones de cada herramienta real.

## Licencia

MIT © 2026 allyxzs. See [LICENSE](LICENSE).
