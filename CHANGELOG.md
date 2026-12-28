# Changelog

Todas as mudanças do ORIGIN, da mais nova para a mais antiga.

## Alpha 1.2.1 (09/12/2026)

Correções do que você achou na 1.2.0, mais o que a nova validação por agentes encontrou.

**O que você achou**

- Agora dá para apagar um save: na tela de espaços, Del (ou Y no controle) e depois Enter. Substituir um espaço ocupado também pede confirmação.
- O "VOLTAR" das Configurações não fica mais em cima do número da versão.
- A segunda memória do Dia 1 não pede mais o raio, que só chega no Dia 2. Agora o Artesão gira uma vela-farol e os espelhos para guiar a luz.
- Perder todas as vidas numa memória não apaga mais o que você pegou: você volta à última lembrança.
- O som não tem mais nenhuma ondulação (vibrato, tremolo ou vozes desafinadas). Inclui as músicas, os efeitos e as trilhas das cutscenes.

**O que a validação achou**

- Memória do Dia 7: dois pontos de retorno ficavam no ar, e o Artesão caía em loop. Agora todo retorno cai em cima de uma laje.
- Memórias dos Dias 3, 4 e 6 também recomeçavam do zero ao perder as vidas; agora continuam.
- Chefe Maré:
  - segurando o F, o raio ficava travado para sempre; agora ele esfria e avisa;
  - dá para mirar sem mouse (analógico direito ou direção do nado).
- Sem-Luz: a área que ele aprende a cobrir tem borda visível. Os dois primeiros chefes recomeçam sem lembrar da tentativa anterior.
- Trocar de janela no meio do jogo pausa.
- Espelhos jogáveis no controle (gatilhos).
- O nome grande do chefe não cobre mais o aviso "Chame Kael".
- Textos do HUD maiores e com sombra.
- Traduções de francês e russo corrigidas.

## Alpha 1.2.0 (08/12/2026)

Rodada de polimento com as skills de acabamento, fases, áudio, interface, visual e balanço.

**Sensação de jogo**

- Aterrissar amassa o Artesão conforme a altura da queda e levanta poeira. Pular também solta poeira.
- Acertar um inimigo, morrer, ferir um chefe e vencer um chefe agora têm uma pausa de impacto curta e um tremor de tela suave.
- A câmera dos Dias ficou mais calma: não sobe e desce a cada pulo, antecipa a direção sem dar tranco e se move igual em qualquer FPS.

**Chefes**

- Mundo-Mistura: apertar todas as teclas em sequência não resolve mais as perguntas finais (errar dá 1,6 s de silêncio). Pulsar com a cor errada faz a luz demorar a voltar.
- Tempestade: as sentinelas não se acumulam mais a cada vez que o chefe reaprende. No Insano, o mergulho do bando avisa um pouco antes e o granizo acompanha a dificuldade.

**Som**

- Os efeitos variam um pouco a cada vez que tocam.
- As músicas foram niveladas no mesmo volume.
- A música abaixa nos momentos grandes (morte, amanhecer, vitória).
- Vento e pios de ambiência nos Dias abertos e no Santuário.
- Os menus têm som ao navegar, confirmar e voltar.

**Configurações e interface**

- Novas opções: tela cheia ou janela, limite de FPS (30/60/120), sincronia vertical, intensidade do tremor (desligado a forte) e clarões reduzidos.
- Botão "Abrir pasta de registros e saves", para mandar o `Player.log` quando algo der errado.
- O número da versão e as dicas da tela ficaram maiores e mais legíveis.

## Alpha 1.1.0 (19/11/2026)

Primeiro parecer de testador (até o Dia 5). 

**Desempenho e estabilidade**

- O jogo trava em 60 FPS; antes rodava sem limite e a placa de vídeo ia a 70%. Fora de foco, cai para 10 FPS.
- O executável usa Direct3D 11 (mais estável que o D3D12 automático).
- Corrigido um erro ao sair de um Dia (inimigos destruídos) e um vazamento da textura do minimapa.

**Chefes**

- Maré Sem Fundo: as ondas não se sobrepõem mais; a abertura de cada anel fica perto da anterior.
- Eclipse: E e T têm recarga (2 s e 1 s), e os guardiões descansam 6 s depois de cada eclipse. As recargas aparecem em volta do personagem.

**Som**

- Novas trilhas do menu, dos 7 Dias, do Santuário e das memórias: com melodia, sem o drone e o coro que soavam como terror.

**Apresentação**

- Créditos refeitos, com agradecimento aos testadores.
- Vídeo final: as pessoas agora andam alternando as pernas.

## Alpha 1.0.0 (11/11/2026)

Primeira versão para testadores.

**Fases**

- Dia 1: na primeira missão secundária, a cutscene agora mostra a rua aberta e o personagem sai por ela; antes ele atravessava a parede.
- O Jardim que Nunca Terminava:
  - Dá para pular de baixo para cima nos canteiros e na plataforma de saída; antes era preciso ir pelo lado.
  - A saída ficou menor e com degraus.
- Berço das Raízes:
  - A 1ª rodada não tem inimigos.
  - A varredura do tronco começa na 2ª rodada.
  - Na 4ª rodada entram sementes que perseguem; o pulso de luz as afasta.
- O vento da Mesa Posta (Dia 7) agora aparece em todos os cenários com vento.

**Chefes**

- Cada chefe tem música própria, com versões de apresentação, luta e vitória, sem vibrato.
- O aprendizado dos chefes ficou mais justo:
  - O limite para o chefe resistir a um golpe depende da dificuldade.
  - Ele esquece aos poucos.
  - A memória que vem do save é reduzida pela metade.
  - Quando o chefe aprende um golpe, há um aviso claro.
- O Eclipse fica como está até chegar o retorno dos testadores.

**Menu**

O fundo do menu inicial é animado e acompanha a história:

- Antes do Dia 3: o Artesão jovem e feliz, com a lanterna.
- Do Dia 3 em diante: mais velho, sentado numa pedra com o cajado, respirando pesado.
- Depois de terminar o jogo: só a lanterna e o cajado.

A versão aparece no canto do menu.
