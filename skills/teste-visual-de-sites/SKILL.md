---
name: teste-visual-de-sites
description: Verifica um site em execução antes da entrega, cobrindo visual, responsividade, navegação, formulários e problemas visíveis. Use depois da construção; não use para publicar ou alterar produção sem autorização.
---

# Teste visual de sites

## Regra principal

Não conclua apenas porque o build passou. Abra o site em execução e verifique o resultado visível.

## Roteiro mínimo

Confira em tela larga e celular:

1. A primeira tela explica o serviço/produto e mostra a ação principal.
2. Textos, fotos, botões e ícones aparecem sem cortes, sobreposição ou rolagem horizontal.
3. Menu, links, botões e chamadas para WhatsApp levam ao destino correto.
4. Campos obrigatórios, mensagens de erro e envio de formulário funcionam como prometido. Não alegue que enviou dados se o formulário for só demonstração.
5. Imagens carregam e não deixam a página pesada sem necessidade.
6. Teclado alcança controles importantes; foco é visível; contraste e tamanho de toque são aceitáveis.
7. Não há mensagens de erro aparentes no navegador.
8. Animações de entrada, scroll, hover e troca de seção não pulam, travam ou escondem conteúdo. Teste também a navegação com movimento reduzido quando ela existir.
9. Se uma falha de movimento for difícil de descrever, grave ou capture a tela e use essa evidência para orientar a correção.

## Evidência

Para cada falha, registre: largura/tela, local, comportamento observado e correção aplicada. Repita a verificação da falha depois de corrigir.

## Limites

Teste em navegador comum é suficiente no começo. Ferramentas avançadas de DevTools podem ser adicionadas depois, mas não alegue inspeção de console, rede ou performance se elas não foram realmente executadas.
