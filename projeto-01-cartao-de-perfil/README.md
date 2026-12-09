# Projeto 01 — Cartão de perfil

**Nível:** 1/5 — Fundamentos CSS (consolidação)

**Objetivo:** estilizar autonomamente um cartão pequeno usando as propriedades que você já estudou. O HTML está pronto. O perfil é fictício; o endereço example.com é ilustrativo, não destinado ao envio de mensagens.

## Como começar

1. Extraia o ZIP e abra a pasta no VS Code.
2. Abra `index.html` com Live Server ou diretamente no navegador.
3. Escreva seus estilos em `css/style.css`, que está vazio e já vinculado ao HTML.
4. Abra `referencia/modelo-desktop.png` para consultar a aparência desejada. Use `referencia/modelo-mobile.png` para conferir o comportamento em uma tela pequena.
5. Preserve o HTML durante a primeira tentativa. Não é necessário utilizar JavaScript, Flexbox, Grid, posicionamento absoluto, frameworks ou media queries.

## Identidade visual

| Cor | Hex | Aplicação sugerida |
| --- | --- | --- |
| Marfim | #F4F2EC | Fundo geral |
| Branco | #FFFFFF | Fundo do cartão |
| Verde profundo | #183C2D | Nome e botão |
| Verde suave | #E5EEE7 | Fundo do avatar e habilidades |
| Verde médio | #28543D | Texto do avatar e habilidades, hover |
| Texto principal | #292720 | Descrição |
| Cinza verde | #52635A | Informações secundárias |
| Borda | #D8DDD5 | Contorno do cartão e divisor |

### Tipografia

Fonte padrão do sistema: Arial, com alternativa sans-serif. Não é necessário baixar fontes neste projeto; a prioridade é aprender o comportamento das caixas.

| Elemento | Tamanho | Peso / estilo |
| --- | --- | --- |
| Rótulo superior | 0.75rem | 700, maiúsculas, espaçamento de letras |
| Iniciais | 1.75rem | 700 |
| Nome | 1.75rem | 700 |
| Profissão | 1rem | 400 |
| Localização | 0.875rem | 400 |
| Descrição | 1rem | 400, altura de linha 1.6 |
| Título de habilidades | 0.875rem | 700 |
| Habilidades | 0.875rem | 700 |
| Link de contato | 1rem | 700 |
| Crédito | 0.75rem | 400 |

### Dimensões de referência

- Cartão: largura máxima próxima de 360px, centralizado horizontalmente.
- Espaço interno do cartão: aproximadamente 24px.
- Avatar: círculo de 80px de diâmetro com iniciais centralizadas.
- Borda do cartão: 1px, cantos de 12px.
- Espaçamento entre grupos: 12 a 24px.
- O cartão deve caber em uma tela de 360px sem rolagem horizontal.
- O botão pode ocupar toda a largura interna do cartão.

Essas medidas são sugestões visuais, não código pronto. O resultado não precisa ser idêntico à referência.

## Missões obrigatórias

- [ ] Definir configurações globais: fundo, fonte, margem padrão e modelo de caixa.
- [ ] Centralizar o cartão horizontalmente, com limite de largura e espaço nas laterais em telas estreitas.
- [ ] Criar a forma circular do avatar e centralizar as iniciais.
- [ ] Centralizar os textos e organizar a hierarquia tipográfica.
- [ ] Aplicar bordas e espaçamentos consistentes, explorando unidades rem e shorthands.
- [ ] Remover os marcadores e espaçamentos padrão da lista de habilidades.
- [ ] Dispor as habilidades lado a lado usando o fluxo normal e display, permitindo quebra de linha.
- [ ] Estilizar o link de contato como um botão, preservando seu comportamento de link.
- [ ] Criar estados de hover e foco visível para o link.
- [ ] Testar em larguras de 360px, 768px e 1280px, verificando se não há rolagem horizontal.

### Desafio opcional

Alterne a cor de fundo das habilidades pares utilizando uma pseudoclasse estrutural. Depois, remova o efeito se preferir manter a referência visual original.

## Notas do Obsidian para consultar se necessário

- [[09 - Unidades de Medida]]
- [[10 - Modelo de Caixa (Box Model)]]
- [[12 - Margin e Padding]]
- [[15 - Estilos e Alinhamentos de Texto]]
- [[17 - Pseudoclasses e Pseudoelementos]]
- [[21 - Consolidação dos Fundamentos CSS]]

## Critérios de avaliação (100 pontos)

| Critério | Pontos |
| --- | ---: |
| Configurações globais e Box Model | 20 |
| Centralização e dimensões | 25 |
| Espaçamentos e unidades | 20 |
| Display e listas | 15 |
| Tipografia e harmonia visual | 10 |
| Organização do código e estados de interação | 10 |

## Entrega

Envie o arquivo CSS que escreveu, uma captura da página em tela larga e, se possível, uma em tela estreita. Explique brevemente o que foi mais difícil. A avaliação considerará a qualidade técnica e a compreensão demonstrada, não uma cópia exata do modelo.

Nenhuma solução CSS está incluída no projeto.
