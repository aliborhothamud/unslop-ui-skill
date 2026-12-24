# unslop-ui

**Tire o slop da tela: 10 regras para o seu site ou app parar de ter cara de feito por IA.**

![A mesma tela antes e depois das regras](img/antes-depois.png)

[Read in English](README.en.md)

## O vídeo

[![Prévia do vídeo Tire o slop do seu site](video/previa.gif)](https://cdn.jsdelivr.net/gh/aliborhothamud/unslop-ui-skill@main/video/tire-o-slop.mp4)

As 10 regras em 63 segundos. Clique na prévia para ver inteiro, com som.

## Como usar

**Não programa?** Abra a [LISTA.md](LISTA.md), copie o bloco e cole na IA que faz o seu site.

**Usa o Claude Code?** Instale a skill e peça "tira a cara de IA dessa tela":

```bash
npx skills add aliborhothamud/unslop-ui-skill -g
```

## As 10 regras

1. Sem barra colorida à esquerda
2. Apague o texto que sobra
3. Nunca abra modal dentro de modal
4. Escreva sem pose
5. Critique e corte de novo
6. Selo só para exceção
7. O layout não pula
8. A linha inteira é clicável
9. Estude apps de verdade
10. Um esqueleto só

O sinal e o conserto de cada uma estão no [SKILL.md](SKILL.md).

## Funciona?

Duas IAs receberam a mesma tarefa, só uma com a skill. Os juízes não sabiam qual era qual e deram nota de 0 a 20.

| Tarefa | Com a skill | Sem a skill |
|---|---|---|
| Consertar uma tela com os 10 defeitos | 20 | 14 |
| Criar uma tela do zero | 20 | 18 |

Foi uma rodada de cada, a tela com defeitos foi montada para o teste e a nota mede as próprias regras. É um bom sinal,
não uma prova.

## Crédito

As regras são do vídeo ["How to unslop your UI, part 1"](https://x.com/gkurttech/status/2136014514784989589), de
[@gkurttech](https://x.com/gkurttech). O vídeo daqui
segue a estrutura do dele, refeito do zero em português, com trilha própria. O texto em português, os cuidados marcados com **[nosso]** e o teste são deste
repositório, que não tem ligação com o autor do vídeo.

---

Feito por Ali Hamud, da [Pulpo Labs](https://pulpolabs.com.br). Licença MIT.
