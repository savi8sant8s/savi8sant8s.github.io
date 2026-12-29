---
layout: single
title: "Banda de Papel: Como Criei Clipes Animados em Papel Recortado 100% por Código"
author: Sávio Santos
excerpt: "Os bastidores técnicos e artísticos do Banda de Papel: como transformamos áudio separado por IA (Demucs) e polígonos em Python numa estética de stop-motion em papel recortado, a virada para clipes com narrativa e personagens expressivos, testes de regressão visual e o que aprendemos passando de 1 milhão de visualizações."
header:
  teaser: /images/banda-de-papel/capa.jpg
---

Entre apps de campeonato e jogos, eu também precisava de um projeto puramente artístico — um lugar onde código servisse para contar histórias com música. Foi assim que nasceu o **[Banda de Papel](https://www.youtube.com/@abandadepapel)** (`@abandadepapel` no Instagram e no YouTube).

A proposta é simples de descrever e viciante de construir: **transformar músicas em clipes verticais animados com estética de papel recortado, desenhados 100% por código em Python** e sincronizados automaticamente com a bateria, o baixo, a guitarra e a voz da música.

![Banner oficial do Banda de Papel com os personagens em palco de papel recortado](/images/banda-de-papel/capa.jpg)

O que começou como um experimento simples cresceu para **mais de 100 cenários sob medida**, passou da marca de **1 milhão de visualizações** nas redes e me ensinou tanto sobre direção de arte e narrativa quanto sobre engenharia de software. Neste post, conto como o motor funciona por dentro e os aprendizados mais legais do caminho.

---

## ✂️ Como Polígonos em Python Viram Stop-Motion em Papel

Não existe Photoshop, After Effects nem banco de sprites prontos no projeto. Cada cenário, árvore, instrumento, carro, fogueira e personagem é desenhado quadro a quadro por uma "caneta de papel" (`Pen`) escrita em **Python + Pillow**, com pilha de transformações geométricas (`translate`, `rotate`, `scale`).

O segredo para código 2D geométrico não ficar com cara de gráfico frio de computador está em quatro imperfeições intencionais:

1. **Borda de papel e sombra projetada:** toda forma recebe um contorno cor de papel creme (`#F1EADC`) e uma sombra suave deslocada logo atrás, criando a ilusão imediata de camadas recortadas com tesoura e coladas umas sobre as outras.
2. **Tremor determinístico (*jitter*):** cada vértice de cada polígono sofre uma pequena variação aleatória amarrada ao número do quadro (`frame * 7919 + n`). Por ser determinística, o mesmo quadro sempre renderiza idêntico — mas de um quadro para o outro o recorte "respira".
3. **Ritmo de 12 FPS:** a animação é desenhada a **12 quadros por segundo** (e exportada a 24 FPS), exatamente o ritmo clássico do *stop-motion* animado "em dois".
4. **Acabamento analógico:** tudo é renderizado em supersampling 2× (2160×3840 reduzido para 1080×1920) e finalizado no `ffmpeg` com grão sutil e vinheta.

![Três clipes reais do Banda de Papel: Belchior, Los Hermanos e Roupa Nova](/images/banda-de-papel/cenas-em-papel.jpg)

---

## 🎵 Quando o Áudio Dirige a Animação

Um clipe só convence quando o movimento responde de verdade à música. Em vez de animar tudo no chute com senoides genéricas, o áudio passa por um pipeline de análise antes de desenhar o primeiro quadro:

```
  Áudio da música
        │
        ├──▶ Demucs (4 faixas: vocals, drums, bass, other)
        │         │
        │         └──▶ librosa: bumbo, caixa, chimbal, baixo, palhetadas e curva de voz
        │
        └──▶ Letra sincronizada (LRCLIB + conferência na voz isolada com Whisper)
                  │
                  ▼
       Motor de cena (Python) ──▶ movimento físico + boca + cortes de câmera + legenda
```

Na prática, cada instrumento extraído vira um sinal de animação:

- **Bumbo e caixa (`kicks` / `snares`):** fazem o chão, o palco ou um veículo quicar no tempo exato da batida.
- **Voz isolada (`vocals`):** controla a abertura da boca do personagem (`boca(t, ctx)`), reagindo à intensidade real do canto — não apenas a um *timer* fixo.
- **Guitarra e baixo (`strums` / `bass_hits`):** movimentam as mãos nos instrumentos e pulsam luzes ou partículas no refrão.

**Um aprendizado prático de áudio:** letras sincronizadas baixadas da internet (como do LRCLIB) frequentemente pertencem a outra versão da música — edição de rádio, remaster ou gravação ao vivo — e chegam fora de sincronia. Passar a faixa de **voz já isolada pelo Demucs** por uma transcrição local com `whisper-cli` resolveu esse problema e permitiu conferir cada verso no tempo exato.

---

## 🎭 A Virada Artística: Da Banda Genérica para Histórias em Papel

Nas primeiras semanas, o projeto funcionava com **cenários genéricos** (caçamba de caminhão, barco no rio, garagem, trem no deserto, show na Lua): você escolhia qualquer música e os quatro músicos de papel entravam lá para tocar.

Era divertido, mas logo percebi o teto disso: depois de três vídeos, a surpresa acabava. O que realmente prendia as pessoas até o último segundo eram os clipes em que **o cenário contava a história daquela música específica**.

O salto definitivo veio ao criar uma nova base de personagens (`CenaBoneco`), inaugurada na homenagem de ***A Viagem***, do Roupa Nova. Em vez de bonecos rígidos apenas segurando instrumentos, os personagens ganharam rosto expressivo (olhar, sobrancelha, sorriso, melancolia) e corpo capaz de sentar, caminhar, abraçar e virar de costas — tudo coreografado em cortes de câmera (`PLAN`, `CAMERAS`, `ELENCO`) sincronizados aos versos.

![Folha de quadros do clipe A Viagem mostrando a narrativa em quatro momentos](/images/banda-de-papel/folha-a-viagem.jpg)

Assistir aos próprios clipes com olhar crítico foi gerando um manual de direção de arte dentro do repositório:

- **Só abre a boca quem canta de verdade naquele verso:** personagens que estão vivendo a história atuam apenas com o olhar, a postura e o gesto.
- **Sem lágrimas:** emoção desenhada com gota caindo do olho fica caricata rápido. A emoção verdadeira veio da paleta de cor, da iluminação, do silêncio visual e do enquadramento.
- **Pesquisar fotos reais antes de desenhar:** nunca chutar cabelo, óculos ou roupa de uma banda. Olhar fotos reais da época (ou atuais, conforme a história) faz o fã reconhecer o artista em meio segundo.
- **História com começo, virada e fim — e loop fechado:** sempre que possível, o último quadro conversa com o primeiro para o vídeo emendar de forma suave quando repete.

---

## ⚙️ Engenharia a Serviço da Criação (Sem Travar o Ritmo)

Quando você quer testar ideias artísticas com frequência, esperar dez minutos para descobrir que um braço ficou desalinhado mata o entusiasmo. Algumas ferramentas pequenas que construí no CLI do projeto mudaram completamente a velocidade de criação:

- **Folha de contatos (`folha`):** em vez de renderizar o vídeo inteiro para revisar, um comando gera em poucos segundos um único JPG com os quadros-chave nos tempos escolhidos. É nessa folha que eu confiro enquadramento, braços (cotovelo no microfone, mão encostando de fato no instrumento) e legibilidade da legenda no topo da tela.
- **Render paralelo com aceleração por hardware:** o vídeo é fatiado em segmentos renderizados em paralelo por múltiplos *workers* e codificado via `h264_videotoolbox` no Mac, levando cerca de **1 minuto** para fechar um clipe vertical completo em 1080×1920.
- **Corte inteligente para YouTube Shorts (`corte`):** o YouTube exige vídeos abaixo de 60 segundos; o comando gera uma versão mais curta automaticamente respeitando quebras de verso e protegendo trechos marcados como essenciais para a história (`--evitar`).
- **Teste de regressão visual (`regress.py`):** com mais de 100 cenas herdando a mesma base (`Pen`, `CenaBoneco`, diretor de câmera), melhorar um detalhe num clipe novo podia quebrar silenciosamente clipes antigos. Passamos a tirar *snapshots* de quadros fixos antes e depois de mexer no motor e comparar as diferenças automaticamente.

---

## 📈 O Que Mais de 1 Milhão de Visualizações Ensinaram

Publicar dezenas de experimentos no Instagram e no YouTube trouxe aprendizados muito claros sobre o que faz um projeto artístico de código encontrar público de verdade:

1. **Emoção e memória afetiva vencem algoritmo:** os clipes que explodiram (passando de 200 mil a 400 mil visualizações cada, como *Last Night on Earth* do Green Day, *Cancer* do My Chemical Romance e *Hotel California* dos Eagles) têm algo em comum — **carga emocional forte e gancho musical reconhecível já no primeiro segundo**. Músicas pop muito saturadas, mesmo famosas, engajaram uma fração disso.
2. **A técnica desaparece quando a história funciona:** quase ninguém comenta sobre `Demucs`, `Pillow` ou `12 FPS` — as pessoas comentam sobre a saudade que a música trouxe, sobre o detalhe de um olhar ou sobre a homenagem no último quadro. Esse é o melhor sinal possível num projeto de *creative coding*.
3. **Um projeto pessoal vira portfólio vivo:** a consistência visual e a capacidade de produzir sob medida acabaram abrindo portas inesperadas — inclusive convites para criar clipes em papel para bandas independentes.

---

## 🎬 Onde Assistir

Os clipes saem no YouTube e no Instagram:

- ▶️ **YouTube:** [@abandadepapel](https://www.youtube.com/@abandadepapel)
- 📸 **Instagram:** [@abandadepapel](https://www.instagram.com/abandadepapel/)

Se quiser sugerir alguma música que merecia virar história em papel recortado, manda lá na DM do [@abandadepapel](https://www.instagram.com/abandadepapel/) ou por [e-mail](mailto:savi8sant8s@gmail.com).
