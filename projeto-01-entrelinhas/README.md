# Projeto 01 — Livraria Entrelinhas

> Nível 1 — Fixação dos fundamentos de CSS | Seções 8 e 9 do curso Fullstack JavaScript

## 1. Missão

Você recebeu o HTML de uma livraria fictícia de clássicos literários e filosóficos. Implemente a identidade visual em CSS externo, sem alterar a estrutura inicial para facilitar a estilização. O objetivo é produzir uma página editorial de uma coluna, com cabeçalho, navegação, três cartões de livros, seção institucional e rodapé.

**Entrega:** `css/style.css` preenchido e, preferencialmente, uma captura da página no navegador. Se alterar o HTML, envie também a versão modificada e explique a razão.

## 2. Arquivos e preparação

```text
projeto-01-entrelinhas/
├── README.md
├── index.html
├── css/
│   └── style.css
└── img/
    └── padrao.svg
```

1. Extraia o ZIP mantendo as pastas.
2. Abra a pasta inteira no VS Code e visualize `index.html` (Live Server ou navegador).
3. Escreva suas regras exclusivamente em `css/style.css`.
4. O SVG é um padrão geométrico transparente, criado para ser repetido como imagem de fundo. Ele não é uma imagem HTML.
5. A fonte Lora já está vinculada no HTML via Google Fonts. Você deverá aplicá-la no CSS. A conexão à internet é necessária para carregá-la; sem conexão, as fontes de reserva devem funcionar. Não há arquivos de fonte locais.

## 3. Identidade visual

Estilo editorial, sóbrio, quente e clássico. Utilize uma única coluna; os cartões devem aparecer um abaixo do outro. Não há necessidade de reproduzir uma imagem de referência: as especificações abaixo constituem o briefing visual.

### Paleta obrigatória

| Finalidade | Hexadecimal |
|---|---|
| Fundo geral | `#F5F1E8` |
| Fundo do cabeçalho e rodapé | `#30251F` |
| Fundo dos cartões | `#FFFCF6` |
| Texto principal | `#30251F` |
| Texto secundário | `#655B50` |
| Destaque, preço e títulos de livros | `#714C2D` |
| Borda padrão | `#D8CCBA` |
| Texto claro | `#FFFCF6` |
| Fundo de etiquetas | `#EDE3D1` |
| Borda de destaque e detalhe decorativo | `#A77B45` |
| Disponível | `#386044` |
| Esgotado | `#983E36` |
| Fundo da seção Sobre | `#EDE3D1` |

### Tipografia

| Elemento | Família | Tamanho | Peso / estilo |
|---|---|---|---|
| Texto geral | Arial, Helvetica, sans-serif | 1rem | 400 |
| H1 | Lora, Georgia, serif | 2.5rem | 700 |
| H2 | Lora, Georgia, serif | 1.75rem | 700 |
| H3 | Lora, Georgia, serif | 1.5rem | 600 |
| Rótulo do cabeçalho | Arial, Helvetica, sans-serif | 0.75rem | 700 |
| Slogan | Lora, Georgia, serif | 1rem | 400, itálico |
| Autor | Arial, Helvetica, sans-serif | 0.875rem | 400, itálico |
| Etiqueta | Arial, Helvetica, sans-serif | 0.75rem | 700 |
| Preço | Arial, Helvetica, sans-serif | 1.125rem | 700 |
| Disponibilidade | Arial, Helvetica, sans-serif | 0.875rem | 400 |
| Rodapé | Arial, Helvetica, sans-serif | 0.875rem | 400 |

Use 1.6 para a altura de linha geral e 1.25 para a altura de linha dos títulos. Os valores de referência pressupõem 1rem = 16px na configuração padrão do navegador; não force a fonte raiz a 16px.

## 4. Requisitos de implementação

### Etapa A — Estilos globais

- Utilize o seletor universal para estabelecer `box-sizing: border-box`; estenda-o aos pseudoelementos se necessário.
- Remova a margem padrão do `body` e configure fonte, cor de texto, fundo e altura de linha gerais. Permita que os descendentes herdem as propriedades apropriadas.
- Agrupe os três níveis de títulos para aplicar a família tipográfica comum e a altura de linha. Defina os tamanhos e pesos individualmente.
- Remova ou ajuste margens padrão de títulos e parágrafos quando necessário. Não é obrigatório zerar todos os elementos indiscriminadamente.

### Etapa B — Cabeçalho e navegação

| Elemento / atributo | Especificação |
|---|---|
| Cabeçalho | Largura natural da página, fundo escuro, texto claro, alinhamento central |
| Espaçamento interno | 2.5rem na vertical e 1rem na horizontal |
| Imagem de fundo | `../img/padrao.svg`, repetição nos dois eixos, tamanho natural (112 × 112px) |
| Rótulo | Letras maiúsculas, espaçamento de 0.18em entre letras, margem inferior de 0.5rem |
| H1 | Sem margem superior; 0.5rem abaixo |
| Slogan | Sem margem superior; 1.5rem abaixo |
| Links da navegação | Texto claro, sem sublinhado no repouso, padding de 0.5rem; margem horizontal de 0.25rem |
| Hover e foco dos links | Sublinhado visível; mantenha o indicador de foco do teclado |

Aplique a formatação dos links da navegação por um seletor descendente, para não alterar automaticamente os links do rodapé. Se precisar que padding e margin verticais influenciem o fluxo dos links, use `inline-block` (aplicação do comportamento de caixas).

### Etapa C — Área principal

- Largura de 90%, largura máxima de 760px e centralização horizontal por margens automáticas.
- Margem superior e inferior de 2rem.
- H2 do catálogo: cor principal e margem inferior de 0.5rem.
- Introdução: cor secundária; margem superior zero e inferior de 1.5rem.
- Adicione, usando `::after` no H2 do catálogo, um traço decorativo de 48px de largura e 3px de altura, na cor da borda de destaque, com 0.5rem de distância do texto. O traço não precisa de conteúdo textual.

### Etapa D — Cartões de livros

| Atributo | Especificação |
|---|---|
| Fundo | Fundo dos cartões |
| Borda | 1px, sólida, cor de borda padrão |
| Raio das bordas | 8px |
| Padding | 1.25rem em todos os lados |
| Espaço entre cartões | 1rem; não acrescente margem desnecessária antes do primeiro |
| Etiquetas | Fundo de etiquetas, texto na cor de destaque, padding de 0.25rem 0.5rem e raio de 4px |
| Distância etiqueta → título | 0.75rem |
| Título do livro | Cor de destaque, margem inferior de 0.25rem |
| Autor | Cor secundária, margem inferior de 0.75rem |
| Descrição | Cor principal, margem inferior de 1rem |
| Linha de preço | Borda superior de 1px sólida na cor padrão e padding superior de 0.75rem; sem margem inferior |
| Preço | Cor de destaque |
| Disponibilidade | Cor verde; margem esquerda de 0.75rem, sem largura ou altura fixas |
| Esgotado | Cor vermelha, mantendo o tamanho do texto e a margem |
| Livro em destaque | Borda esquerda de 4px na cor de destaque |
| Hover sobre o cartão | Mude somente a cor da borda padrão para a cor de destaque, sem alterar a espessura |

Requisitos de seletores:

- Use a classe `.livro` para as regras compartilhadas por todos os cartões.
- Use um seletor de filho direto para formatar os H3 dos cartões (eles são filhos diretos de `article.livro`).
- Use um seletor de irmão adjacente para estabelecer o espaço entre cartões consecutivos.
- Use o ID `livro-destaque` apenas para o tratamento particular do primeiro cartão. Evite repetir todas as regras compartilhadas.
- O estado esgotado deve complementar ou sobrescrever a regra de disponibilidade, sem afetar o preço.
- As etiquetas podem ser `inline-block` para respeitar o espaçamento interno e vertical. Preço e disponibilidade devem permanecer na mesma linha quando houver espaço; em telas estreitas, a quebra natural é aceitável.

### Etapa E — Seção Sobre e rodapé

| Elemento | Especificação |
|---|---|
| Seção Sobre | Margem superior de 2rem; fundo de etiquetas; padding de 1.25rem; borda esquerda de 4px na cor de destaque; raio de 4px |
| H2 da seção Sobre | Sem margem superior; 0.5rem de margem inferior |
| Parágrafo da seção | Sem margem inferior; mantenha a altura de linha global |
| Rodapé | Fundo escuro; texto claro; alinhamento central; padding de 1.25rem 1rem |
| Parágrafo do rodapé | Margem superior zero; margem inferior de 0.5rem |
| Link do rodapé | Texto claro e sublinhado; estado de foco visível |

O rodapé deve permanecer no fluxo normal da página. Não utilize posicionamento fixo.

## 5. Laboratório de consolidação — cascata e especificidade

Execute estes testes no DevTools, sem deixar regras experimentais desnecessárias no CSS final:

1. **Herança:** altere temporariamente a cor ou a fonte do `body`. Identifique os elementos que herdam a alteração e aqueles que possuem regras próprias. Explique por que bordas e margens não são herdadas da mesma maneira.
2. **Cascata:** aplique temporariamente duas declarações de cor diferentes ao mesmo seletor de classe, com a mesma origem e importância. Inverta a ordem. Qual vence?
3. **Especificidade:** compare temporariamente uma regra de cor para `.livro` com outra para `#livro-destaque`, colocando a regra de classe depois da regra de ID. Inspecione a cor calculada no primeiro cartão. Remova as regras experimentais.
4. **Modelo de caixa:** inspecione um cartão na aba de estilos computados. Identifique conteúdo, padding, borda e margin; teste a diferença entre `content-box` e `border-box` com uma largura temporária de 300px. Depois, restaure o resultado.
5. **Irmão geral:** experimente selecionar todos os parágrafos que sucedem o parágrafo `.autor` dentro de um cartão usando o combinador `~`. Aplique temporariamente um fundo visível e identifique quais são selecionados. Remova a regra de teste.
6. **Pseudoclasse adicional:** experimente `:first-child` ou `:last-child` em `.lista-livros`, direcionando o primeiro ou último cartão. Não substitua o ID exigido no projeto; remova o teste se não contribuir para o design final.

## 6. Restrições pedagógicas

- Somente HTML5 e CSS3 externo; não utilize estilos inline, `!important`, JavaScript, frameworks ou bibliotecas de CSS.
- Não use Flexbox, Grid, Media Queries, posicionamento absoluto/fixo ou técnicas avançadas para forçar alinhamentos.
- Use `px` para detalhes de borda, `rem` para a maior parte da tipografia e dos espaçamentos, `%` para largura fluida e `em` para o espaçamento entre letras indicado no briefing.
- Não defina altura fixa para os cartões. O conteúdo deve determinar sua altura.
- Não remova o foco de teclado. Não dependa de cores como única indicação de disponibilidade: o texto já cumpre essa função.
- Você pode reorganizar as regras livremente e fazer pequenos ajustes de espaçamento, desde que justifique decisões relevantes.

## 7. Resultado esperado

Esquema estrutural (não representa medidas ou proporções exatas):

```text
┌─────────────────────────────────────────┐
│          LITERATURA E PENSAMENTO        │
│          Livraria Entrelinhas           │
│       Grandes ideias começam...         │
│          Início  Catálogo  Sobre       │
└─────────────────────────────────────────┘
      Leituras essenciais
      ━━━━━
      Texto introdutório
      ┌─────────────────────────────┐
      ┃ Destaque da semana           │
      ┃ Meditações                   │
      ┃ Autor e descrição            │
      ┃ ───────────────────────────  │
      ┃ R$ 39,90    Em estoque       │
      └─────────────────────────────┘
      ┌─────────────────────────────┐
      │ Ética a Nicômaco            │
      │ Autor, descrição e preço    │
      └─────────────────────────────┘
      ┌─────────────────────────────┐
      │ Memórias do subsolo         │
      │ Autor, descrição e preço    │
      └─────────────────────────────┘
      ┌─────────────────────────────┐
      │ Sobre a Entrelinhas         │
      └─────────────────────────────┘
┌─────────────────────────────────────────┐
│                Rodapé                   │
│            Voltar ao início             │
└─────────────────────────────────────────┘
```

## 8. Checklist de entrega

- [ ] O CSS está externo e vinculado corretamente.
- [ ] As fontes, cores e hierarquia visual seguem o briefing.
- [ ] O fundo decorativo é carregado e repetido no cabeçalho.
- [ ] Os cartões reutilizam a mesma classe, com uma exceção visual por ID.
- [ ] As bordas, margens e paddings são coerentes.
- [ ] Os combinadores exigidos foram aplicados.
- [ ] O pseudoelemento e os estados de hover e foco funcionam.
- [ ] A navegação por âncoras e por teclado funciona.
- [ ] A página não apresenta rolagem horizontal a 375px e 1280px de largura, na escala padrão (sem exigir layout responsivo avançado).
- [ ] As regras experimentais do laboratório foram removidas.
- [ ] O código está organizado e sem repetições desnecessárias.

## 9. Avaliação — 100 pontos

| Critério | Pontos |
|---|---:|
| Organização, nomenclatura e reutilização | 20 |
| Modelo de caixa, bordas e espaçamentos | 20 |
| Seletores, classes, IDs, cascata e herança | 20 |
| Fidelidade ao briefing, tipografia e cores | 20 |
| Pseudoclasses, pseudoelementos e imagem de fundo | 15 |
| Funcionamento da navegação e acessibilidade básica | 5 |
| Total | 100 |

A nota será diagnóstica, não uma medida isolada de domínio. Na revisão, distinguiremos erros críticos, conceituais e estruturais, melhorias recomendadas e opcionais, respeitando os conteúdos já estudados.

## 10. Desafio opcional

Crie um quarto cartão duplicando a estrutura HTML de um dos livros. Verifique se a classe compartilhada e os seletores de espaçamento permitem que ele receba toda a identidade visual sem nenhuma regra CSS nova. Caso faça o desafio, envie o HTML modificado junto do CSS.

**Não procure uma implementação pronta.** Se encontrar um problema, inspecione primeiro o elemento no DevTools e formule uma hipótese. A solução CSS não acompanha os arquivos.
