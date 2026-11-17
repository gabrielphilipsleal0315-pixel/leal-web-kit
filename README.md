# Freelancer Site System

Base reutilizável para criar sites freelancers com qualidade, sem instalar um pacote grande de uma vez.

## Conteúdo

- `skills/padrao-visual-freelancer`: direção visual e revisão contra aparência genérica.
- `skills/teste-visual-de-sites`: checagem real em desktop e celular antes da entrega.
- `skills/contexto-do-projeto`: regras curtas por projeto para reduzir contexto perdido.
- `skills/performance-de-sites`: melhoria proporcional de velocidade, imagens e Core Web Vitals.
- `templates/AGENTS.md`: ponto de partida para cada site.
- `checklists/antes-de-entregar.md`: lista rápida de verificação final.
- `agents/`: papéis reutilizáveis para revisão, teste e segurança proporcional.
- `AGENTS.md`: regras deste próprio repositório.

## Como usar

1. Use `padrao-visual-freelancer` durante a construção visual.
2. Use `teste-visual-de-sites` antes de considerar qualquer site pronto.
3. Copie `templates/AGENTS.md` para cada novo projeto e preencha apenas fatos confirmados.
4. Use um agente de `agents/` somente quando a revisão for independente e justificar o custo extra.

Para um site lento, use `performance-de-sites` depois de ter uma medição real. O Web Quality Gate e o Lighthouse Skill Pack são opções por projeto; não fazem parte da instalação global deste repositório.

As três skills foram instaladas localmente no Codex como versão de teste. Elas devem ser usadas em um site real antes de serem marcadas como validadas.
