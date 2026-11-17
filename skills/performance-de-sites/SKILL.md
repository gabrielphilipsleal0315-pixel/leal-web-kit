---
name: performance-de-sites
description: Melhora a velocidade e a estabilidade de sites após uma medição real, preservando conteúdo, acessibilidade e funcionamento. Use quando um site estiver lento, pesado ou com métricas Lighthouse ruins; não use para otimização por palpite antes de existir um site executável.
---

# Performance de sites

## Objetivo

Corrigir o que realmente prejudica carregamento, estabilidade visual e resposta do site, sem sacrificar conteúdo útil, acessibilidade ou funções do cliente só para aumentar uma nota.

## Antes de alterar

Tenha uma evidência real: Lighthouse, Web Quality Gate, navegador, relatório de hospedagem ou reprodução visível. Registre ambiente, página testada e a métrica ou comportamento ruim.

Não trate uma simulação como prova de experiência em todos os celulares. Ela serve para encontrar regressões e orientar correções.

## Ordem de correção

1. **Imagem principal e LCP:** comprima, redimensione e use formato adequado; não deixe a imagem principal carregar com lazy loading.
2. **Mudança de layout e CLS:** defina largura/altura ou proporção para imagens, vídeos, logos e blocos que chegam depois.
3. **Peso total:** remova imagens sem uso, pesos de fonte e scripts que não servem à página.
4. **JavaScript e interação:** adie scripts não essenciais; não adie código necessário para menu, formulário ou ação principal.
5. **CSS e fontes:** evite CSS duplicado, carregue apenas fontes/pesos necessários e preserve leitura enquanto a fonte carrega.
6. **SEO e acessibilidade:** confira que título, descrição, idioma, links, contraste e texto alternativo continuam corretos.
7. **Movimento e mídia:** depois de medir, reduza vídeos automáticos, animações baseadas em scroll e bibliotecas pesadas que não ajudam a entender ou usar a página. Prefira transformações CSS e respeite a preferência de movimento reduzido; não remova uma interação importante sem substituí-la.

## Ferramentas opcionais

- Web Quality Gate: usar no repositório de um site construído para verificar links, peso, imagens, SEO e acessibilidade após o build.
- Lighthouse: usar para obter uma linha de base e comparar a mesma página depois da correção.

Não instale dependências, hooks de GitHub, scripts de push ou ferramentas de terceiros sem autorização para aquele projeto.

## Resultado

Relate a medição inicial, as correções aplicadas, a medição posterior e o que continuou sem confirmação. Se não houver medição confiável, faça somente recomendações e não afirme ganho de desempenho.
