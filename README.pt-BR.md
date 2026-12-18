<p align="center"><img src="assets/demo.gif" alt="ARA 2050 demo" width="720"></p>

<p align="center"><img src="assets/logo.svg" alt="ARA 2050 logo" width="120"></p>

# ARA 2050 — Planejador de Privacidade de IA Local

**Mantenha o modelo na sua máquina e os dados dentro do cofre.**

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

![CI](https://github.com/allyxzs/ara2050/actions/workflows/ci.yml/badge.svg)

## O que faz

Pontua tarefas de IA local pela sensibilidade dos dados, capacidade offline e uso de RAM, para decidir o que fica no aparelho e o que nunca deve sair de casa.

- Dark premium dashboard with its own visual metaphor (vault), accent #34d399
- Trilingual interface EN (default) / PT / ES with saved preference
- CLI + local JSON API, deterministic offline demo, chart SVG from the code itself

## Interface

![ARA 2050](assets/print.png)

## Gráfico gerado pelo próprio código

![chart](assets/grafico.svg)

## Como rodar

Sem dependências externas. Só biblioteca padrão. (Python)

```bash
./bin/ara2050 demo
./bin/ara2050 plan exemplo/items.json
./bin/ara2050 grafico assets/grafico.svg
./bin/ara2050 serve   # http://127.0.0.1:20500
make check
```

## Demo determinística

```text
ARA 2050 — Planejador de Privacidade de IA Local (demo, 2026-12-18)
- Notes summarizer        90.0  high
- Voice transcriber       86.8  high
- Photo tagger            82.5  high
- Email triage            80.6  high
- Code assistant          73.8  moderate
- Image generator         49.3  watch
average 77.2 · top Notes summarizer · 6 items
```

## Exemplo de entrada

See [`exemplo/items.json`](exemplo/items.json) — Dados fictícios e fixos (data de referência 2026-12-18), totalmente offline. Cada item tem nome e três campos numéricos: `sensitivity` (Sensibilidade tratada (0-10)), `offline_pct` (Capacidade offline %), `ram_gb` (Uso de RAM GB).

## API local

| Method | Rota | Descrição |
|---|---|---|
| GET | `/api/health` | `{"ok":true,"agente":"ara2050","porta":20500}` (verificação de saúde) |
| GET | `/api/demo` | resumo da demo determinística |
| POST | `/api/plan` | analisa itens e devolve o resumo classificado `{"items":[...]}` |

## Testes

```bash
make test
make check   # tests + chart byte-for-byte diff + demo + example
```

## Privacidade

Roda só em `127.0.0.1`, offline, sem telemetria, sem CDN e sem nuvem. Seus dados nunca saem da sua máquina. A interface é trilíngue (EN padrão, PT, ES) com a preferência salva em `localStorage`.

## Limites honestos

Ele planeja limites; não audita modelos, não garante privacidade nem substitui uma revisão de segurança. Confira licenças, telemetria e atualizações de cada ferramenta real.

## Licença

MIT © 2026 allyxzs. See [LICENSE](LICENSE).
