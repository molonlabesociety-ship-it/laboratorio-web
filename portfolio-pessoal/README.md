---
tags:
  - html
  - css
  - projetos
  - consolidacao
status: em-andamento
---
# Projeto 05 — Portfólio de Desenvolvedor

> Projeto integrador final da etapa de fundamentos de CSS. Nível básico a intermediário. Estimativa de prática: 90–120 minutos, sem limite obrigatório.

## 1. Missão

Desenvolva a apresentação visual do portfólio de um estudante de desenvolvimento web. O HTML está pronto e reúne os quatro projetos anteriores: Entrelinhas, Traço, Horizonte e Grão & Origem. O nome Alex Ribeiro e o e-mail em example.com são dados fictícios, que você poderá substituir. A página não contém links para versões hospedadas dos projetos nem formulário de envio; não invente funcionalidades.

Seu objetivo é produzir uma interface clara, consistente e um CSS que permaneça compreensível ao acrescentar novos projetos. Não é necessário reproduzir a referência exatamente.

## 2. Arquivos

```text
projeto-05-portfolio/
├── index.html
├── README.md
├── css/
│   └── style.css
├── img/
│   └── padrao.svg
└── referencia.png
```

Abra a pasta no VS Code e o HTML no navegador (ou Live Server). Escreva somente o CSS em `css/style.css`. O HTML pode ser personalizado quanto ao nome e aos textos, mas mantenha as classes, IDs, estrutura e atributos semânticos para a avaliação. A referência é uma imagem, não uma solução fornecida. Todos os recursos necessários são locais; não é preciso acessar a internet.

## 3. Identidade visual sugerida

| Uso | Cor |
|---|---|
| Fundo geral | `#F3F5F8` |
| Cabeçalho e rodapé | `#182B43` |
| Cartões | `#FFFFFF` |
| Texto principal | `#243244` |
| Texto secundário | `#506074` |
| Links e destaques | `#285A91` |
| Hover do CTA | `#20456D` |
| Bordas | `#D5DFEA` |
| Etiquetas e contato | `#E8EFF8` |
| Texto sobre fundo escuro | `#F7FAFF` |

**Fontes:** Georgia, Times New Roman e serif para títulos; Arial, Helvetica e sans-serif para texto. Fontes alternativas são desejáveis. Opcionalmente experimente uma fonte customizada que você já tenha acesso, mantendo alternativas; nenhum arquivo de fonte externo foi incluído.

| Elemento | Referência |
|---|---|
| h1 | 3rem, peso 700 |
| h2 | 1.75rem, peso 700 |
| h3 | 1.25rem, peso 700 |
| Texto | 1rem, altura de linha 1.6 |
| Rótulos e etiquetas | 0.75rem–0.875rem |
| Largura máxima do conteúdo | 800px |
| Padding do cabeçalho | 2.5rem 1rem |
| Padding do conteúdo | 2rem 1rem |
| Distância entre seções | 2rem |
| Distância entre cartões | 1rem |
| Padding dos cartões | 1rem |
| Bordas | 1px; destaque lateral 4px |
| Arredondamento | 8px |
| Linha decorativa | 48px × 3px |
| Padrão de fundo | 96px × 96px (tamanho original) |

As medidas são sugestões e podem ser modificadas intencionalmente.

## 4. Requisitos obrigatórios

1. **Base:** configure o box model global, fontes, cores e altura de linha. Centralize o conteúdo com largura máxima e padding lateral.
2. **Cabeçalho:** aplique a imagem SVG local como padrão repetido sobre a cor escura. Formate o rótulo, título, slogan e navegação.
3. **Apresentação:** dê ao link principal aparência de botão de largura ajustada ao conteúdo, com margem vertical efetiva. Crie uma linha decorativa em pelo menos um título sem adicionar HTML.
4. **Projetos:** crie uma regra base para os cartões e uma variação para o destaque. Formate todos os h3 dos cartões com uma regra compartilhada; não estilize cada ID individualmente. Use o combinador de irmão adjacente para controlar a distância entre cartões. O destaque não deve determinar esse espaçamento.
5. **Etiquetas e competências:** formate as etiquetas como pequenas caixas em linha. A lista de competências deve continuar semanticamente uma ul/li; estilize-a como etiquetas em linha que quebrem naturalmente quando faltar espaço. Não use layout avançado.
6. **Contato e rodapé:** diferencie visualmente a seção de contato, mantendo os links internos funcionais. O e-mail é texto de exemplo, não contato real.
7. **Interação:** forneça hover perceptível e foco de teclado visível para navegação, CTA e link do rodapé. Preserve dimensões durante a interação. Agrupe regras quando elas compartilham a mesma responsabilidade.
8. **Qualidade:** organize o CSS em seções, evite declarações inválidas, redundâncias e especificidade desnecessária. Preserve o contraste e a legibilidade.

## 5. Restrições

- HTML5 e CSS3 estudados nas seções de propriedades e CSS intermediário.
- Sem Flexbox, Grid, Media Queries, JavaScript, frameworks ou posicionamento absoluto como atalho.
- Não use `!important` para contornar conflitos.
- Não fixe alturas que possam cortar conteúdo.
- A referência não exige fidelidade pixel a pixel; escolhas de design coerentes são aceitas.

## 6. Testes antes da entrega

- [ ] Os quatro links da navegação, o CTA e o link do rodapé chegam ao destino correto.
- [ ] Ao navegar com Tab, o foco aparece em todos os links e é visível sobre fundos claros e escuros.
- [ ] O hover não desloca elementos.
- [ ] A imagem local aparece e se repete.
- [ ] Ao transferir a classe `destaque` para outro cartão no DevTools, as margens entre os cartões permanecem iguais. Restaure a classe depois.
- [ ] Ao duplicar temporariamente um cartão comum, a nova cópia recebe os mesmos estilos e espaçamentos. Se usar IDs, altere-os e seus aria-labelledby para não duplicá-los. Remova a cópia depois.
- [ ] Em larguras aproximadas de 1440px e 375px, o conteúdo permanece legível, sem rolagem horizontal indevida.
- [ ] Revise o CSS: propriedades sobrescritas, duplicadas, ponto e vírgula, indentação e comentários.

## 7. Desafio opcional — autonomia e especificidade

No DevTools, teste duas regras que disputam a mesma propriedade de um título. Preveja o resultado antes de verificar. Depois remova as regras experimentais. Opcionalmente aplique uma fonte customizada que você já tenha acesso. Nenhum desses desafios é necessário para obter a pontuação máxima.

## 8. Avaliação e entrega

| Critério | Pontos |
|---|---:|
| Seletores e reutilização | 30 |
| Modelo de caixa e espaçamentos | 25 |
| Organização, validade e legibilidade | 20 |
| Coerência visual | 15 |
| Interações e funcionamento | 10 |
| **Total** | **100** |

Entregue o CSS e uma captura de tela da página completa; se alterar o HTML, envie-o também. Indique brevemente quais decisões tomou e onde teve dificuldades. A revisão será técnica e pedagógica, sem exigir uma segunda versão. A nota não é certificação de domínio. Após a revisão, faremos um diagnóstico dos fundamentos e decidiremos o próximo conteúdo da trilha.
