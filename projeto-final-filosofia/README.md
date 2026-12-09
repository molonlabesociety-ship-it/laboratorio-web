# Desafio final — Filosofia: A arte de perguntar

> [!info] Objetivo
> Consolidar os fundamentos de CSS sobre um HTML de autoria do estudante, corrigindo os problemas recorrentes do Portfólio. Não há necessidade de reproduzir exatamente a referência nem de realizar uma segunda versão.

## 1. Estrutura e arquivos

O HTML original foi reduzido de oito para seis seções: introdução, Sócrates, Platão, Aristóteles, estoicismo e perguntas para reflexão. Foram retiradas a linha do tempo (com glossário) e a filosofia hoje. O texto das seções mantidas foi preservado; foram corrigidas a marcação de *Meditações*, a âncora incorreta da introdução e a padronização de IDs. O subtítulo do cabeçalho tornou-se um parágrafo; classes reutilizáveis foram adicionadas. Os campos do formulário foram agrupados em `.campo`, retirando as quebras `<br>` e o separador final. Foi acrescentado um link de retorno no rodapé. O botão é demonstrativo (`type="button"`), não envia nem armazena respostas. Não foi realizada revisão historiográfica.

```text
projeto-final-filosofia/
├── index.html
├── README.md
├── referencia.png
├── css/
│   └── style.css
└── imagens/
    ├── padrao.svg
    └── seis arquivos JPG com os nomes originais
```

**Imagens:** o anexo continha apenas o HTML, sem os arquivos JPG. Não foi possível transferir as fotografias externas. Os seis JPG incluídos são marcadores gráficos locais, claramente identificados, e não reproduções das obras ou dos bustos. Substitua-os pelos arquivos que você possui, mantendo os mesmos nomes e extensões. Após substituir todas as imagens, remova o parágrafo `.aviso-imagens` do cabeçalho. Os textos alternativos e legendas originais descrevem as imagens pretendidas, não os marcadores. Verifique créditos, licenças e eventuais atribuições antes de publicar. As fontes de três imagens cujos nomes correspondem aos originais podem ser consultadas no Wikimedia Commons:

- [Sócrates, Platão e Aristóteles — S. Perquin](https://commons.wikimedia.org/wiki/File:Socrates,_Plato_and_Aristotle.jpg)
- [Busto de Platão — Marie-Lan Nguyen](https://commons.wikimedia.org/wiki/File:Plato_Silanion_Musei_Capitolini_MC1377.jpg)
- [Busto de Zenão — Paolo Monti](https://commons.wikimedia.org/wiki/File:Paolo_Monti_-_Servizio_fotografico_(Napoli,_1969)_-_BEIC_6353768.jpg)
- [A Escola de Atenas — possível alternativa](https://commons.wikimedia.org/wiki/File:Raphael_School_of_Athens.jpg)

O SVG decorativo é um recurso local criado para este exercício. Nenhuma solução CSS acompanha o pacote.

## 2. Identidade visual

Estética de livro clássico: papel, café e bronze. A referência é uma proposta, não uma imposição.

| Finalidade | Cor |
|---|---|
| Fundo geral | `#F4EFE5` |
| Cabeçalho e rodapé | `#30251F` |
| Seções | `#FFFCF6` |
| Texto principal | `#302A24` |
| Texto secundário | `#695C4D` |
| Detalhes e borda de destaque | `#8B6235` |
| Botão e hover | `#754923` |
| Bordas | `#D6C5AB` |
| Texto e foco sobre fundo escuro | `#FFF9EC` |
| Campos | `#FFFDF8` |
| Borda dos campos | `#A99A83` |

Fontes: Georgia / Times New Roman / serif nos títulos; Arial / Helvetica / sans-serif no restante. Não são necessárias fontes externas. Os campos e botão devem acompanhar a tipografia da página.

| Elemento | Referência |
|---|---|
| h1 | 2.8rem |
| h2 das seções | 1.8rem |
| Slogan | 1.15rem |
| Texto | 1rem |
| Legendas | 0.85rem |
| Altura de linha | 1.7 |
| Largura máxima do main | 820px |
| Padding do cabeçalho e rodapé | 2rem 1rem |
| Padding do main | 2rem 1rem |
| Padding das seções | 1.5rem |
| Distância entre seções | 1.5rem |
| Borda comum / lateral | 1px / 4px |
| Arredondamento das seções | 8px |
| Imagem do cabeçalho | até 480px, altura proporcional |
| Imagens internas | até 320px, altura proporcional |
| Padrão de fundo | 96px × 96px |
| Linha decorativa | 60px × 3px |
| Distância entre campos | 1rem |
| Altura mínima dos campos | 85px |
| Padding dos campos | 0.75rem |
| Padding do botão | 0.7rem 1rem |

## 3. Requisitos da implementação

1. Estabelecer configurações globais e centralizar o conteúdo. Organizar o CSS em seções comentadas.
2. Aplicar a imagem de fundo local ao cabeçalho. Formatar a navegação como lista horizontal com quebra natural. Manter a lista de perguntas da introdução com seus marcadores.
3. Criar uma regra base para todas as seções e uma variação apenas visual para `.destaque`. Os cartões devem manter alinhamento e espaçamento quando a classe for movida. Controlar a distância exclusivamente entre seções consecutivas com o combinador `+`.
4. Formatar todos os títulos de seção por uma regra compartilhada. Criar uma linha decorativa com pseudoelemento. Preservar os IDs para navegação e acessibilidade.
5. Formatar figuras, imagens e legendas com regras reutilizáveis. As imagens devem permanecer dentro do contêiner e manter sua proporção. Não impor altura fixa às fotografias.
6. Trabalhar o formulário: rótulos acima dos campos, campos com largura disponível, espaçamento compartilhado entre `.campo` consecutivos, tipografia e bordas consistentes. Botão com preenchimento e margem vertical efetiva. Não implementar envio.
7. Criar hover e focus-visible em todos os links e no botão; criar foco perceptível nos textareas. Não retirar o foco nativo sem substituição adequada. Usar contraste claro sobre fundo escuro e escuro sobre fundo claro. O contraste do indicador com as cores adjacentes deve ser de pelo menos 3:1 como referência.
8. Formatar rodapé e link de retorno, evitando repetir propriedades comuns quando houver responsabilidade compartilhada. Verificar o comportamento do display e das margens em todos os links que pareçam botões.

## 4. Restrições

HTML5 e CSS3 já estudados. Não utilizar Flexbox, Grid, Media Queries, JavaScript, frameworks ou posicionamento absoluto para resolver o layout. As propriedades específicas de formulário (como altura mínima) podem ser consultadas se necessário; não há exigência de estilização avançada. O objetivo é autonomia, não quantidade de propriedades.

## 5. Checklist antes de entregar

- [ ] Os sete links internos chegam aos destinos corretos.
- [ ] Navegação e botão apresentam hover perceptível.
- [ ] Tab percorre links, cinco campos e botão com foco visível.
- [ ] O foco sobre fundo escuro é claro e sobre fundo claro é escuro.
- [ ] A margem vertical do link do rodapé e do botão funciona.
- [ ] A transferência temporária de `.destaque` preserva alinhamento e distâncias.
- [ ] A duplicação temporária de uma seção com novos IDs mantém o estilo e a separação; restaurar depois.
- [ ] As imagens não ultrapassam o contêiner em 375px, nem ficam deformadas.
- [ ] Não há seletores por ID repetindo a mesma função visual dos títulos.
- [ ] Não há declarações duplicadas, ponto e vírgula extra ou comentários desatualizados.

## 6. Avaliação

| Critério | Pontos |
|---|---:|
| Seletores e reutilização | 30 |
| Modelo de caixa e espaçamentos | 25 |
| Organização, validade e legibilidade | 20 |
| Coerência visual | 15 |
| Interações e funcionamento | 10 |
| Total | 100 |

Os mesmos pesos dos projetos anteriores serão usados. Ausência de um requisito explícito será considerada na avaliação, ainda que o resultado visual funcione. A autonomia será discutida qualitativamente; a substituição das imagens temporárias não será penalizada se você não tiver os originais.

## 7. Entrega e encerramento

Envie o CSS e uma captura da página. Se alterar o HTML, envie também sua versão. Informe os testes que você realizou. A revisão terá como foco os erros do Portfólio: display, irmãos adjacentes, reutilização, contraste do foco, estados de interação e revisão final. Depois, retome o curso.

## 8. Verificações do material entregue

Foram conferidos seis blocos de seção, 18 IDs únicos, sete links internos, correspondência entre labels e textareas e existência dos seis arquivos de imagem temporários. A referência foi renderizada em Chromium com CSS e recursos incorporados temporariamente, pois o acesso HTTP local foi bloqueado no ambiente. A referência não apresentou rolagem horizontal em 1200, 375 e 320px. Não é uma auditoria completa de acessibilidade, nem uma confirmação do carregamento dos arquivos na sua máquina.
