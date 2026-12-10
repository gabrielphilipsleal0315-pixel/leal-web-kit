# Freelancer Site System

Meu kit de trabalho para criar sites como freelancer: as skills (instruções para assistentes de IA), os papéis de revisão, os modelos e os checklists que uso do primeiro contato com o cliente até a entrega.

Este repositório guarda **método**, não código de clientes. Nenhum dado de cliente, senha ou chave fica aqui.

> As skills foram escritas primeiro para o **Codex** (OpenAI). Elas usam o formato aberto `SKILL.md` (cabeçalho com `name` e `description`), que também funciona no **Claude Code**. Os arquivos `agents/openai.yaml` dentro de algumas skills só servem para o Codex.

## O fluxo de um site

| Etapa | Skill | Para que serve |
| --- | --- | --- |
| 1. Encontrar clientes | [`freelancer-site-prospecting`](skills/freelancer-site-prospecting/SKILL.md) | Escolher nicho e região e escrever abordagens personalizadas, sem spam. |
| 2. Conversar com o cliente | [`entrevista-cliente-site`](skills/entrevista-cliente-site/SKILL.md) | Perguntas certas para descobrir o que o cliente precisa e virar um briefing. |
| 3. Fechar o escopo | [`freelancer-site-briefing`](skills/freelancer-site-briefing/SKILL.md) | Transformar o briefing em escopo, proposta e próximos passos. |
| 4. Guardar o contexto | [`contexto-do-projeto`](skills/contexto-do-projeto/SKILL.md) | Manter um resumo curto e atual do projeto entre sessões. |
| 5. Construir | [`freelancer-site-build`](skills/freelancer-site-build/SKILL.md) | Construir só o que foi aprovado, leve e responsivo. |
| 5. Construir (visual) | [`padrao-visual-freelancer`](skills/padrao-visual-freelancer/SKILL.md) | Direção visual própria e revisão contra aparência genérica. |
| 6. Testar | [`teste-visual-de-sites`](skills/teste-visual-de-sites/SKILL.md) | Conferir o site de verdade no desktop e no celular. |
| 6. Testar | [`freelancer-site-qa`](skills/freelancer-site-qa/SKILL.md) | Revisão final de navegação, formulários e riscos básicos. |
| 6. Testar (se estiver lento) | [`performance-de-sites`](skills/performance-de-sites/SKILL.md) | Melhorar velocidade depois de uma medição real. |
| 7. Entregar | [`freelancer-site-handoff`](skills/freelancer-site-handoff/SKILL.md) | Entrega organizada: acessos, domínio, manutenção e pendências. |
| 8. Aprender | [`retrospective-de-sites`](skills/retrospective-de-sites/SKILL.md) | Retrospectiva com erros, acertos e melhorias para o próximo projeto. |

## Skills de apoio

| Skill | Para que serve |
| --- | --- |
| [`designer-de-interfaces`](skills/designer-de-interfaces/SKILL.md) | Melhorar visual e usabilidade de sites, apps e dashboards. |
| [`agente-recriador-figma`](skills/agente-recriador-figma/SKILL.md) | Recriar uma screenshot como tela editável no Figma, sem redesenhar. |
| [`pesquisador-de-skills-github`](skills/pesquisador-de-skills-github/SKILL.md) | Pesquisar e comparar skills e ferramentas no GitHub antes de criar ou instalar algo. |

## Outras pastas

- [`agents/`](agents/): papéis de revisão independente (diretor visual, revisor, testador, segurança, performance). Veja [quando usar cada um](docs/roteamento-de-agentes.md).
- [`checklists/antes-de-entregar.md`](checklists/antes-de-entregar.md): lista de verificação final de cada site.
- [`templates/AGENTS.md`](templates/AGENTS.md): modelo para copiar em cada novo projeto.
- [`docs/referencias/`](docs/referencias/): estudos e catálogos, incluindo [ferramentas de animação e vídeo](docs/referencias/catalogo-animacao-e-video.md) e [skills de terceiros que estudo](docs/referencias/skills-de-terceiros.md).

## Status

Todas as skills estão em uso, mas ainda em evolução: cada uma só é marcada como validada depois de ser usada em um site real. Ferramentas de terceiros aparecem aqui apenas como link; nada é instalado por fazer parte desta lista.

## Licença

O conteúdo deste repositório (skills, agentes, modelos e checklists) está sob a [licença MIT](LICENSE): pode usar, copiar e adaptar, desde que mantenha o aviso de autoria. As ferramentas de terceiros citadas em `docs/referencias/` têm licenças próprias.
