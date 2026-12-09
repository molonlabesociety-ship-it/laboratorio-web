# Projeto 03 — Horizonte | Revista Digital

> Nível básico — consolidação de HTML e CSS. Tempo de prática sugerido: 60 a 90 minutos.

## 1. Contexto e objetivo

A Horizonte é uma revista fictícia sobre filosofia, literatura e ciência. O HTML está pronto; sua tarefa é implementar a camada visual exclusivamente em CSS. O foco é construir uma folha de estilos reutilizável e previsível, reforçando os pontos observados nos projetos Entrelinhas (79/100) e Traço (84/100). As notas anteriores têm rubricas diferentes e são referências pedagógicas, não uma comparação padronizada.

## 2. Arquivos

```text
projeto-03-horizonte/
├── index.html
├── README.md
└── css/
    └── style.css
```

Abra a pasta extraída no VS Code, consulte este documento e inicie o Live Server. O CSS contém apenas um comentário. Não há dependências externas, imagens ou fontes para baixar. Os links internos levam a seções e trechos existentes; não há páginas de artigos completas. Os textos e tempos de leitura são fictícios, para exercício.

## 3. Identidade visual sugerida

Estética editorial: azul profundo, papel claro e detalhes em terracota. A disposição deve ser vertical, em uma única coluna. Você tem liberdade para adaptar todas as medidas e cores, mantendo coerência e legibilidade.

| Aplicação | Cor |
|---|---|
| Fundo geral | `#F5F2EB` |
| Cabeçalho e rodapé | `#243447` |
| Cartões | `#FFFCF7` |
| Texto principal | `#29313A` |
| Texto secundário | `#56616D` |
| Destaques e links | `#914B32` |
| Bordas | `#D9D2C5` |
| Etiqueta | `#F1E0D3` |
| Nota editorial | `#E8EDF0` |
| Texto sobre fundo escuro | `#FFFFFF` |

**Tipografia:** Georgia, Times New Roman, serif nos títulos; Arial, Helvetica, sans-serif no corpo. Use fontes de sistema; não é necessário Google Fonts.

| Elemento | Medida sugerida |
|---|---|
| Título principal (h1) | 3.5rem, peso 700 |
| Título de seção (h2) | 2rem, peso 700 |
| Título de artigo (h3) | 1.5rem, peso 700 |
| Texto geral e resumos | 1rem, altura de linha 1.6 |
| Slogan | 1.125rem, itálico |
| Categoria | 0.8rem, peso 700, maiúsculas |
| Metadados e etiqueta | 0.8–0.875rem |
| Largura máxima de main | 800px |
| Padding do cabeçalho | 2.5rem 1rem |
| Padding do main | 2.5rem 1rem |
| Padding dos artigos | 1.25rem |
| Espaço antes da lista | 1.5rem |
| Espaço entre artigos | 1.25rem |
| Borda dos cartões | 1px solid |
| Borda esquerda do destaque | 4px solid |
| Arredondamento dos cartões | 8px |
| Linha decorativa do h2 | 60px × 3px; distância 0.5rem |
| Padding da nota editorial | 1.25rem |
| Espaço antes da nota | 2rem |
| Padding do rodapé | 1.25rem 1rem |

## 4. Etapas de implementação

### 01 — Configurações globais
- [ ] Padronize o box model, margem do body, cores, fontes e altura de linha.
- [ ] Agrupe os títulos que compartilham a fonte Georgia; use a herança para os demais textos.

### 02 — Cabeçalho e navegação
- [ ] Centralize o cabeçalho e diferencie rótulo, título e slogan.
- [ ] Organize os links horizontalmente com inline-block, padding e margem quando necessário.
- [ ] Defina o estado normal e o hover dos links sem alterar suas dimensões.

### 03 — Introdução
- [ ] Centralize e limite a largura do conteúdo principal, sem fixar altura.
- [ ] Adicione a linha decorativa curta ao título com ::after. Use a experiência do projeto Traço.

### 04 — Artigos e reutilização (etapa principal)
- [ ] Crie uma única regra base para os três cartões.
- [ ] Formate os três títulos com uma regra compartilhada e um seletor contextual de filho direto. Não crie regras idênticas por ID.
- [ ] Aplique a borda de destaque exclusivamente ao artigo que possui as duas classes necessárias.
- [ ] Controle a distância antes do primeiro artigo na lista e a distância entre cartões por meio do combinador de irmão adjacente (+). Não repita a margem superior na classe base dos cartões.
- [ ] Formate categoria, etiqueta, metadados, resumo, trecho e link. A etiqueta pode usar inline-block; o trecho pode receber um fundo leve ou borda esquerda, se desejar.
- [ ] Aplique hover nos links dos artigos. Preserve o foco padrão do navegador; estilizar :focus-visible é opcional.

### 05 — Nota editorial e rodapé
- [ ] Diferencie a nota editorial dos artigos, sem competir visualmente com eles.
- [ ] Formate o rodapé e seu link com seletores contextualizados.

### 06 — Revisão
- [ ] Verifique se todos os links levam ao destino correto e se o foco é visível com Tab.
- [ ] Confirme que apenas o primeiro artigo recebeu destaque.
- [ ] Confirme que o primeiro cartão não recebe a margem destinada aos irmãos adjacentes.
- [ ] Verifique no DevTools se há declarações inválidas ou sobrescritas sem intenção.
- [ ] Reduza a largura da janela e confira se os textos quebram naturalmente. Não é necessário implementar media queries.
- [ ] Organize e numere as seções do CSS; remova duplicações reais e mantenha indentação consistente.

## 5. Pistas (sem resolução)

- Todos os artigos possuem a classe `artigo` e são filhos diretos de `lista-artigos`.
- Os títulos h3 são filhos diretos de cada artigo; os IDs identificam títulos para `aria-labelledby` e devem permanecer no HTML.
- O primeiro artigo possui duas classes no mesmo elemento: `artigo` e `destaque`.
- O combinador `+` seleciona o segundo elemento de um par de irmãos imediatamente consecutivos.
- Um seletor de classe tem menor especificidade que um seletor de ID. Não aumente a especificidade sem necessidade.
- Uma propriedade abreviada como `margin` pode sobrescrever `margin-top`, como observado no projeto Traço.
- Não altere padding, borda ou tamanho de fonte somente no hover se não quiser deslocar os elementos.

## 6. Resultado esperado

Página editorial de uma coluna: cabeçalho azul, conteúdo centralizado, título com pequena linha terracota, três cartões com a mesma estrutura, primeiro artigo destacado, nota editorial e rodapé. Os links têm retorno visual ao passar o cursor. Não é necessário reproduzir uma imagem com precisão.

## 7. Desafio opcional (cascata)

No DevTools, experimente acrescentar temporariamente uma regra para a cor do título que possua menor especificidade do que a regra contextual usada nos artigos. Preveja o resultado antes de testar. Depois, remova a regra de teste. Se quiser, explique em uma frase por que ela prevaleceu ou não. Não deixe regras conflitantes apenas para cumprir este desafio.

## 8. Restrições

Use somente HTML e CSS já estudados. Não use Flexbox, Grid, media queries, JavaScript, frameworks ou bibliotecas. Não precisa alterar o HTML, criar páginas adicionais ou carregar fontes externas. Não é necessário implementar recursos avançados de responsividade.

## 9. Avaliação

| Critério | Pontos |
|---|---:|
| Seletores e reutilização | 30 |
| Modelo de caixa e espaçamentos | 25 |
| Organização, validade e legibilidade | 20 |
| Coerência visual | 15 |
| Interações e funcionamento | 10 |
| Total | 100 |

A avaliação seguirá a mesma distribuição de pontos do projeto Traço. Suas escolhas estéticas não serão penalizadas por divergirem da referência. O desafio opcional não reduz a nota caso não seja realizado.

## 10. Entrega

Envie o arquivo `style.css` e uma captura de tela da página completa. Caso altere o HTML, envie também o `index.html`. A revisão identificará erros, melhorias e evolução desde o exercício anterior. Não será exigida uma segunda versão.
