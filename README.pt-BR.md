# Planejador de Organização de Arquivos Digitais · ARA 5735

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5735/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5735/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Planejador de Organização de Arquivos Digitais logo">

**Planejador local de organização de arquivos digitais com metas, tarefas, prazos e lembretes no aparelho.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Planejador local de organização de arquivos digitais com metas, tarefas, prazos e lembretes no aparelho. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Prazo vira número semanal: caixas ou itens restantes divididos pelas semanas de arquivo. Ajuste o ritmo, nunca o cuidado com originais frágeis.
- Arquivo digital se organiza por nome, não por esperança: data primeiro, assunto depois e uma pasta de entrada esvaziada toda semana.
- Progresso é informação, não pressão: uma semana de arquivo mais lenta é dado para o plano, e o cuidado com originais frágeis vem antes da pressa para o prazo.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre seu arquivo, nomes, datas ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:57350> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Pastas digitais planejadas** = `34.0`
- **Já feito** = `8.5`
- **Feito por semana** = `1.0`
- **Semanas do plano** = `8.0`

Saídas:

- **Falta fazer**: `25.5`
- **Necessário por semana**: `3.19`
- **Projeção no prazo**: `16.5`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara5735 demo
Digital File Organization Planner
{"agent": "ara5735", "name": "Digital File Organization Planner", "inputs": [34.0, 8.5, 1.0, 8.0], "result": [25.5, 3.19, 16.5, 25.0]}
$ ./bin/ara5735 calculate 34.0 8.5 1.0 8.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara5735","port":57350}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seu arquivo, nomes e notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho. Arquivos pessoais e familiares ficam só neste aparelho: nomes, datas, digitalizações e notas nunca são enviados. Compartilhe só o que é seu compartilhar, com consentimento das pessoas vivas citadas. Arquivo digital se organiza por nome, não por esperança: data primeiro, assunto depois e uma pasta de entrada esvaziada toda semana.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (57xx · Memória, Arquivos & Preservação Digital).
