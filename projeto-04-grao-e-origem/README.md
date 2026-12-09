# Projeto 04 — Grão & Origem | Cafeteria Artesanal

> Nível básico — consolidação de HTML e CSS. Prática sugerida: 60 a 90 minutos.

## 1. Contexto e objetivo

A Grão & Origem é uma cafeteria fictícia. O HTML está pronto e sua tarefa é desenvolver a apresentação visual. Neste projeto, o cardápio é uma lista de itens dentro de dois grupos, não uma coleção de cartões individuais. O foco é consolidar `display`, imagens de fundo, reutilização, seletores combinados e separação de responsabilidades. Todos os preços, horários e dados do estabelecimento são fictícios.

## 2. Arquivos

```text
projeto-04-grao-e-origem/
├── index.html
├── README.md
├── css/
│   └── style.css
└── img/
    └── graos.svg
```

Extraia o ZIP, abra a pasta no VS Code e execute o Live Server. O CSS contém apenas um comentário inicial. O SVG local é um padrão transparente de grãos de café, pronto para uso. Não há dependências externas. A referência visual é fornecida separadamente, sem código de solução.

## 3. Identidade visual sugerida

Estética acolhedora, tons de café, creme e caramelo. Use uma coluna central e preserve a liberdade criativa. A referência não precisa ser reproduzida pixel a pixel.

| Aplicação | Cor |
|---|---|
| Fundo geral | `#F6F0E7` |
| Cabeçalho e rodapé | `#35251E` |
| Superfícies do cardápio | `#FFFCF6` |
| Texto principal | `#342A24` |
| Texto secundário | `#695B50` |
| Links e destaque | `#8A5030` |
| Bordas | `#DDCDBA` |
| Etiqueta e área de visita | `#EFE0CC` |
| Texto sobre fundo escuro / foco | `#FFFCF6` |

Fontes: Georgia, Times New Roman, serif para títulos; Arial, Helvetica, sans-serif para os demais textos. Não use fontes externas neste exercício.

| Elemento | Medida sugerida |
|---|---|
| H1 | 3.5rem |
| H2 | 2rem |
| H3 | 1.4rem |
| Nome do item | 1.125rem, peso 700 |
| Preço | 1.125rem, peso 700 |
| Texto geral | 1rem, line-height 1.6 |
| Rótulo e etiqueta | 0.75rem a 0.8rem |
| Largura máxima do conteúdo | 800px |
| Padding do cabeçalho | 2.5rem 1rem |
| Padding do conteúdo | 2.5rem 1rem |
| Distância entre seções | 2rem |
| Padding dos grupos | 1.25rem |
| Distância entre grupos | 1.25rem |
| Distância entre itens irmãos | 0.75rem |
| Borda e arredondamento dos grupos | 1px e 8px |
| Linha decorativa | 60px × 3px |
| Padding do link de destaque | 0.6rem 1rem |
| Padding da área de visita | 1.25rem |

## 4. Roteiro de implementação

### 01 — Configurações globais
- [ ] Defina box model, margens globais, cores, fontes e altura de linha.
- [ ] Agrupe os títulos que compartilham a mesma fonte.

### 02 — Cabeçalho e imagem de fundo
- [ ] Aplique a cor de fundo escura e a imagem local `graos.svg`.
- [ ] Descubra o caminho relativo a partir do arquivo `css/style.css` até `img/graos.svg`.
- [ ] Faça o padrão se repetir; experimente o tamanho e a posição. O SVG tem 112 × 112 unidades e fundo transparente.
- [ ] Centralize os textos e formate a navegação com links em linha que aceitem espaçamento vertical.

### 03 — Apresentação
- [ ] Limite a largura e centralize o conteúdo principal.
- [ ] Formate o título e a descrição. Utilize uma linha curta com pseudoelemento no título do cardápio.
- [ ] Dê ao link de destaque aparência de botão, com padding, arredondamento e uma margem superior que funcione no fluxo.

### 04 — Cardápio
- [ ] Crie uma regra compartilhada para os dois grupos e outra para os quatro itens. Não crie cartões separados para cada produto.
- [ ] Formate os títulos dos grupos com uma única regra contextual (filho direto).
- [ ] Mantenha o nome, a etiqueta e o preço em linha quando houver espaço. Permita que quebrem naturalmente em telas estreitas; não é necessário alinhar preços à direita.
- [ ] Formate a etiqueta como uma caixa pequena, sem ocupar toda a largura da linha.
- [ ] Use uma classe combinada para destacar apenas o item especial (ex.: cor de fundo ou borda). A variação não deve controlar o espaçamento entre itens.
- [ ] Crie um espaço entre itens consecutivos com o combinador de irmão adjacente, usando margem superior no elemento selecionado. Use outra regra para o espaço entre grupos e para a distância anterior ao primeiro item.

### 05 — Área de visita e rodapé
- [ ] Diferencie a seção de visita por meio de fundo, borda ou arredondamento.
- [ ] Controle a distância dessa seção de modo independente do último item do cardápio.
- [ ] Centralize o rodapé e formate seu link contextualizado.

### 06 — Interações e revisão
- [ ] Aplique hover à navegação, ao link de destaque e ao link do rodapé.
- [ ] Preserve as dimensões dos links durante a interação. Defina padding e arredondamento no estado normal.
- [ ] Preserve o foco nativo ou defina um foco visível com contraste adequado. No fundo escuro, prefira um contorno claro.
- [ ] Agrupe regras quando tiverem a mesma responsabilidade; evite IDs para formatar elementos repetidos.
- [ ] Revise propriedades duplicadas, margens que não afetam o fluxo e declarações sobrescritas.

## 5. Três desafios centrais

1. **Display:** o link de destaque precisa aceitar margem vertical e padding sem ocupar toda a largura do contêiner. A etiqueta deve se comportar como uma caixa pequena em linha. Escolha o valor de `display` adequado e saiba explicar sua escolha.
2. **Irmãos adjacentes:** determine quais elementos são selecionados pelo combinador `+` e aplique o espaçamento antes dos itens seguintes. O primeiro item deve continuar bem posicionado mesmo se o destaque mudar de lugar.
3. **Imagem de fundo:** utilize a imagem local como padrão repetido sobre uma cor de fundo. Se não aparecer, confira o caminho relativo, o nome e a extensão do arquivo. Compare `repeat` com `no-repeat` no DevTools e volte à opção que fizer sentido.

## 6. Desafio opcional — teste de independência

No DevTools, transfira temporariamente a classe `especial` do primeiro para o segundo café. O destaque deve mudar de item sem alterar a distância entre os itens. Depois, restaure a classe. Navegue também com Tab e observe os indicadores de foco.

## 7. Restrições

- Utilize exclusivamente CSS, respeitando o HTML fornecido.
- Não utilize Flexbox, Grid, Media Queries, JavaScript ou frameworks.
- Não é necessário adicionar fotografias, ícones, fontes externas ou outras páginas.
- Não é necessário fazer alinhamento de preços em colunas, nem implementar vendas, mapa ou formulário.
- As escolhas estéticas são suas; preserve coerência e legibilidade.

## 8. Avaliação

| Critério | Pontos |
|---|---:|
| Seletores e reutilização | 30 |
| Modelo de caixa e espaçamentos | 25 |
| Organização, validade e legibilidade | 20 |
| Coerência visual | 15 |
| Interações e funcionamento | 10 |
| Total | 100 |

Mesmos pesos dos projetos 02 e 03. O desafio opcional não reduz a nota se não for realizado.

## 9. Entrega

Envie o `style.css` e uma captura de tela da página completa. Se tiver alterado o HTML, envie também a versão atualizada. A revisão terá diagnóstico técnico, exemplos pontuais, nota e documentação para o Obsidian. Não será exigida uma segunda versão.
