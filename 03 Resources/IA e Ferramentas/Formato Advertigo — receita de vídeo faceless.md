# Formato Advertigo: receita de vídeo faceless

O que aprendemos medindo o @advertigo_ (Jeevan, Advertigo Design) em 20 vídeos, errando cinco versões de um vídeo nosso e replicando dois vídeos dele quadro a quadro. A referência é formato, ritmo e motion. A cara do vídeo é sempre a do brandbook do projeto, nunca a dele.

As skills que guardam este método para uso nas conversas são `faceless_video_copy`, `storyboard_faceless` e `motion_e_edicao`, em `~/workspace/custom-skills/`. Os estudos completos, com todas as medições, estão linkados no fim desta nota.

## A ideia central

Ele não move quase nada. A cena de texto é repouso absoluto, e toda a suavidade se concentra em dois lugares: o reveal longo e desenhado e o assentamento com cauda. O que pareceria duro, ele resolve com edição, não com curva: diagrama entra completo por corte seco, inserts trocam em corte de 1 frame, e o corte funciona porque cai sobre a fala que nomeia o insert. Nosso erro histórico foi o contrário: distribuir movimento decorativo (push-in, drift, pulso) com curvas padrão e economizar exatamente onde ele investe tudo.

## Receita

### Narração

- Velocidade alvo: **150 a 175 palavras por minuto** no total. Abaixo de 140 já é outro formato.
- Frases de 6 a 14 palavras. Definições são as mais curtas (6 a 8) e as mais fortes do vídeo.
- Pausa entre frases é pontuação: 0,1s a 0,5s. Pausa acima de 0,6s só marca virada de bloco. Nada de grade fixa de pausas.
- Primeira palavra em 0,0s, junto com o reveal do título. A última frase termina 4s a 5s antes do fim; o cartão final segura sem voz, com conteúdo em movimento.
- Arco de energia de ~6 dB: conceito alto, case ~3 a 4 dB mais baixo e íntimo, síntese e CTA altos de novo. Ênfase cai na palavra da definição, do contraste, nos números e nos nomes, nunca por acaso da sintaxe.
- Leito musical contínuo e discreto sob tudo: silêncio verdadeiro é ~0,5% do vídeo.
- Master: **-14,3 LUFS**, true peak entre -0,2 e -0,9 dB.

### Copy

- Primeira frase com no máximo ~10 palavras, numa de quatro plantas: pergunta de definição, pergunta de diferença, "vamos corrigir isto", tese de contraste. O contraste precisa estar nomeado até a segunda frase.
- Espinha: pergunta ou tese, definição em par espelhado (um lado por frase), exemplos famosos em tríade com a mesma planta de frase, case próprio só depois da metade, síntese citável, CTA.
- Viradas anunciadas por conectivos fixos: porque, por exemplo, então, mas.
- Síntese é afirmação repetível, com torção de posse ou consequência. Pergunta de reflexão não substitui a síntese.
- CTA falado em três frases curtas: pergunta de desejo, ação, assinatura. A tela pode guardar a forma canônica da oferta enquanto a fala usa a forma natural; a ação e o destino são os mesmos.
- Ressalva sobre um fato vai para a tela ou para a legenda do post, nunca para o meio da frase de prova.

### Tela e edição

- Texto na tela é o esqueleto (pergunta, definições, bullets, diagrama), nunca a transcrição da fala. Sem legenda corrida.
- Todo elemento entra **com** a frase que o nomeia, tolerância de ~0,3s. Nada entra antes de ser nomeado, nada entra depois que a fala mudou de assunto.
- Inserts reais e reconhecíveis, em tela cheia: exemplo citado sem aparecer é erro. Montagem rápida a 1,0-1,2s por insert; insert como prova, 2s a 4s.
- Cortes em fronteira de frase: 7 a 18 por minuto conforme o formato. Primeiro terço construído e lento, segundo terço em montagem, fim desacelerado: o plano mais longo do vídeo é o cartão final.
- Conteúdo ocupa o quadro inteiro. Título na faixa central (0,42 a 0,54 da altura). Cena com mais de ~35% de fundo vazio contíguo está errada.
- Um protagonista por cena: o elemento de tensão é o maior elemento do quadro.
- Marca do projeto entra como assinatura (abertura ou cartão), nunca como cabeçalho repetido em todas as cenas. Elemento idêntico no topo de toda cena é template, não formato.

### Motion

- Parâmetros nomeados, medidos nele: `reveal-titulo` (varredura de blur esquerda para direita, 2,4s a 2,8s, sem escala), `reveal-bullet` (blur-to-sharp de 0,4s a 0,6s; o intervalo entre bullets é a duração da frase que nomeia cada um), `split-titulo-colunas` (título se parte com aberração cromática e vira os cabeçalhos, ~0,25s, com whoosh), `insert-corte` (corte duro), `diagrama-corte-zoom` (diagrama entra completo por corte, segura 3s a 4,5s parado, zoom lento de leitura), `cartao-scroll` (reveal linha a linha, telefone rolando sem parar, cartão de 7,5s a 11s), `repouso-estatico` (cena parada entre eventos, teto de 2s a 4s sem evento novo).
- Nenhum parâmetro anda em linear. Cada parâmetro tem sua curva, e os parâmetros do mesmo elemento são defasados de 2 a 5 frames entre si. Não é só o blur: posição, escala, opacidade e desenho seguem a mesma regra.
- Chegada é assimétrica: lança rápido, assenta longo. Overshoot só em elemento gráfico (carimbo, número), até ~4%; nunca em texto corrido, rotação ou blur.
- Blur temporal de verdade: o frame é média no tempo (obturador de 180°), não instante congelado. Sem isso, movimento rápido vira strobing mesmo a 60fps.
- Processo: animatic, blocking em stepped (poses sem easing), breakdowns, spline com as curvas, overshoot e settle por último. As curvas são a última passada, e é onde o tempo de produção mora.

## QA e QC

- **QA (garantia da qualidade)** é o processo que evita o erro nascer: skills, biblioteca de curvas, storyboard em camadas, medição prévia da referência, aprovações em etapas. Age durante a produção.
- **QC (controle da qualidade)** é a inspeção do produto pronto: extrair frames, medir e comparar o render final. Age no fim, e roda **antes** de entregar. Quem assiste não é o QC.
- QC medido, sem exceção: WPM da narração, % de silêncio, LUFS e true peak, cortes detectados por minuto, energia por bloco, specs do arquivo. Nenhum número entra em relatório sem medição no arquivo final.
- Auditoria de texto: todo texto em tela conferido caractere a caractere no frame assentado, incluindo a **numeração** de títulos em sequência. Foi assim que escapou um "Moodboard 2" onde o correto era "Moodboard 3".

## Erros que já cometemos (e a correção de cada um)

Da autocrítica das cinco versões reprovadas do vídeo da Stagwell:

1. **Quadro vazio:** conteúdo no terço superior e 50-60% de fundo vazio. Correção: conteúdo ocupa o quadro; título na faixa central.
2. **Narração lenta, pausada e plana:** 120 WPM, 17,3% de silêncio, energia variando 1 dB. Correção: medir WPM, silêncio e energia por bloco antes de animar.
3. **Sem montagem de inserts reais:** 2 cortes em 86s e prova em miniatura. Correção: metade texto construído, metade imagem real em tela cheia; insert de prova com pelo menos ~60% da altura do quadro.
4. **Sem leito sonoro e master baixo:** -16,9 LUFS contra -14,3 dele. Correção: leito e master são receita, não acabamento opcional.
5. **Corrigir só o último erro apontado:** cada versão consertava a reprovação anterior e herdava todo o resto. Correção: antes de qualquer versão nova, comparação completa contra a receita inteira.

Dos reparos das réplicas (medir a referência antes de desenhar resolveu a capacidade; estes foram os defeitos finos):

- **Tarjas pretas:** retângulos estáticos pintados sobre a referência para cobrir o texto dela apareceram quando o fundo se moveu atrás. Correção: cobertura só dentro da caixa de tinta de cada linha, com o fundo conferido limpo durante toda a janela.
- **Linha sobreposta:** altura de linha errada no render (97px contra 68px medidos) fundiu duas linhas. Correção: diagramação medida em pixels e conferida no frame assentado, desvio máximo de 1px.
- **Animação que recomeça:** o texto original vazava por frames, era apagado de uma vez e a nossa linha animava de novo do zero. Correção: o gate que apaga cada linha entra **antes** do início real dela, medido por energia de borda.
- **Sequência em etapas estanques:** nossas linhas entravam uma depois da outra, parando entre elas. A dele é fluxo contínuo com sobreposição: a linha seguinte começa centésimos depois da anterior, com a cauda de blur da anterior ainda relaxando, e o fundo (telefone rolando) nunca para.
- **Numeração trocada:** "Moodboard 2" onde era "Moodboard 3", erro do próprio original que reproduzimos sem auditar. Correção: auditoria de numeração entra no QC.

## Ferramenta

Até aqui, tudo foi feito 100% em código (desenho frame a frame + ffmpeg), sem editor ou motor de animação: curvas, springs e blur temporal reimplementados na mão. Em 26/12/2026 entrou em teste uma prova de conceito com o Remotion sobre o mesmo cartão final das réplicas. A decisão de migrar, usar híbrido ou ficar no código será tomada pelo resultado dessa prova comparada, não por teoria.

## Arquivos completos

- Análise dos 20 vídeos (narração, copy, edição, motion): `~/workspace/research/advertigo-analise-completa.md`
- Estudo visual, de copy e de CTA (10 reels): `~/workspace/research/advertigo-estudo.md`
- Estudo de animação (20 reels): `~/workspace/research/advertigo-animacao-estudo.md`
- Mapeamento fino de motion, elemento a elemento: `~/workspace/research/advertigo-animacao-elementos.md`
- Autocrítica das nossas versões: `~/workspace/research/v5-autocritica-advertigo.md`
- Estudo de motion design, edição e ferramentas: `~/workspace/research/motion-design-estudo.md`
- Réplicas e tabelas de desvios: `~/workspace/your_files/advertigo-replica/` e `~/workspace/your_files/advertigo-replica-2/`
- Nota irmã de método visual: [[Direção visual para imagem e vídeo]]
