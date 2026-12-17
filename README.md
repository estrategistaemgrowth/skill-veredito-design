# Veredito de Design (skill para Claude)

Skill que ensina o Claude a dizer por que uma arte não vende e a entregar a versão corrigida. Também roteiriza reels de "esse é ruim, esse é bom", o formato de vídeo que mais ensina design para quem não é designer.

Funciona com post, carrossel, anúncio estático, banner, capa, hero de landing page e até mensagem de WhatsApp.

## Os seis fundamentos

A peça boa passa nos seis:

1. **Protagonista único:** um elemento manda (headline, foto ou preço). Se tudo grita, nada é lido.
2. **Ordem de leitura definida:** dá para numerar o caminho do olho de 1 a N.
3. **Contraste de peso:** o protagonista é bem maior ou mais forte que o resto.
4. **Imagem que conecta com quem compra:** foto natural, do público real, na luz real do uso.
5. **Corte de excesso:** efeito sem função sai (neon, degradê, ícone, selo).
6. **Camadas de prioridade:** o que a pessoa não pode perder, o que ela escaneia depois e o que pode esperar.

"Feito por IA" não é defeito. Defeito é fundamento quebrado, com ou sem IA.

## Dois modos

| Você pede | A skill entrega |
|---|---|
| "Por que essa arte está ruim?" | Laudo com cada defeito nomeado, onde ele está na peça e o que ele custa na venda |
| "Corrige essa arte" / "cria um criativo com hierarquia" | A peça nova seguindo os seis fundamentos |
| "Roteiro de reel ruim vs bom" | Roteiro com mapa de tempo, texto que aparece na tela acompanhando a fala e checklist antes de publicar |
| "Monta um agente de IA de design" | Prompt pronto para um GPT ou agente que já cria peças com hierarquia |

## Como instalar

**Claude Code** (todos os projetos):
```bash
git clone https://github.com/estrategistaemgrowth/skill-veredito-design.git
cp -r skill-veredito-design/veredito-design ~/.claude/skills/
```

Só num projeto: copie a pasta `veredito-design` para `.claude/skills/` dentro do projeto.

**Claude.ai / app do Claude:** compacte a pasta `veredito-design` em `.zip` e envie na área de Skills das configurações.

## Como usar

Mande a arte (imagem ou link) e peça, por exemplo:
- "Analisa esse design"
- "Por que esse anúncio não chama atenção?"
- "Corrige essa arte mantendo a oferta"
- "Faz um roteiro de reel comparando essas duas artes"

## Estrutura

```
veredito-design/
├── SKILL.md                         os seis fundamentos e qual modo usar
└── references/
    ├── fundamentos-design.md        testes de cada fundamento, laudo, receita de peça nova e prompt de agente
    └── formato-video.md             mapa de tempo, anotação na tela, gravação, edição e checklist do reel
```

## Autor

**Robson Fernandes**, estrategista em growth marketing e agentes de IA. Estruturo o comercial de empresas e coloco agentes de IA para trabalhar no time.

- Site: [estrategistaemgrowth.com](https://estrategistaemgrowth.com/)
- LinkedIn: [linkedin.com/in/estrategistaemgrowth](https://www.linkedin.com/in/estrategistaemgrowth)
- Instagram: [@estrategistaemgrowth](https://www.instagram.com/estrategistaemgrowth/)

## Licença

MIT
