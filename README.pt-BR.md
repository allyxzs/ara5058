# Guia de Animação Infantil · ARA 5058

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5058/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5058/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Guia de Animação Infantil logo">

**Guia interativo de animação infantil com orientações educativas, mitos e verdades e perguntas frequentes.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Guia interativo de animação infantil com orientações educativas, mitos e verdades e perguntas frequentes. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Ensine o primeiro passo desenhável, não o filme inteiro: quem chega aprende terminando um quadro bem feito, com o guia aberto ao lado da mesa.
- Animação infantil respeita o público: silhuetas claras, ritmo gentil, piadas que funcionam sem crueldade e uma prévia de adulto antes de qualquer criança ver.
- Progresso é informação, não pressão: uma semana de desenho mais lenta é dado para o plano, e o descanso de mãos, olhos e costas vem antes da pressa para o prazo.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre suas páginas, cenas, referências ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:50580> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Temas a aprender (episódios infantis)** = `14.0`
- **Temas já cobertos** = `3.5`
- **Temas por semana** = `1.0`
- **Semanas de estudo** = `7.0`

Saídas:

- **Temas restantes**: `10.5`
- **Necessário por semana**: `1.5`
- **Projeção de cobertos**: `10.5`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara5058 demo
Kids Animation Guide
{"agent": "ara5058", "name": "Kids Animation Guide", "inputs": [14.0, 3.5, 1.0, 7.0], "result": [10.5, 1.5, 10.5, 25.0]}
$ ./bin/ara5058 calculate 14.0 3.5 1.0 7.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara5058","port":50580}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Suas páginas, cenas e notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho, e obras protegidas só em trechos curtos com crédito, sem redistribuir. Respeite direitos autorais: obras protegidas só em trechos curtos com crédito, sem redistribuir; desenhe e publique obra sua ou licenciada para você. Animação infantil respeita o público: silhuetas claras, ritmo gentil, piadas que funcionam sem crueldade e uma prévia de adulto antes de qualquer criança ver.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (50xx · Animação, Quadrinhos & Ilustração).
