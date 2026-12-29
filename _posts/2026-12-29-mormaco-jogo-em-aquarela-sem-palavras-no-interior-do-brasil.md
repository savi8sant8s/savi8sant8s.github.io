---
layout: single
title: "Mormaço: Fazendo um Jogo em Aquarela Sem Palavras (Shaders, Pintura por Código e Aprendizados)"
author: Sávio Santos
excerpt: "Os bastidores e aprendizados criando o Mormaço, um jogo 2D de plataforma e quebra-cabeça sem texto ambientado no interior do Brasil: pintura em aquarela gerada em Python, shaders WebGL para dar vida à tinta, integridade conceitual, robôs que testam e tentam trapacear as fases, e o choque de realidade rodando no celular."
header:
  teaser: /images/mormaco/titulo.jpg
---

Depois do [Peteleco Cards](/fiz-um-jogo-de-futebol-de-botao-online/), eu queria explorar um tipo de jogo completamente diferente: uma aventura 2D de plataforma e quebra-cabeça, **sem uma única palavra explicando nada**.

O esqueleto de design veio de *Limbo*: dois botões além das direções, um mundo contínuo sem telas de seleção quebrando o ritmo, e a ideia de que morrer ensina e te devolve para a ação em um segundo. Mas o visual e o clima são o **exato oposto**: em vez de preto, frio e sombrio, tudo é **cor, calor e aquarela sem contorno**, ambientado no interior do Brasil. Daí nasceu o **[Mormaço](https://prancheta.cloud/mormaco/)**.

![Tela de título do Mormaço: menino de chapéu de palha sob um ipê ao amanhecer](/images/mormaco/titulo.jpg)

A premissa se explica nos primeiros cinco segundos sem nenhum texto: ao amanhecer, o menino cochila perto de uma árvore enquanto o bezerro puxa a corda três vezes, arrebenta, pula um tronco caído e vai embora. O menino acorda e passa o dia inteiro — do amanhecer à noite de lua cheia — seguindo o som do chocalho pelo pasto, pelo rio, pelo bambuzal, pela mangueira e pelo cerrado à noite.

Neste artigo, conto como a arte em aquarela é pintada por código, os erros que fizeram o jogo parecer "genérico" no começo, como testamos os quebra-cabeças com robôs que tentam trapacear e o choque de realidade quando colocamos a demo para rodar em um Android modesto.

---

## 🎨 Aquarela Sem Contorno Gerada por Código (Python + Shaders WebGL)

Eu sou engenheiro de software, não ilustrador. Montar um jogo contemplativo misturando pacotes de sprites prontos quase sempre quebra a coerência visual. A saída foi tratar a pintura como engenharia: criamos um **pintor procedural em Python** (`NumPy` + `SciPy` + `Pillow`) e demos movimento à pintura usando **shaders WebGL próprios**.

O fluxo funciona em duas pontas:

```
  Dados da fase (terreno, buracos, flora)
          │
          ├──▶ Pintor em Python (NumPy/SciPy/PIL) ──▶ Camadas em paralaxe (céu, serra, ação, frente)
          │                                                       │
          └──▶ Motor do jogo (física em passo fixo) ──────────────┴──▶ Shaders WebGL (tinta viva, vento, água, mormaço)
```

No pintor em Python, cada elemento nasce de curvas suaves (*splines*), tem a silhueta deformada por ruído orgânico, ganha halo de pigmento escorrido, escurecimento de borda seca e textura de papel — **sem contorno preto e sem cinza puro** (toda sombra é uma cor mais funda: roxo, azul ou vinho). Como o pintor lê o mesmo arquivo de terreno usado pela física, o chão pintado sempre bate com o chão onde o menino pisa.

![Fase da Mangueira ao pôr do sol: aquarela sem contorno com cores quentes](/images/mormaco/mangueira.jpg)

Mas pintura parada ainda parece slide. Quem dá vida ao quadro são os shaders no navegador:

- **Uma tinta só (`tinta()`):** cenário, objetos interativos, bichos e o próprio menino passam pela mesma função de granulação de pigmento e borda de água seca. Isso evitou o efeito "adesivo colado por cima do fundo".
- **Tinta viva:** a borda das manchas treme de leve a 8 quadros por segundo, lembrando animação feita à mão.
- **Mormaço, vento e água:** perto do chão o ar ondula com o calor (forte ao meio-dia, zero à noite); o vento inclina capim e bambus em ondas; e a água reflete o cenário borrado com ondulação própria.
- **Contraste testado em preto e branco:** a regra de leitura visual é simples — o **chapéu amarelo** é sempre a coisa mais clara e legível perto do menino. Se o jogo vira preto e branco (ou encolhe para 480×270) e o menino some na cena, a pintura está errada.

---

## 🧭 O Maior Aprendizado Criativo: Sair do "Jogo Genérico"

A primeira versão jogável já tinha pulo, aquarela e fases funcionando. Mesmo assim, quando olhei com calma para a tela, alguma coisa incomodava: **ainda parecia um jogo genérico com filtro bonito**. Tinha buracos quadrados demais no chão, árvores sem identidade, obstáculos soltos e até um desafio com enxame de abelhas e fumaça que ficou feio e confuso. No som, um chiado contínuo de vento fazia parecer que estava chovendo o tempo todo.

A virada veio quando escrevemos uma regra dura de **integridade conceitual**:

> *O menino é feito de tinta e o mundo responde como um lugar de verdade. O que não existiria no interior do Brasil não entra.*

Essa única frase guiou uma revisão inteira nas cinco fases:

- **Árvore tem nome:** saíram árvores genéricas e entraram **ipê, buriti, embaúba, paineira, ingá, cajueiro, mandacaru** e **bambu**, cada uma pintada com sua própria estrutura de copa e tronco.
- **Buraco tem história e avisa antes:** buraco seguro tem fundo visível, capim e rampa para sair; buraco mortal mostra o motivo antes de você pisar (voçoroca, formigueiro com fila de saúvas carregando pétalas de ipê, cacimba funda, água escura).
- **Barreira em perspectiva:** cerca e cancela não são um risco vertical 2D no meio do caminho — elas vêm do fundo, cruzam a linha do menino e terminam na frente da câmera.
- **Som que vem de alguém:** arrancamos o chiado contínuo de vento. Cada som precisa ter dono na cena: galo longe e bem-te-vi ao amanhecer, cigarra e sapo perto do rio, bambu batendo no vento — e o silêncio repentino de todos os bichos quando a onça está por perto.
- **Cortar sem dó:** o desafio das abelhas com fumaça e a madeira girando no rio foram removidos por completo. Menos mecânicas, mais coerência.

![Ipê rosa, cerca em perspectiva e bezerro no início da jornada](/images/mormaco/ipe-cancela.jpg)

---

## 🐾 Bichos Não São Inimigos (e Ensinar Sem Texto)

Sem tutorial escrito, o próprio mundo precisa ensinar o jogador. Isso moldou tanto os controles quanto o comportamento dos animais.

### Regras dos bichos

Nenhum bicho é "monstro" e nenhum bicho morre. Cada um segue **uma regra simples da espécie** — o jogador aprende o bicho, não um truque artificial de fase:

| Bicho | Regra natural | Como vira parte do quebra-cabeça |
|---|---|---|
| **Jacaré** | Vai até qualquer barulho na água | Um estrondo na água no lugar certo abre passagem |
| **Tucano** | Só pousa em bambu firme | Mostra sem dizer uma palavra qual bambu aguenta peso |
| **Queixadas** | Vão em bando atrás de manga caída | Ajudam a tirar a onça do caminho |
| **Onça** | Persegue quem vê, mas não cabe em fresta nem anda em galho fino | O perigo vira ferramenta quando você conduz onde ela pisa |
| **Lobo-guará** | Tímido: foge de quem corre, se aproxima pela fruta-do-lobo | Parece ameaça à noite, mas na verdade guia pelo chão seguro |

![Fase do Rio: o menino atravessando de canoa com reflexo em aquarela](/images/mormaco/rio.jpg)

![Fase da Noite: lua cheia no cerrado com o lobo-guará e a fruta-do-lobo](/images/mormaco/noite-lobo.jpg)

### Controles mínimos e dicas que respeitam o jogador

- **Dois botões além das direções:** *pular* e *agir* (mais *abaixar* para baixo). Empurrar, puxar, pegar, escalar e abrir cancela usam o mesmo botão. Se uma ideia de desafio exige um terceiro botão, ela não entra.
- **Morrer vira tinta — e vira pista:** quando erra, o menino se desmancha numa mancha da cor da roupa, o chapéu cai por último e em até 1,5 segundo ele se pinta de novo no último ponto seguro. A **mancha fica** no lugar onde ele morreu até passar do trecho. Quem cai duas vezes no mesmo lugar enxerga a própria marca no chão.
- **Parar para olhar:** ficar 2 segundos parado abaixa o mormaço em volta do menino e deixa mais nítido o que pode ser usado. Quem trava, naturalmente para — e descobre a ajuda sozinho.
- **Ícone só quando precisa:** nenhum aviso de tecla no começo da fase. O desenho nu do botão (teclado, controle ou toque) só aparece se o jogador realmente hesitar diante de uma interação nova, e desaparece assim que ele usa.
- **Perdão no pulo:** tudo é medido em escala real (`100 px = 1 m`; menino com `1,30 m`; pulo de `1,10 m` de altura por `2,45 m` de distância), com *coyote time* de 90 ms (pular logo após sair da beirada ainda conta) e *jump buffer* de 110 ms (apertar pular um instante antes de tocar o chão já emenda o próximo salto).

---

## 🤖 Robôs que Jogam as Fases (e Tentam Trapacear)

Toda a demo jogável foi construída em **JavaScript puro** no protótipo — zero espera de build para testar uma mudança no pulo ou num quebra-cabeça, com cada fase isolada em arquivos próprios (dados do terreno, regras, cena e teste).

Mas mexer na física de um jogo de plataforma é perigoso: aumentar 5% na altura do pulo pode quebrar um puzzle lá na fase 4 sem você perceber. Por isso criamos dois tipos de teste automatizado em Node.js:

1. **Robôs de solução (`teste.cjs`):** cada uma das cinco fases (Prólogo, Rio, Bambuzal, Mangueira e Noite) tem um robô que joga o percurso inteiro enviando entradas reais (andar, abaixar, pular, agir) e verifica se todos os desafios continuam solucionáveis.
2. **Robô "fura-fase" (`fura.cjs`):** tenta passar por cima de cada obstáculo **só pulando** — inclusive usando o **pulo duplo**. Foi esse teste que calibrou o pulo duplo: ele dá 0,30 m extras para corrigir o pouso, mas quase nenhum avanço horizontal, garantindo que não dê para "furar" cercas e valetas ignorando o quebra-cabeça.

Como bônus, os mesmos scripts que controlam o menino nos testes também são usados com Playwright para gravar capturas e cenas de divulgação de forma reproduzível.

---

## 📱 O Choque de Realidade no Celular

No computador de desenvolvimento, a demo rodava liso em 1920×1080. O balde de água fria veio quando testamos em um **Android real mais modesto**: o jogo engasgava, sobravam faixas pretas nas telas mais largas de celular e a tela de carregamento destoava totalmente da arte.

Esse teste real rendeu uma rodada inteira de polimento técnico:

- **Memória de vídeo sob dieta:** só a fase atual fica residente na GPU; a próxima começa a carregar na metade do caminho. As imagens de camada são fatiadas em blocos de 64×64 px descartando áreas vazias, e o ruído da aquarela passou a vir de uma textura pronta em vez de cálculo pesado por pixel.
- **Nitidez adaptativa:** o jogo inicia em 720 linhas no celular (e 1080 no desktop) e reduz a escala automaticamente se o FPS cair, salvando o ajuste no aparelho.
- **Tela cheia sem faixas:** o motor deixou de assumir `1920×1080` fixo e passou a adaptar a largura visível à proporção do aparelho (de 1440 a 2520 em altura fixa de 1080).
- **Toque invisível e limpo:** os controles na tela (alavanca virtual onde o dedo esquerdo encosta + dois botões desenhados à direita) só aparecem para quem joga no toque, com tela cheia deitada e tela de loading em aquarela.

---

## 🧪 Validar Antes de Gastar Meses

O aprendizado mais importante — que trouxe também de outros projetos — é **não passar um ano construindo um jogo completo no escuro** nem sair pagando taxa de loja por impulso.

Em vez disso, colocamos a **demo gratuita do primeiro dia** (as 5 fases completas) rodando direto no navegador e no celular, e definimos uma régua fria antes de decidir pelos outros atos e pela página na Steam:

1. **Teste presencial sem falar nada:** colocar pessoas para jogar na minha frente sem dar uma única dica verbal. Se precisarem perguntar "o que eu faço aqui?", o design sem texto ainda precisa de ajuste.
2. **Qualidade na divulgação:** os primeiros vídeos curtos que gravamos saíram com baixa nitidez e não fizeram jus à aquarela — foi preciso refazer o pipeline de captura em resolução maior e com música própria.
3. **Sinal real de interesse:** acompanhar se as pessoas terminam a demo e pedem o jogo completo antes de comprometer meses na produção dos próximos biomas (Brejo, Pedreira, Seca e Tempestade).

---

## 🎮 Jogue a Demo

A demo do Mormaço é gratuita e roda direto no navegador, no computador ou no celular (com teclado, controle ou toque):

🔗 **[prancheta.cloud/mormaco](https://prancheta.cloud/mormaco/)**

📸 Bastidores e novidades no Instagram: **[@mormacogame](https://www.instagram.com/mormacogame/)**

Se jogar, manda uma mensagem no [@mormacogame](https://www.instagram.com/mormacogame/) ou por [e-mail](mailto:savi8sant8s@gmail.com) contando até onde você foi — e principalmente **em qual parte travou**. Num jogo sem nenhuma palavra, saber onde alguém ficou parado vale ouro.
