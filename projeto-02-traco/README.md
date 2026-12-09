# Projeto 02 — Traço | Vitrine de papelaria

**Nível:** básico, com uma pequena progressão em relação à Livraria Entrelinhas.
**Tecnologias:** HTML5 e CSS3.
**Tempo sugerido de prática:** 60 a 90 minutos, sem obrigação de terminar nesse prazo.

## 1. Missão

Formate uma vitrine fictícia de papelaria com três cartões de produtos, um cabeçalho, navegação e rodapé. O HTML está pronto e o CSS está em branco. Desenvolva sua própria interpretação visual a partir das referências abaixo. Não há necessidade de reproduzir medidas exatamente.

Os produtos devem aparecer em uma coluna, um abaixo do outro. Não implemente funcionalidades de compra: os links de consulta levam ao rodapé, apenas para praticar a formatação de links.

## 2. Arquivos

```text
projeto-02-traco/
├── index.html
├── README.md
└── css/
    └── style.css
```

Abra a pasta no VS Code e o `index.html` no navegador (por exemplo, usando Live Server). Trabalhe em `css/style.css`. Não é preciso modificar o HTML nem instalar dependências.

## 3. Identidade visual sugerida

Estilo: papelaria contemporânea, leve, minimalista, com tons verdes e neutros.

| Aplicação | Cor |
|---|---|
| Fundo geral | `#F4F6F2` |
| Cartões | `#FFFFFF` |
| Cabeçalho e rodapé | `#243D35` |
| Texto sobre fundo escuro | `#FFFFFF` |
| Texto principal | `#26332E` |
| Texto secundário | `#52635A` |
| Destaque, preço e links dos cartões | `#35634F` |
| Hover dos links dos cartões | `#243D35` |
| Bordas | `#D3DDD5` |
| Fundo da etiqueta | `#E4EFE6` |
| Disponível | `#28613D` |
| Esgotado | `#9B3939` |

**Fontes sugeridas:** Arial, Helvetica, sans-serif para os textos; Georgia, 'Times New Roman', serif para os títulos. Ambas possuem alternativas locais, sem necessidade de download.

## 4. Medidas de referência

| Elemento | Referência |
|---|---|
| Texto geral | 1rem; altura de linha 1.6 |
| Título principal | 2.75rem |
| Título do catálogo | 1.75rem |
| Títulos dos produtos | 1.4rem |
| Preço atual | 1.25rem, negrito |
| Preço antigo, disponibilidade e etiqueta | 0.875rem |
| Cabeçalho | padding vertical 2rem, horizontal 1rem |
| Navegação | espaço superior 1rem; links com padding de 0.5rem 0.75rem |
| Conteúdo | max-width 720px; padding 2rem 1rem; centralizado |
| Cartões | padding 1.25rem; borda 1px; raio 8px |
| Distância entre cartões | 1rem |
| Destaque | borda esquerda de 4px |
| Rodapé | padding 1.5rem 1rem; texto centralizado |

## 5. Requisitos de implementação

### Etapa 1 — Base e estrutura

- [ ] Configure o modelo de caixa global, as fontes, as cores e a altura de linha do `body`.
- [ ] Formate o cabeçalho e o rodapé; centralize o conteúdo principal com largura máxima.
- [ ] Formate a navegação, usando seletores restritos ao seu contexto.

### Etapa 2 — Cartões e reutilização

- [ ] Crie a formatação comum em `.produto`. Não repita as regras para cada cartão.
- [ ] Personalize o primeiro cartão por meio de um seletor que exija as duas classes `produto` e `destaque` no mesmo elemento.
- [ ] Formate os títulos dos cartões utilizando um seletor de filho direto.
- [ ] Aplique a distância entre cartões consecutivos por meio do combinador de irmão adjacente. Controle o espaço anterior ao primeiro cartão separadamente, se necessário.
- [ ] Formate a etiqueta e os preços. O elemento `del` do HTML já fornece o risco do preço anterior; não é necessário simulá-lo.
- [ ] Crie uma regra base para `.disponibilidade` e outra que modifique somente o estado `indisponivel`. Observe que são duas classes no mesmo elemento.

### Etapa 3 — Interações e acabamento

- [ ] Formate os links de consulta com preenchimento e arredondamento já no estado normal; use `:hover` para alterar as cores.
- [ ] Não aplique indiscriminadamente estilos a todos os links da página. Mantenha o foco nativo do teclado.
- [ ] Organize a folha de estilos em seções e verifique se há declarações inválidas ou repetidas.

### Desafio opcional (apenas se estiver confortável)

Crie uma pequena linha decorativa abaixo do título do catálogo usando `::after`. Ela pode ter aproximadamente 40px de largura, 3px de altura e a cor de destaque. Se necessário, revise `content` e a diferença entre elementos inline e block. Não adicione texto significativo por meio desse pseudoelemento.

## 6. Restrições

- Utilize somente HTML e CSS com os fundamentos já estudados. Não use Flexbox, Grid, JavaScript, frameworks ou media queries.
- Não há exigência de imagens nem de fontes externas neste exercício.
- As escolhas visuais são livres; preserve a legibilidade e os estados distintos dos produtos.

## 7. Antes de entregar

Abra o projeto no navegador, confira a navegação, passe o mouse sobre os links, navegue com Tab e diminua a largura da janela para verificar se aparece rolagem horizontal indesejada. No DevTools, inspecione pelo menos um cartão e o estado esgotado.

Perguntas de revisão:

1. Por que o seletor da classe base é diferente do seletor de duas classes no mesmo elemento?
2. Por que o primeiro cartão não recebe a regra de irmão adjacente?
3. Por que `padding` no link é diferente de `margin`?

Envie o `style.css` e, se possível, uma captura de tela da página. Se alterar o HTML, envie-o também. Não é preciso responder às perguntas por escrito; elas servem para orientar sua reflexão.

## 8. Critérios de avaliação (100 pontos)

| Critério | Pontos |
|---|---:|
| Seletores e reutilização | 30 |
| Modelo de caixa e espaçamentos | 25 |
| Organização, validade e legibilidade | 20 |
| Coerência visual | 15 |
| Interações e funcionamento | 10 |

O desafio opcional não é necessário para alcançar a nota máxima. Não haverá penalização por decisões estéticas diferentes das sugestões, desde que a página permaneça legível e coerente.
