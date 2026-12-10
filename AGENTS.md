# Freelancer Site System

## Objetivo

Este repositório guarda skills, papéis de revisão, modelos e checklists para construir sites freelancers. Ele não guarda código de sites de clientes.

## Regras

- Mantenha cada skill curta, focada e sem instruções duplicadas.
- Não adicione chaves, senhas, `.env` ou dados de clientes.
- Não transforme uma ideia em ferramenta ativa sem registrar o status no Notion.
- Não adicione ferramentas externas, proxies ou instalações globais sem aprovação explícita.
- Antes de mudar uma skill, teste a mudança em um site real ou registre o que ainda não foi validado.

## Estrutura

- `skills/`: instruções reutilizáveis.
- `agents/`: papéis chamados apenas para revisão independente.
- `templates/`: arquivos para copiar em novos sites.
- `checklists/`: verificações rápidas antes de concluir.
- `docs/`: roteamento de agentes, estudos e catálogos de referência.

## Repositório público

- É proibido colocar chave de API, token, senha ou qualquer segredo em qualquer pasta do repositório. Exceção só com aprovação explícita do Philip, pedida antes do commit.
- Antes de cada commit, confira que não há segredos, nomes ou dados de clientes, telefones, e-mails ou informações pessoais.
- Material de terceiros entra apenas como link em `docs/referencias/`, nunca como cópia ou ZIP.
- Não adicione binários grandes (instaladores, ZIPs, vídeos, ambientes Python).

## Verificação

Confira se toda skill tem `SKILL.md` com `name` e `description` no cabeçalho. Não alegue que uma skill foi instalada globalmente se ela só existe neste repositório.
