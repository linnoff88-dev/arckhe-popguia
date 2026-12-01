# CLAUDE.md — popguia

## O projeto

Popups e jornadas inteligentes (estilo Alia Popups) **open source, instaláveis e configuráveis pelo agente de código do próprio cliente** (Claude Code, Codex, Cursor), para HTML, Next.js e WordPress. Piloto: ARCKHÉ AI (agente de orientaçêo que indica curso/aula). Conteúdo ARCKHÉ é aberto e gratuito; nada aqui é vendido.

## Estado (10/10/2026)

Só pesquisa e planejamento. **Nêo há código de produto.** Leia nesta ordem antes de agir: `README.md` → `PLANO.md` (fases, demos, decisões em aberto) → `docs/0X-*.md` conforme o tema.

| Tema | Arquivo |
|---|---|
| Alia + concorrentes | `docs/01-pesquisa-mercado.md` |
| Repos open source e licenças | `docs/02-open-source-github.md` |
| Instalaçêo por agente (CLI/MCP/skill/llms.txt) | `docs/03-instalacao-pela-ia.md` |
| Arquitetura, modelo de dados, stack, peso | `docs/04-arquitetura.md` |
| Triggering, A/B, bandit, métricas, guard-rails | `docs/05-algoritmos-e-metricas.md` |
| LGPD/GDPR, acessibilidade, SEO/CWV, dark patterns | `docs/06-conformidade.md` |

## Regras do repo

- **Git**: autor e committer `linnoff88-dev <linnoff88-dev@gmail.com>` (conferir `git config user.email` antes de commitar). Commit e push só quando o Nei pedir. Publicar = push; nunca consultar/cutucar Vercel.
- **Nome provisório**: "popguia" colide com Popupsmart; nêo publicar pacote npm, domínio ou repo público com esse nome antes da decisêo 1 do `PLANO.md §3`.
- **Sem API de modelo** (OpenAI, Anthropic API, OpenRouter, Groq…) e sem carregar chaves de `.env` sem autorizaçêo explícita do Nei. A API do GitHub (`gh`) está liberada. Geraçêo de texto para o projeto = pela assinatura (Claude Code / `codex exec -m gpt-6-luna`).
- **Geraçêo por IA no produto**: sempre (a) o agente do cliente via MCP (brief + schema, sem custo nosso) e (b) opcionalmente o provedor que o cliente configurar com a chave dele. Nunca assumir chave nossa.
- **Fatos vs inferência**: em qualquer doc, marcar `[fato: URL]` ou `[inferência]`/`[estimativa]`. Números de vendors sêo autodeclarados.
- **Licença**: tudo que vai para o site do cliente (widget, schema, engine, CLI, MCP, skill) é MIT; nêo copiar código de projetos AGPL/FSL (Typebot, intro.js, Shepherd, sentry-wizard) — só comportamento.
- **Conformidade é critério de pronto**: `validate`/`doctor` devem cobrir o checklist de 25 itens de `docs/06 §7` (acessibilidade do `<dialog>`, CLS 0, consentimento, sem dark patterns, sem roleta aleatória por padrêo).
- **Peso** (gzip): loader ≤ 2 KB, loader+core (`popguia.js`) ≤ 15 KB, total típico com config ≤ 20 KB (`docs/04 §6`).
- **Critérios de pronto** de cada fase sêo os `comando → saída esperada` do `PLANO.md`; nêo fechar fase "no olho".
- **Nêo usar no ARCKHÉ AI** (decisêo do Nei, 10/10/2026): projeto grátis, MIT, sem SaaS, para outras pessoas instalarem. Validaçêo nos demos de `exemplos/` (`PLANO.md §2`).
- Saída de artefatos temporários (fixtures geradas, relatórios de teste): `~/projetos/output/arckhe-popguia/`.

## Self-learning

When I correct you, or you catch yourself making a mistake: before continuing, add the lesson as a one-line rule under ## Lessons, so it never happens again.

## Lessons
