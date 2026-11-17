# Quando usar agentes

O agente principal coordena o trabalho normal. Não existe um orquestrador separado neste sistema.

Use um agente especializado somente quando a análise for independente e puder acontecer sem alterar o mesmo arquivo ao mesmo tempo.

| Situação | Papel indicado | Precisa de subagente? |
| --- | --- | --- |
| Construir ou ajustar visual | Agente principal + skills de design | Não |
| Escolher ou revisar direção visual | Diretor visual de sites | Talvez |
| Conferir o resultado no navegador | Agente principal ou testador | Normalmente não |
| Revisar mudança grande antes de entregar | Revisor de site | Talvez |
| Site com login, dados, API ou pagamento | Revisor básico de segurança | Sim, se houver risco real |
| Site lento após estar funcional | Especialista em performance | Talvez |

Não crie subagentes para repassar mensagens, escolher uma skill simples ou repetir a mesma análise. Isso aumenta custo e contexto sem melhorar o resultado.
