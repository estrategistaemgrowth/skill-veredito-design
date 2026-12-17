# Modo A — Reel "ruim vs. bom"

Formato de um plano só (sem corte de câmera) que prende pela **camada de anotação**: a peça analisada ocupa a metade de cima, o apresentador fala na de baixo, e cada frase ganha um gesto gráfico na peça. O vídeo pratica o que ensina: o zoom e o escurecimento conduzem o olho do espectador do mesmo jeito que a peça boa conduz o olho do cliente.

## 1. Pré-requisitos

- **Par de peças do MESMO produto/oferta** (mesma informação, execução diferente). Comparar produtos diferentes vira opinião de gosto, não fundamento.
- A peça ruim tem que ser **plausível** — o tipo de arte que o público já viu ou já fez. Ruim caricato não gera identificação.
- A peça boa é a prova de competência do apresentador (é portfólio). Se não existir, gere no Modo B antes.
- Escolha **2–4 defeitos** da peça ruim (4 só se o vídeo passar de 60 s) e **2–3 acertos** da peça boa, todos tirados dos 6 fundamentos do SKILL.md.

## 2. Estrutura (mapa de tempo)

| Bloco | Versão longa (~80 s, ~200 palavras) | Versão leiga (~45 s, ~110 palavras) | Função |
|---|---|---|---|
| Veredito duplo | 0–3 s | 0–3 s | "Esse X é ruim. / Esse X é bom." — duas frases curtas, apontando, selo RUIM/BOM na peça |
| Quebra de objeção | 3–11 s | 3–7 s | Antecipa o que o público vai pensar ("é ruim porque é de IA / porque é barato / porque é simples") e troca pelo motivo real: fundamento |
| Diagnóstico do ruim | 11–43 s | 7–25 s | 1 defeito por vez: nome do defeito → onde está (anotação) → comparação do dia a dia → efeito na venda |
| Explicação do bom | 43–77 s | 25–40 s | Mesmos fundamentos mostrados funcionando; clímax = ordem de leitura numerada desenhada na peça |
| Fechamento | 77–81 s | 40–45 s | As duas lado a lado + pergunta curta de confirmação ("Bem melhor, né?") + CTA de uma linha |

Regras do roteiro:
- **Frase de veredito com no máximo 5 palavras.** Nada de "olá", "hoje vou mostrar", nome do perfil no começo.
- **Cada defeito leva uma comparação concreta do cotidiano**, inventada para o tema do vídeo (não reaproveitar as da referência). Teste: um leigo visualiza a comparação sem ver a tela?
- **Ritmo:** ~2,5 palavras/s. Frase longa demais para caber em uma anotação = quebrar em duas.
- **O CTA vende o que o vídeo demonstrou** (aprender, contratar, baixar o material). Uma linha, sem lista.
- Público leigo: uma ideia por vídeo, sem jargão (ou jargão traduzido na hora), ~110 palavras, exemplo do dia a dia, marca/@ do perfil no fim.

## 3. Camada de anotação (o que aparece na tela)

**Layout (9:16, 1080×1920):** peça analisada ocupando ~55% de cima (margem lateral ~6%), rosto do apresentador nos ~45% de baixo, legenda na faixa entre os dois. Fundo escuro e neutro para a peça "acender".

**Vocabulário de anotação** — uma cor de destaque só (alto contraste com as duas peças; amarelo funciona sobre peças vermelhas/escuras, troque se a peça for amarela):

| Gesto | Quando usar |
|---|---|
| Círculo/contorno tracejado | Apontar elementos que brigam entre si (vários ao mesmo tempo = "competição") |
| Etiqueta curta (2–3 palavras, caixa alta) | Nomear o defeito ou acerto no lugar exato: "SEM PROTAGONISTA", "MESMO PESO", "NÃO CONECTA", "GRANDE + PEQUENO", "PODE ESPERAR" |
| Seta | Mostrar direção do olhar ou relação entre dois elementos |
| Números 1→N ligados por linha | Ordem de leitura da peça boa (clímax do vídeo) |
| Zoom + escurecer o resto | Isolar um trecho (foto, preço, bloco de texto) enquanto ele fala dele |
| Selo RUIM / BOM | Só no veredito inicial e no lado a lado final |

**Sincronia:** a anotação entra **na palavra** que a nomeia (não antes, não depois) e sai quando o próximo assunto começa. Uma anotação nova por frase, no máximo. Entrada rápida (~150–250 ms), sem bounce.

**Legenda:** 1 a 3 palavras por vez, centralizada na faixa entre peça e rosto, fonte limpa, sem caixa colorida.

## 4. Gravação

- Plano único, câmera fixa, enquadramento do peito pra cima, olhando para a lente; luz lateral suave, fundo escuro.
- Gestos de apontar para cima nos vereditos (a peça vai estar acima da cabeça na edição).
- Gravar o texto inteiro de uma vez; errou, recomeça a frase (corte de áudio some sob a anotação).
- Sem teleprompter visível no olhar: roteiro em tópicos, não em texto corrido.

## 5. Edição — dois caminhos

1. **Editor comum (CapCut/Premiere):** trilha 1 = vídeo do apresentador (escalado na metade de baixo); trilha 2 = imagem da peça (metade de cima); trilhas 3+ = anotações (formas + texto) com keyframes de entrada na palavra; zoom = keyframe de escala/posição na trilha 2 + retângulo escuro com opacidade ~60% sobre o resto.
2. **HTML → vídeo (HyperFrames)**, quando o pedido for gerar o vídeo por código: se as skills `hyperframes`/`hyperframes-cli` estiverem instaladas, ler antes; a peça e as anotações viram uma composição com timestamps tirados da transcrição (faster-whisper com timestamps por segmento); o vídeo do apresentador entra como mídia na metade de baixo.

Transcrição para sincronizar: rodar faster-whisper no áudio gravado e usar o início de cada segmento como tempo de entrada da anotação correspondente.

## 6. Entrega do roteiro (formato)

```
REEL: <tema> · <duração alvo> · <nº de palavras>
PEÇAS: ruim = <descrição/arquivo> · boa = <descrição/arquivo>
FUNDAMENTOS COBERTOS: <2-4 dos 6>

[tempo] FALA                                  | TELA (anotação)
[0,0]  "Esse anúncio é ruim."                 | peça ruim + selo RUIM, apresentador aponta
[1,4]  "Esse é bom."                          | troca p/ peça boa + selo BOM
...
[fim]  "<CTA de uma linha>"                    | lado a lado RUIM | BOM

LEGENDA: blocos de 1-3 palavras (gerar a partir da fala)
CTA: <texto> · destino: <link na bio / comentário / direct>
```

## 7. Checklist antes de publicar

```
[ ] Veredito nos 3 primeiros segundos, ≤ 5 palavras por frase
[ ] Objeção quebrada antes do primeiro defeito
[ ] Cada defeito: nome + onde (anotação) + comparação + efeito na venda
[ ] Ordem de leitura numerada aparece na peça boa
[ ] Anotação entra na palavra; nunca 2 anotações novas na mesma frase
[ ] Mesmo produto/oferta nas duas peças
[ ] Nenhuma frase, metáfora ou arte copiada da referência original
[ ] Legenda 1-3 palavras, sem caixa colorida
[ ] CTA de uma linha vendendo o que o vídeo demonstrou
```

## 8. Variações por tema (mesma mecânica)

| Objeto comparado | Veredito de abertura | Fundamentos que mais rendem |
|---|---|---|
| Criativo de anúncio (Meta/Google) | "Esse anúncio queima dinheiro. Esse vende." | protagonista, contraste de peso, camadas |
| Hero de landing page | "Essa página perde cliente. Essa converte." | ordem de leitura, camadas, excesso |
| Post/carrossel | "Esse post ninguém lê. Esse para o dedo." | protagonista, excesso |
| Mensagem de WhatsApp | "Essa mensagem é ignorada. Essa recebe resposta." | camadas (o que vem primeiro), excesso |
| Thumbnail/capa | "Essa capa ninguém clica. Essa sim." | contraste de peso, imagem que conecta |
