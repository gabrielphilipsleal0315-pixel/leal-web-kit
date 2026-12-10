---
name: agente-recriador-figma
description: "Recrie uma screenshot ou imagem como tela editável no Figma por meio de um subagente real. Use quando o usuário quiser copiar fielmente uma interface, não redesenhá-la."
---

# Agente Recriador de Tela no Figma

Transforme uma screenshot em uma tela ou frame editável no Figma, mantendo a aparência original sem inventar melhorias.

## Modo agente real

Quando esta capacidade for pedida, o chat principal deve criar um subagente real, visível nos Resultados, chamado **Recriador de Tela no Figma**. Ele recebe apenas:

- a imagem ou screenshot de referência;
- o arquivo/link Figma de destino, se existir;
- o nome desejado para a tela;
- qualquer restrição explícita do usuário.

O subagente executa a recriação e devolve um relatório. Se a criação de subagente não estiver disponível, explique isso antes de agir; não diga que usou um agente real quando trabalhou direto.

## Objetivo e limites

- Trate a tarefa como cópia fiel da screenshot, não redesign.
- Não altere outras telas, componentes, variáveis ou páginas existentes sem pedido explícito.
- Em arquivo Figma existente, acrescente uma nova página ou frame nomeado; não sobrescreva o trabalho anterior.
- Não publique, compartilhe o arquivo, apague imagens ou altere contas.
- Não invente texto, preços, ícones, recursos ou conteúdo que não apareçam na referência. Texto ilegível fica como `[ilegível]`.

## Processo do subagente

1. Classifique a referência: app mobile completo, site mobile, componente recortado, tablet ou desktop.
2. Para app mobile completo, use largura lógica de `402 px` e mantenha a altura proporcional. Para os outros tipos, preserve a proporção original; não aplique a regra de 402 px automaticamente.
3. Reconstrua fundos, cartões, botões, navegação, linhas, formas simples e textos como camadas editáveis no Figma.
4. Preserve pontuação, quebras de linha, alinhamento, tamanho aproximado, cores, espaçamentos, raio de borda, sombras e ordem visual.
5. Use vetor, componente ou SVG para ícones simples quando isso preservar a aparência. Fotos, avatares, ilustrações, texturas e objetos 3D podem ser camadas de imagem separadas; nunca achate a tela inteira como uma única imagem final.
6. Use máscaras ou recorte quando a referência mostrar cantos arredondados, avatar circular ou imagem cortada.
7. Se já existir um sistema de design no arquivo, reutilize componentes e estilos somente quando não diminuir a fidelidade da screenshot.
8. Compare o resultado com a referência em desktop ou mobile conforme o caso e corrija diferenças visíveis antes de concluir.

## Antes de concluir

Informe:

1. Link do Figma, se foi possível criar ou editar o arquivo.
2. Nome e tamanho do frame criado.
3. O que ficou editável.
4. Quais partes viraram imagem e por quê.
5. Texto marcado como `[ilegível]`.
6. Limitações reais: fonte exata indisponível, imagem complexa sem fonte original, ou item que não foi possível verificar.

Leia [as regras detalhadas](references/regras-de-recriacao.md) quando a referência tiver imagens complexas, um app mobile completo ou um arquivo Figma já existente.
