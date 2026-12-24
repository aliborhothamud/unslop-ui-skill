---
name: unslop-ui
description: Tira a cara de "feito por IA" de telas de app e painel com 10 regras de corte (de @gkurttech) - barra colorida à esquerda, texto de ajuda sobrando, modal dentro de modal, texto com pose, excesso de blocos, selo em toda linha, layout que pula, linha com só um "Ver" clicável, tela sem referência real e vários estados de carregamento. Use ao criar, revisar ou consertar lista, formulário, tabela, painel, checkout ou modal, e quando pedirem "tira a cara de IA", "unslop", "limpa essa tela", "está poluído", "parece template" ou "simplifica essa interface".
---

# Unslop UI

**[nosso]** O conserto quase sempre é **tirar**, não acrescentar. Não troque um enfeite por outro.

**Fonte:** vídeo "How to unslop your UI, part 1", de @gkurttech (24/12/2026):
https://x.com/gkurttech/status/2136014514784989589. O vídeo não tem narração: mostra cada regra com um antes e depois.
Os trechos marcados com **[nosso]** são cuidados acrescentados aqui, não estão no vídeo.

## Como usar [nosso]

1. Abra a tela com dado real e percorra as 10 regras. Anote onde cada uma aparece.
2. Aplique na ordem abaixo.
3. Critique o resultado e corte de novo (regra 5). Uma passada só não basta.
4. Confira: a tarefa principal continua possível, nenhum dado único sumiu, nada pula ao carregar.
   Cortar enfeite não é cortar estado: a tela ainda precisa de aviso de falha com "tentar de novo", mensagem de vazio e valor
   que acompanha a escolha (em 3x com juros, o total muda).
5. Entregue a lista do que saiu e do que ficou de propósito.

## As 10 regras

### 1. Sem barra colorida à esquerda
- **Sinal:** cartões ou linhas com faixa colorida na borda esquerda, uma cor por item.
- **Conserto:** apagar a faixa e não pôr nada no lugar. Textos, fundo e ordem das linhas ficam iguais.

### 2. Apague o texto que sobra
- **Sinal:** parágrafo sob o título explicando a tela, ajuda sob o rótulo de cada campo, nota sob o botão dizendo o que
  ele faz.
- **Conserto:** ficam título, rótulos, campos e botão. No vídeo, "Export transactions" perde os 5 textos de apoio e nenhum texto novo entra.
- **[nosso]** Fica o texto que evita erro ou perda: ação sem volta, custo, prazo, formato obrigatório.

### 3. Nunca abra modal dentro de modal
- **Sinal:** um modal cujo botão abre outro. No vídeo: novo evento → convidados → criar grupo → descartar grupo.
- **Conserto:** resolver no próprio modal. O botão "Add guests" vira um campo em que se digita o nome, a sugestão aparece logo
  abaixo e a pessoa escolhida vira etiqueta dentro do campo.
- **[nosso]** Com poucas opções fixas (até umas 6), caixas de marcar à vista no próprio modal são mais simples.

### 4. Escreva sem pose
- **Sinal:** título que é slogan e botão que não diz a ação.
- **Conserto:** título diz o que a coisa é; botão diz o que faz (verbo + objeto). Dado concreto fica como está.

| Antes | Depois |
|---|---|
| Your files, finally free | Files |
| Let's go! | Upload files |
| Room to breathe | Storage |
| Sleep well tonight | Backups |
| Better together, not apart | Shared folders |
| Goodbye, clutter! | Deleted files |

### 5. Critique e corte de novo
- **Sinal:** saudação, cartões de número, filtros e uma terceira linha de detalhe em volta de uma lista curta.
- **Conserto:** cortar em rodadas. No vídeo saem primeiro a saudação e os números; depois os filtros e o "Booked 3 days ago on
  the website". Sobram título, ação principal, nome, chalé e datas.
- **[nosso]** Pergunte de cada bloco: "alguém decide algo com isto, aqui?". Se o bloco é função usada (filtro numa lista de
  centenas), mantenha ou mude de lugar e avise; não apague função calado.

### 6. Selo só para exceção
- **Sinal:** toda linha com selo colorido: entregue, no prazo, no prazo, atrasado.
- **Conserto:** o normal fica sem selo, e a linha com a data continua. Só o que foge do normal leva selo (no vídeo, "Delayed").

### 7. O layout não pula
- **Sinal:** a imagem carrega e empurra título, campos e botão para baixo.
- **Conserto:** reservar desde o início um espaço do tamanho final (no vídeo, um retângulo cinza claro). O botão fica no mesmo
  lugar antes e depois.
- **[nosso]** Em CSS: `aspect-ratio`, ou `width` e `height`.

### 8. A linha inteira é clicável
- **Sinal:** lista em que só um "View" sublinhado, no canto, responde ao clique.
- **Conserto:** a área clicável vai de ponta a ponta. O "View" vira uma seta discreta. No vídeo, uma das linhas aparece
  com fundo cinza claro de ponta a ponta.
- **[nosso]** Use esse fundo ao passar o mouse. Use link ou botão de verdade, com foco visível no teclado. Não ponha botão dentro de link.

### 9. Estude apps de verdade
- **Sinal:** o arranjo foi inventado. No vídeo, o checkout mostra o total no topo, longe do botão de pagar.
- **Conserto:** olhar o mesmo tipo de tela em apps reais, achar o que se repete e copiar o padrão. O vídeo mostra 3 esquemas de
  tela, sem nome de app, com a mesma base: uma linha curta colada acima do botão. O total desce para lá.
- **[nosso]** Diga quais apps olhou. Sem acesso a referência, diga que não olhou; não invente.

### 10. Um esqueleto só
- **Sinal:** a mesma tela passa por estados de espera diferentes: grade de blocos, "No messages yet", barras, e só então a lista.
- **Conserto:** um único esqueleto com o formato do conteúdo final (no vídeo: círculo do avatar, duas linhas e a hora), trocado
  direto pelo conteúdo. Título e menu aparecem desde o começo.
- **[nosso]** "Nenhuma mensagem" só depois que a resposta chegou vazia, nunca durante a espera.

## Teste desta skill (24/12/2026)

Juízes sem saber quem usou a skill, 10 critérios de 0 a 2 (as próprias regras): consertando uma tela com os 10 defeitos, **20 com
a skill e 14 sem**; criando uma tela do zero, **20 e 18**. Uma rodada de cada, então é indício, não prova. A versão testada
esquecia aviso de falha e lista vazia; isso entrou no passo 4, e a criação refeita passou nesses casos.
