# Catálogo de animação e vídeo — pesquisa e triagem

Atualizado em 05/12/2026. Inventário e leitura de documentação, não teste de execução nem auditoria de segurança. Os 17 ZIPs originais estão na pasta Downloads do Gabriel; este catálogo guarda referências, não cópias dos arquivos. Openverse é o item 18 e é um serviço, sem ZIP nessa coleção. As versões nos links podem mudar. Não instalar, executar código de terceiros, conectar contas ou comprar serviços apenas por constarem aqui.

## O que já temos

- `padrao-visual-freelancer`: movimento útil e adequado ao negócio, cuidado com celular e movimento reduzido; cobre diretrizes gerais, não a profundidade específica da Motion Design.
- `design-taste-frontend` e `designer-de-interfaces`: direção visual e acabamento; há sobreposição parcial com orientações gerais de design.
- `teste-visual-de-sites`: verifica movimento, navegação, celular e preferência de movimento reduzido; não é conversor de animações.
- `performance-de-sites`: investigação de desempenho após evidência real; complementar a efeitos pesados.
- FFmpeg e ffprobe foram localizados pelo sistema em uma instalação WinGet. O ZIP `FFmpeg-master.zip` é código-fonte, não é necessário reinstalar por causa dele. Isso confirma que os executáveis foram localizados, não valida versão ou todos os codecs.
- Nenhuma das skills com nomes correspondentes a Motion Design, Reanimate, Remotion, Cinetic, Motionmaxxing, Blender, Huashu ou Anidoodle apareceu na lista de pastas `C:\Users\gabri\.codex\skills` consultada. Isso não prova ausência de cópias em outros projetos ou ferramentas acessíveis por plugins.

## Prioridades por objetivo

### Sites e interfaces

1. **[Motion Design Skill](https://github.com/LottieFiles/motion-design-skill)** — ZIP `motion-design-skill-main.zip`; skill de princípios de tempo, ritmo, easing e coreografia para botões, cartões e rolagem. Codex é mencionado pelo autor; MIT no ZIP. Complementa as skills visuais que já temos. **Prioridade: primeira candidata para avaliação prática isolada, com autorização para instalar.** Não garante design bom nem cria automaticamente uma animação.
2. **[Reanimate](https://github.com/NiazMorshed2007/reanimate)** — `reanimate-main.zip`; skill para medir, recriar e comparar movimentos de vídeo ou site. MIT no ZIP; Bun e ferramentas de captura são necessários. O README diz que Windows não foi testado e somente Claude Code foi testado; compatibilidade no Codex/Windows não foi comprovada. Downloads adicionais na primeira execução podem ocorrer. **Prioridade: candidata condicional para referência dos cursores, depois de avaliar requisitos e direitos sobre material.**
3. **[React Postprocessing](https://github.com/pmndrs/react-postprocessing)** — `react-postprocessing-master.zip`; biblioteca de efeitos para cenas React Three Fiber/3D, não skill. Exige stack React/Three; efeitos podem prejudicar desempenho móvel. **Somente se houver cena 3D necessária.**
4. **[three.quarks](https://github.com/Alchemist0823/three.quarks)** — `three.quarks-master.zip`; biblioteca de partículas para Three.js; exige programação e teste de desempenho. **Futuro: efeitos de jogos/3D, não necessário em site local comum.**
5. **[Tweakpane](https://github.com/cocopon/tweakpane)** — `tweakpane-main.zip`; biblioteca de controles para ajustar parâmetros de uma animação existente, não cria animação sozinha. MIT indicado no README. **Usar por projeto se houver muitos ajustes de efeito.**

### Vídeos de produtos e motion design

6. **[Remotion Agent Skills](https://github.com/remotion-dev/skills)** — `skills-main (2).zip`; pacote de skills para criar, pré-visualizar e renderizar vídeos com Remotion. O README cita Codex. O ZIP consultado não apresentou um arquivo LICENSE na raiz: verificar licença específica das skills antes de redistribuir. A licença do próprio Remotion é separada; consulte [condições oficiais](https://www.remotion.dev/docs/license/faq). **Candidata base para vídeo quando houver projeto real.**
7. **[Cinetic](https://github.com/Leonxlnx/cinetic)** — `cinetic-main.zip`; skill de direção de vídeos de produto usando Remotion; o ZIP inclui MIT. Complementa as orientações técnicas do Remotion com narrativa e acabamento, mas depende da infraestrutura de vídeo e pode sobrepor Motionmaxxing. **Avaliar junto com Remotion em um vídeo curto.**
8. **[Motionmaxxing](https://github.com/Tejashmakwana/motionmaxxing)** — `motionmaxxing-main.zip`; skill para direção e acabamento de motion graphics. Apache-2.0 indicado; Node, Python, Chrome e FFmpeg são requisitos descritos; provedores opcionais podem custar. **Alternativa para comparar com Cinetic, não instalar as duas por padrão.**
9. **[MG Styles 15](https://github.com/Vincentwei1021/mg-styles-15)** — `mg-styles-15-main.zip`; 15 curtas, prompts e código para estudo de estilos, não uma skill única. MIT no ZIP, mas verificar licenças de fontes e mídias individuais. O ZIP mede cerca de 555 MB. **Usar como galeria/referência, não instalar como pacote.**
10. **[Huashu Art Motion](https://github.com/alchaincyf/huashu-art-motion)** — `huashu-art-motion-main.zip`; skill com estilos de arte e vídeos por código; documentação da skill principalmente em chinês e guia em inglês. MIT para código segundo documentação, com exceções para personagens, fontes e outros ativos. **Candidata para projetos artísticos/narrativos, comparar com Anidoodle.**
11. **[Anidoodle](https://github.com/alexgreensh/anidoodle)** — `anidoodle-main.zip`; skill e recursos para ilustração e animação com aparência desenhada, inclusive arte web. O README cita Codex e licença Apache-2.0. Recursos de áudio opcionais podem requerer downloads grandes. **Candidata para ilustração/histórias, não prioridade para site comercial típico.**
12. **[Blender Skills](https://github.com/EL4CTEO/blender-skills)** — `blender-skills-main.zip`; conjunto de skills de modelagem, animação e renderização 3D; o autor cita Codex e Windows. Depende de Blender/configuração; pacote amplo. **Somente se houver demanda 3D; escolher skills necessárias, não instalar o pacote inteiro por padrão.**
13. **[Manim Community](https://github.com/ManimCommunity/manim)** — `manim-main.zip`; biblioteca Python para animações matemáticas e explicativas. MIT conforme README; é código, não agente de IA. **Futuro: explicações, gráficos ou aulas.**
14. **[EffectCraft](https://github.com/storytold/effectcraft)** — `effectcraft-main.zip`; projeto de editor/compositor de motion graphics em Rust. Projeto jovem, Windows exige validação; há avisos de limitações por plataforma e licenças em arquivos específicos. **Alternativa futura de editor visual; não confundir ZIP de código-fonte com aplicativo instalado.**

### Áudio, legendas e recursos

15. **[FFmpeg](https://github.com/FFmpeg/FFmpeg)** — `FFmpeg-master.zip`; ferramenta de processamento e exportação de áudio/vídeo, não gerador de animação. Já há executáveis localizados; licença LGPL/GPL depende da configuração e componentes. **Usar instalação existente quando necessário.**
16. **[WhisperX](https://github.com/m-bain/whisperX)** — `whisperX-main.zip`; transcrição, alinhamento de palavras e opção de identificação de falantes. Modelos e requisitos variam; GPU pode acelerar; alguns recursos de diarização podem exigir autorização/modelos externos. Tem sobreposição funcional com ferramentas de transcrição já usadas em revisões anteriores, mas não foi verificado se WhisperX está instalado. **Avaliar se necessário; conferir nomes e tempos manualmente.**
17. **[librosa](https://github.com/librosa/librosa)** — `librosa-main.zip`; biblioteca Python para analisar áudio e ritmo; não sincroniza vídeo automaticamente. **Futuro: criar sincronização com música mediante projeto específico.**
18. **[Openverse](https://openverse.org/)** — buscador e API para imagens e áudio; não há ZIP enviado. **Consulta eventual**, verificando autoria, licença comercial e crédito de cada arquivo na fonte; preferir conteúdo real autorizado de clientes.

## Verificação antes de qualquer adoção

- ZIP presente não significa instalado, testado, seguro ou compatível com o Windows/Codex.
- Antes de instalar, examinar os arquivos da skill, scripts e dependências específicos, permissões, licença e custos. Pedir autorização para instalação e downloads.
- Não aplicar código ou copiar imagens, música, personagens, marcas e demonstrações sem verificar seus direitos individuais.
- Para web: testar desktop e celular, desempenho e `prefers-reduced-motion`. Para vídeo: validar uma amostra curta e revisar o resultado antes de renderizar um projeto longo.
- Para evitar duplicações: começar com uma skill de movimento para sites; para vídeo, começar pela base Remotion e comparar um complemento de direção somente quando o projeto pedir.

## Fontes e limites

Foram inspecionados os inventários e trechos de README/licença dos ZIPs e os nomes das skills locais. Não foi feita auditoria linha a linha, varredura antimalware, instalação, execução, teste real em Codex/Windows ou análise completa de licenças de todas as dependências. Use os links de cada item para consultar a versão atual.
