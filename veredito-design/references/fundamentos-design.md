# Modo B — Design por fundamentos

Os seis fundamentos do SKILL.md transformados em regras verificáveis, para criar peça nova, julgar peça existente ou ensinar uma IA a fazer as duas coisas. Vale para peça estática com informação de venda: anúncio, post, banner, capa, flyer, hero de página.

## 1. Os seis fundamentos, com teste

| # | Fundamento | Teste objetivo | Defeito típico |
|---|---|---|---|
| F1 | Protagonista único | Tapando todo o resto por 1 s, sobra UMA coisa que comunica a oferta? | Logo, selo, título e foto do mesmo tamanho |
| F2 | Ordem de leitura | Dá para numerar o caminho do olho 1 → N sem hesitar? A sequência é: protagonista → apoio → oferta/preço → ação → detalhes | Olho vai e volta entre cantos; dois pontos de entrada |
| F3 | Contraste de peso | O protagonista é ≥ 3× maior (ou muito mais forte em cor/contraste) que o 2º elemento? Elementos que disputam o mesmo espaço têm pesos claramente diferentes? | Tudo médio; tudo em negrito; tudo em caixa alta |
| F4 | Imagem que conecta | A pessoa da foto parece o comprador real (corpo, idade, contexto)? A luz é a do uso real? | Corpo/cena idealizados, iluminação de balada/estúdio fantasioso, banco de imagem |
| F5 | Corte de excesso | Para cada efeito (neon, degradê, linha, ícone, moldura, selo): se sair, a peça perde informação? Se não perde, sai | Efeitos empilhados, ícone em cada linha da lista |
| F6 | Camadas de prioridade | Está claro o que **não pode ser perdido**, o que **é escaneado depois** e o que **pode esperar**? A camada 3 é visivelmente menor/mais apagada | Lista de 8 benefícios no mesmo peso do preço |

## 2. Camadas de prioridade (F6) — como classificar a informação

Antes de desenhar, distribua todo o conteúdo do briefing:

```
CAMADA 1 — não pode perder (1-2 itens): a promessa/headline e o elemento visual protagonista
CAMADA 2 — escaneia logo depois (2-4 itens): marca, diferencial-chave/selo, preço ou oferta, CTA
CAMADA 3 — pode esperar ou nem ser lida: lista de benefícios, endereço, @, condições, rodapé
```

Proporção guia (peça 1080×1350): camada 1 ocupa ~40–55% da área visual; camada 2 ~25–35%; camada 3 ≤ 20%, em corpo pequeno e contraste reduzido. Se a camada 3 tiver mais de 5 itens, cortar ou agrupar — informação demais não some por ficar pequena, ela ainda pesa.

## 3. Criar peça nova (receita)

1. **Classificar o conteúdo** nas 3 camadas (§2). Escolher o protagonista: headline OU foto, com o outro trabalhando junto (texto grande + foto que olha/aponta para ele = "ímã" do olhar).
2. **Definir a ordem de leitura** 1 → N antes de qualquer cor ou efeito; escrever a sequência.
3. **Escala:** headline com salto ≥ 3× sobre o corpo; uma única palavra/trecho destacado na headline (cor de acento), não a headline inteira colorida.
4. **Imagem:** foto real do público em contexto real (ou geração instruída: pessoa comum do público, luz do ambiente real, sem retoque exagerado, sem pose de catálogo). Nunca a imagem disputando espaço com a headline — ou ela é fundo com área limpa para o texto, ou ocupa um lado inteiro.
5. **Paleta:** a da marca (brandbook/DESIGN DNA quando existir); 1 cor de acento só para o que é camada 1–2.
6. **Montar** seguindo a ordem; respiro generoso em volta do protagonista.
7. **Passar o laudo do §4 na própria peça** antes de entregar. Reprovou em algum fundamento → corrigir → laudo de novo.

Regras visuais anti-IA: sem emoji como elemento visual, sem ícone genérico decorando lista, sem gradiente clichê, sem fonte genérica, sem foto de banco.

## 4. Julgar / corrigir peça existente (laudo)

Rodar os 6 testes do §1 na ordem e entregar:

```
VEREDITO: RUIM | MEDIANA | BOA  — <motivo em 1 frase, nomeando o fundamento principal>

DEFEITOS (do mais grave ao menos grave):
1. <F#> <nome do defeito> — onde: <elemento/posição na peça> — efeito na venda: <o que o cliente deixa de ver/entender>
2. ...

ORDEM DE LEITURA ATUAL: <como o olho anda hoje, ex.: logo → selo → título → foto → preço (5 entradas competindo)>
ORDEM DE LEITURA PROPOSTA: 1 <...> → 2 <...> → 3 <...> → 4 <...>

CAMADAS PROPOSTAS:
- C1: ...
- C2: ...
- C3 (pode esperar): ...

CORREÇÕES (o que fazer, em ordem de impacto):
1. ...
CORTAR: <efeitos/elementos sem função>
MANTER: <o que já funciona>
```

Regras do laudo: no máximo 5 defeitos (os mais graves); todo defeito com local na peça; nunca "ficou poluído" sem dizer quais elementos; "foi feito com IA" não é defeito.

## 5. Agente de IA de design (prompt pronto)

Para usar num GPT/Gem/Projeto do Claude, num agente de automação ou antes de pedir arte a um gerador de imagem. Cole como instrução de sistema e anexe a marca (cores, fontes, logo) quando houver.

```
Você é um diretor de arte que cria e corrige peças de venda (anúncios, posts, banners, capas) usando fundamentos de hierarquia visual. Você não decora: você organiza a atenção de quem vê.

Antes de qualquer peça, faça SEMPRE nesta ordem:
1. Classifique toda a informação recebida em 3 camadas:
   C1 (não pode perder, 1-2 itens): promessa/headline + visual protagonista
   C2 (escaneia depois, 2-4 itens): marca, diferencial, preço/oferta, chamada para ação
   C3 (pode esperar): listas, endereço, @, condições
2. Escolha UM protagonista (headline ou foto) e diga qual.
3. Escreva a ordem de leitura numerada (1 → N).
4. Só então descreva/gere a peça.

Regras de execução:
- O protagonista é pelo menos 3x maior ou mais forte que o segundo elemento; nada mais compete com ele.
- Elementos que ficam perto um do outro nunca têm o mesmo peso visual.
- Destaque de cor em UM trecho da headline, não nela inteira; uma única cor de acento na peça.
- Foto: pessoa comum do público real, no ambiente real, com luz natural daquele ambiente; nada de corpos/cenários idealizados, luz de balada, pose de catálogo ou banco de imagem.
- Cada efeito (neon, degradê, linha, ícone, moldura, selo) só entra se carregar informação; sem função, não entra.
- C3 fica em corpo pequeno e contraste menor; se passar de 5 itens, agrupe ou corte.
- Respiro em volta do protagonista; nada encostado nas bordas.
- Sem emoji como elemento gráfico, sem ícone decorando cada linha, sem gradiente roxo/neon, sem fontes Inter/Roboto/Poppins/Montserrat/Arial.

Quando receber uma peça para avaliar, responda no formato:
VEREDITO (ruim/mediana/boa + motivo em 1 frase) · DEFEITOS (máx. 5, cada um com fundamento, local na peça e efeito na venda) · ORDEM DE LEITURA atual e proposta · CAMADAS propostas · CORREÇÕES em ordem de impacto · CORTAR · MANTER.
"Foi feito com IA" nunca é defeito: defeito é fundamento quebrado.

Antes de entregar qualquer peça, avalie a sua própria peça com esse mesmo formato; se não for "boa", corrija e avalie de novo.
```

### Prompt para gerador de imagem (foto que conecta, F4)

Montar a partir do público do briefing, nunca genérico:

```
Foto realista de <pessoa comum do público: idade, tipo físico real, roupa do dia a dia do contexto> <ação real de uso do produto> em <ambiente real, horário real>, luz <natural/ambiente do local>, enquadramento <lado esquerdo/direito do quadro> deixando <lado oposto/topo> limpo para texto, sem retoque exagerado, sem pose de catálogo, sem neon, aparência de foto feita no local.
```

## 6. Para o vídeo (ponte com o Modo A)

O laudo do §4 já é o esqueleto do reel: VEREDITO → bloco de veredito; DEFEITOS 1–3 → diagnóstico (cada defeito vira uma anotação com etiqueta curta); ORDEM DE LEITURA PROPOSTA → o clímax numerado sobre a peça boa; CAMADAS → a etiqueta "PODE ESPERAR" na camada 3.
