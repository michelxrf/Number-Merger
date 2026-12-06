# Number Merge — Documentação do Estado Atual

> Última atualização: 2026-12-06  
> Projeto: `D:\Projects\Number Merger`  
> Unity: `6000.3.10f1`  
> Último commit incluído: `d39238a fixed bug` (versão de build `0.8`, com uma alteração ainda não commitada em `GameOverScreen.cs`, descrita na seção 16)

## Sumário

1. [Visão geral](#1-visão-geral)
2. [Estado atual](#2-estado-atual)
3. [Tecnologias e configuração](#3-tecnologias-e-configuração)
4. [Estrutura de arquivos](#4-estrutura-de-arquivos)
5. [Arquitetura](#5-arquitetura)
6. [Regras do jogo](#6-regras-do-jogo)
7. [Fluxo de uma jogada](#7-fluxo-de-uma-jogada)
8. [Persistência](#8-persistência)
9. [Implementação por parte](#9-implementação-por-parte)
10. [Cena e layout](#10-cena-e-layout)
11. [Input e animações](#11-input-e-animações)
12. [Como executar e testar](#12-como-executar-e-testar)
13. [Verificações realizadas](#13-verificações-realizadas)
14. [Limitações e próximos passos](#14-limitações-e-próximos-passos)
15. [Referência rápida](#15-referência-rápida)
16. [Mudanças desde a versão anterior](#16-mudanças-desde-a-versão-anterior)

## 1. Visão geral

**Number Merge** é um protótipo de jogo de combinação de números em um tabuleiro vertical. O jogador recebe peças de valor `2` ou maior (conforme o estado do tabuleiro), escolhe uma coluna arrastando o ponteiro e solta a peça. Peças iguais adjacentes se combinam, geram uma peça maior e podem iniciar cascatas.

O estado atual é um **protótipo jogável**, com:

- Tabuleiro de 5 colunas e 7 linhas visíveis, mais uma linha de overflow.
- Geração de peças adaptativa à pressão do tabuleiro, com pesos e temperatura configuráveis em um único arquivo.
- Combinação por vizinhança ortogonal, com cascatas e gravidade.
- Combos: contagem de combinações encadeadas em uma jogada, com tela de resultado (`NNx`) e sons com pitch crescente (ver seção 6, “Combos e cadeias”).
- Pontuação e recorde, ambos persistidos com `PlayerPrefs`, com texto flutuante “+N” a cada combinação.
- Retomada da partida em andamento ao reabrir o jogo.
- Tela de game over com reinício, reviver e anúncio recompensado.
- Desfazer a última jogada (Undo) e destruição manual de peças (Destroy), com recarga por anúncio.
- Tela de abertura (`Splash`) que carrega o jogo.
- Menu de pausa com controles de volume de música e efeitos, reinício e continuar.
- Localização em português (Brasil), espanhol e inglês, com botão de troca de idioma.
- Overlay de debug (tecla F12).
- Música de fundo via `AudioManager`.

Não existe cena de menu principal. O fluxo é `Splash` → `Gameplay`.

## 2. Estado atual

### Funciona

- Inserção na célula vazia mais baixa da coluna.
- Rejeição de coluna cheia (a peça atual não é consumida).
- Combinação de 2 a 5 peças iguais adjacentes, com resultado limitado ao teto de combinação (`MergeCeilingValue`, padrão `8192`, asset atual `16384`).
- Prioridade por maior número de vizinhos iguais; empate resolvido aleatoriamente.
- Gravidade e múltiplas cascatas, com proteções contra progresso inválido, ciclos e loops longos.
- Geração de peças: elegibilidade e probabilidades base em `SpawnTable`, ajustadas pela pressão do tabuleiro (ver seção 6).
- Fila de duas peças sempre visível: atual (centro) e próxima (canto).
- Prévia da peça atual acompanhando a coluna escolhida durante o arraste.
- Pontuação somando o valor resultante de cada combinação.
- Contador de combos por jogada, com tela de resultado “NNx” no centro da tela (a partir de 2 combinações na jogada, com o asset atual).
- Vibração ao mostrar a tela de combo, com duração crescente por combo (`Haptics`, seção 9.15).
- Som de cada combinação em cadeia com pitch crescente, e som de combo com pitch crescente na tela de resultado.
- Recorde persistido em `PlayerPrefs`.
- Salvamento da partida após cada jogada válida; retomada ao abrir o jogo.
- Game over quando uma coluna fica com 8 peças. O save não é apagado: continua no estado anterior à jogada que causou o game over.
- Tela de game over com pontos, recorde, botão “Novo Jogo” e botão “Reviver” (ver seção 9.16). O reviver fica disponível quando há anúncio carregado.
- Reviver: remove peças aleatórias do tabuleiro e continua a partida. Cada jogador começa com 1 reviver. Revive a partir do game over só é concedido pela recompensa do anúncio.
- Efeito visual de pétalas e piscada vermelha nas peças removidas (reviver e Destroy).
- Undo: desfaz a última jogada, com 5 usos por instalação (ver seção 9.17).
- Destroy: remove peças manualmente, com 1 uso por instalação (ver seção 9.18).
- Recarga por anúncio recompensado de Undo e Destroy, após 30 jogadas (ver seção 9.19), com feedback visual (pétalas e pulso no botão) e sonoro.
- Anúncio recompensado (LevelPlay) no reviver e nas recargas (ver seção 9.20).
- Texto flutuante “+N” que sai do painel de pontuação a cada combinação (ver seção 9.21).
- Recorde e pontuação com pulso visual ao subir, e formatação de milhar por cultura.
- Tela de abertura `Splash`, que carrega `Gameplay` (ver seção 9.22).
- Pausa com fade in/out, controles de volume (música e efeitos), e reinício que também restaura os revives, undo e destroy.
- Localização em três idiomas, com botão de troca (ver seção 9.23).
- Bloqueio de input sobre botões e painéis, para que toques neles não iniciem uma jogada (ver seção 9.24).
- Overlay de debug (F12) com fechar, reiniciar e limpar dados.
- Música de fundo tocada pelo `AudioManager` (persistente entre cenas).
- Fundo em tela cheia (`FullscreenBackground`) com ajuste "cover".
- Build Settings: `Splash` (índice 0) e `Gameplay` (índice 1).

### Pendente ou não implementado

- Efeito sonoro de game over (`SfxId.GameOver`) é tocado pela `GameOverScreen`. O clipe `_gameOver` existe em `SfxLibrary.asset`, mas precisa ser conferido ao ouvir.
- Formatos de anúncio intersticial e banner: o `AdsManager` tem só o recompensado ligado. Os outros formatos estão apenas mencionados em comentário.
- Tipo de peça "bad tile": o campo `BadTileSprite` existe no tema, mas a mecânica não foi implementada.
- Modo de anúncios de teste ligado por padrão (`_useTestAds` = true, vale em todas as builds). Antes de publicar, desligar (seção 9.20).
- Teste automatizado do caminho real de toque no Editor.
- Testes automatizados para os demais sistemas de lógica. A cobertura atual cobre geração de peças, combos, reviver, destruição, undo, recarga, localização e texto de pontuação (ver seção 13).
- Ajuste definitivo de responsividade e orientação.


## 3. Tecnologias e configuração

| Item | Configuração |
|---|---|
| Unity | `6000.3.10f1` |
| Render pipeline | URP 2D |
| UI | uGUI 2.0 com TextMeshPro (`TMP_Text`) |
| Fonte | `ShadowsIntoLight-Regular SDF` |
| Input | Input System (leitura direta de `Pointer.current` e `Keyboard.current`) |
| `activeInputHandler` | `1` (Input System apenas) |
| Canvas | Overlay |
| Referência do CanvasScaler | `1080×1920`, match `0.5` (valor anterior, não reverificado) |
| Áudio | `AudioMixer` com grupos Music, Sfx e Ui |
| Animações | LeanTween em `Assets/LeanTween` |
| Assembly | Sem `.asmdef`; código do jogo em `Assembly-CSharp` |
| Namespaces | `NumberMerge.Gameplay`, `NumberMerge.Managers`, `NumberMerge.Save`, `NumberMerge.UI`, `NumberMerge.Audio` |
| Testes | Testes EditMode próprios em `Assets/!/Tests/Editor` (Unity Test Framework), 72 deles para a geração de peças (ver seção 12) |
| Vibração | `Haptics` (Android via `Vibrator`, duração exata; outras plataformas via `Handheld.Vibrate`, duração fixa do sistema) |

Observação: a referência do CanvasScaler é retrato (`1080×1920`), mas o layout foi montado e verificado em landscape (`1920×1080`). Se o alvo final for retrato, o layout precisa ser revisto.

## 4. Estrutura de arquivos

```text
Assets/
  !/
    Audio/
      BGM/                  Música de fundo
      SFX/                  recharge.wav (som de recarga), tile click.mp3 (ainda não utilizado)
      MainMixer.mixer       AudioMixer com os grupos Music, Sfx e Ui
    Fonts/                  ShadowsIntoLight (TTF e SDF)
    Icon/                   Ícones
    Prefabs/
      Tile.prefab           Prefab base do tile
      UI/DebugScreen.prefab Overlay de debug
    Localization/           Tabelas e locales (inglês, espanhol, português-BR)
    Scenes/
      Gameplay.unity        Cena jogável
      Splash.unity          Tela de abertura (primeira cena do build)
    Scripts/
      Ads/
        AdsManager.cs, RewardedAdService.cs
      Audio/
        AudioManager.cs, SfxLibrary.cs (ScriptableObject)
      Gameplay/
        BoardController.cs, BoardModel.cs, BoardPosition.cs, BoardSnapshot.cs,
        CascadeResolver.cs, CascadeResult.cs, CascadeStep.cs,
        MergeMath.cs, MergeOutcome.cs, MergeResolver.cs, MoveResult.cs,
        RandomSource.cs, SpawnTable.cs,
        PieceGenerator.cs, PieceGenerationSettings.cs, BoardPressureCalculator.cs,
        PieceDifficultyEvaluator.cs, CandidateSelection.cs, PieceGenerationDecision.cs,
        PieceGenerationConfig.cs (ScriptableObject),
        ReviveSelection.cs, ReviveConfig.cs (ScriptableObject), DestructionResult.cs,
        DestroyConfig.cs, RechargeConfig.cs, UndoConfig.cs (ScriptableObjects)
      Localization/
        LanguageManager.cs
      Managers/
        ScoreService.cs, ComboCounter.cs, Haptics.cs
      Save/
        BoardState.cs, SaveSystem.cs
      UI/
        BoardView.cs, BoardViewConfig.cs (ScriptableObject), ComboResultConfig.cs (ScriptableObject),
        ComboResultScreen.cs, DebugScreen.cs, FullscreenBackground.cs, GameOverScreen.cs,
        GameplayScreen.cs, PauseMenu.cs, OverlayFade.cs, PieceQueueView.cs, TileTheme.cs, TileView.cs,
        ScoreFloater.cs, ScoreFloatConfig.cs (ScriptableObject), ScoreDisplayCounter.cs,
        ScorePulse.cs, ScoreFormatter.cs, AdIconTilt.cs, UiText.cs, LocalizedUiRefresher.cs,
        LanguageSwitcher.cs, UiInputBlocker.cs, PowerupRechargeFeedback.cs
    Data/
      BoardViewConfig.asset  Layout e durações de animação do tabuleiro (ScriptableObject)
    Prefabs/
      AdsManager.prefab, AudioManager.prefab, Tile.prefab, TilePetalBurst.prefab (efeito do reviver e do Destroy),
      UI/ScoreFloater.prefab, UI/DebugScreen.prefab
    Settings/
      PieceGenerationConfig.asset  Balanceamento da geração de peças (ScriptableObject)
      ComboResultConfig.asset      Tempos, limiar, pitch da tela e do som de combo (ScriptableObject)
      SfxLibrary.asset             Clipes de efeitos sonoros por momento (ScriptableObject)
      ReviveConfig.asset           Remoção do reviver e do Destroy (ScriptableObject)
      DestroyConfig.asset          Usos do Destroy (ScriptableObject)
      UndoConfig.asset             Usos e duração do Undo (ScriptableObject)
      RechargeConfig.asset         Jogadas para recarga de Undo/Destroy (ScriptableObject)
      ScoreFloatConfig.asset       Animação do texto flutuante de pontuação (ScriptableObject)
    Sprites/                Tiles, slot, fundos, partículas, ícones de botões e anúncio
    Themes/
      DefaultTileTheme.asset  Tema padrão do tabuleiro e das peças
    Tests/
      Editor/                 Testes EditMode (ver seção 13)
        TestBoards.cs, BoardPressureCalculatorTests.cs, PieceDifficultyEvaluatorTests.cs,
        CandidateSelectionTests.cs, PieceGeneratorTests.cs,
        PieceGenerationConfigTests.cs, SpawnTableTests.cs, SfxLibraryTests.cs,
        ComboCounterTests.cs, ComboResultConfigTests.cs,
        ReviveSelectionTests.cs, TileDestructionTests.cs, MergeCeilingTests.cs,
        DestroyTests.cs, RechargeTests.cs, UndoStateTests.cs,
        LanguageManagerTests.cs, LocalizationTableTests.cs, ScoreDisplayCounterTests.cs
  LeanTween/                Biblioteca de animações (inclui pasta Testing com exemplos próprios)
ProjectSettings/
  ProjectSettings.asset
  EditorBuildSettings.asset  Build: Splash (0) e Gameplay (1)
```

`SplashScreen.cs` fica fora de `!/`, em `Assets/Scripts/Splash/`. Os testes próprios ficam em `Assets/!/Tests/Editor`, sem `.asmdef`. Eles compilam em `Assembly-CSharp-Editor`, porque um `.asmdef` não pode referenciar `Assembly-CSharp`. Não há outros scripts de Editor.

## 5. Arquitetura

A implementação separa lógica de jogo e apresentação:

```text
Pointer.current / Keyboard.current
      │
      ▼
GameplayScreen ──────────────► PieceGenerator ──► SpawnTable (elegibilidade e base)
      │                              ├──► BoardPressureCalculator (pressão)
      │                              ├──► PieceDifficultyEvaluator (pontuação)
      │                              └──► CandidateSelection (softmax) ──► SpawnTable.Pick
      │                              │
      │                              ▼
      ├──────────────────────► PieceQueueView
      │                              │
      ▼                              ▼
BoardController ─────────────► BoardView ──► TileView ──► TileTheme
      │                              │
      ├── BoardModel                 └── LeanTween / coroutines
      ├── CascadeResolver
      │     └── MergeResolver
      └── ScoreService

GameplayScreen ──► SaveSystem ──► PlayerPrefs (BoardState em JSON, recorde)
GameplayScreen ──► ComboResultScreen ──► ComboResultConfig (tempos, limiar, pitch)
GameOverScreen / DebugScreen ──► SceneManager (recarrega Gameplay)
BoardView ──► AudioManager.PlayChained (uma vez por combinação)
ComboResultScreen ──► AudioManager.PlayComboSfx
AudioManager (singleton, DontDestroyOnLoad) ──► AudioMixer, SfxLibrary
```

### Camadas

- **Gameplay puro:** `BoardModel`, `BoardController`, `CascadeResolver`, `MergeResolver`, `MergeMath`, `ScoreService`, `ComboCounter`, `RandomSource`, e a geração de peças: `PieceGenerator`, `PieceGenerationSettings`, `SpawnTable`, `BoardPressureCalculator`, `PieceDifficultyEvaluator`, `CandidateSelection`, `PieceGenerationDecision`. Também `ReviveSelection`, `DestroyConfig`, `RechargeConfig`, `UndoConfig`.
- **Persistência:** `SaveSystem`, `BoardState`.
- **Apresentação:** `GameplayScreen`, `BoardView`, `BoardViewConfig`, `PieceQueueView`, `TileView`, `TileTheme`, `ComboResultScreen`, `ComboResultConfig`, `GameOverScreen`, `PauseMenu`, `DebugScreen`, `FullscreenBackground`, `ScoreFloater`, `ScoreDisplayCounter`, `AdIconTilt`, `UiText`, `LocalizedUiRefresher`, `LanguageSwitcher`, `PowerupRechargeFeedback`.
- **Áudio:** `AudioManager`, `SfxLibrary`.
- **Vibração:** `Haptics` (chamado por `ComboResultScreen`).
- **Anúncios:** `AdsManager`, `RewardedAdService`.
- **Localização:** `LanguageManager`.
- **Abertura:** `SplashScreen`.
- **Dados de resultado:** `BoardSnapshot`, `MoveResult`, `CascadeResult`, `CascadeStep`, `MergeOutcome`, `BoardPosition`.

A lógica pura não depende de `MonoBehaviour` e recebe dependências por construtor (`IRandomSource` para aleatoriedade). `GameplayScreen` é o ponto de composição da cena.

## 6. Regras do jogo

### Tabuleiro

- **5 colunas** (`0..4`).
- **8 linhas totais** (`0..7`), contando de baixo para cima.
- **7 linhas visíveis** (`0..6`).
- A linha `7` é a linha de entrada e de overflow.
- A peça é inserida na célula vazia mais baixa da coluna.
- Uma coluna com 8 peças está cheia e rejeita novas peças.
- Após a resolução da jogada, se qualquer coluna tiver mais de 7 peças (ou seja, 8), o jogo termina.

### Peças

- A fila mantém `Current` (peça a ser jogada) e `Next` (próxima).
- `Advance()` promove `Next` para `Current` e gera um novo `Next` com base no tabuleiro **após** a jogada.
- Ao iniciar uma partida, `Current` e `Next` são gerados a partir do tabuleiro vazio.

### Geração de peças

A geração tem três camadas:

1. **Elegibilidade e probabilidades base** (`SpawnTable`): quais valores podem nascer e com qual peso histórico.
2. **Pressão do tabuleiro** (`BoardPressureCalculator`): quão perto o tabuleiro está do perigo.
3. **Pontuação e seleção** (`PieceDifficultyEvaluator`, `CandidateSelection`): ajusta as probabilidades pela pressão, favorecendo jogadas mais difíceis conforme o tabuleiro enche.

Os valores elegíveis são sempre os mesmos da camada 1. A camada 2 e 3 só mudam a probabilidade de cada um.

#### Elegibilidade e probabilidades base (`SpawnTable`)

A probabilidade de cada valor depende das peças presentes no tabuleiro:

1. **Teto:** o teto é `maior peça do tabuleiro × 2^SpawnCeilingLevelOffset`, limitado a `MergeCeilingValue` (`SpawnTable.CalculateCeiling`). Nascem valores até o teto, inclusive. O padrão `SpawnCeilingLevelOffset = -1` dá metade da maior peça. `0` permite que a maior peça nasça; valores positivos permitem valores acima dela; valores negativos reduzem o teto, e um teto abaixo de 2 deixa só o `2`. Um tabuleiro vazio ignora o offset.
2. **Candidatos:** são elegíveis todas as potências de 2 até o teto, **estejam ou não no tabuleiro**, além de outros valores presentes no tabuleiro até o teto.
3. **Pesos:** cada valor presente no tabuleiro tem peso igual à quantidade dessa peça. Uma potência de 2 ausente do tabuleiro recebe o peso `AbsentValueWeight` (em unidades de uma peça; padrão do código 0,5, asset atual 2). Com `AbsentValueWeight = 0`, só valores presentes no tabuleiro nascem, como antes.
4. **Mínimo do `2`:** o valor `2` sempre tem pelo menos **20%** de chance (`MinimumValueChance`), mesmo que não esteja no tabuleiro. Se a parcela proporcional for menor, o `2` recebe 20% e os demais dividem os 80% restantes proporcionalmente.
5. **Caso sem alternativas:** se o `2` for o único candidato possível, ele nasce com 100%.

Exemplos (teto = segunda maior peça, inclusive; pesos = contagem no tabuleiro, `AbsentValueWeight` = 0,5 para potências ausentes):

- Tabuleiro com `2` ×3, `4` ×1 e `8` ×1: teto = `4`. Candidatos: `2` (peso 3) e `4` (peso 1), com `2` sempre pelo menos 20%.
- Tabuleiro com `16` ×1 e `8` ×1: teto = `8`. Candidatos: `2` e `4` (ausentes, peso 0,5 cada no código; 2 cada no asset atual) e `8` (peso 1).
- Tabuleiro com `4` ×2 e `2` ×1: a maior peça é `4`, então o teto é `2`. Só o `2` pode nascer (100%).

#### Pressão do tabuleiro

A pressão bruta é `0,50·H + 0,30·D + 0,20·I`, limitada a [0, 1]:

- **H (altura):** média de `min(altura da coluna, 7) / 7`.
- **D (densidade):** células visíveis ocupadas / 35. A linha de overflow não entra na contagem.
- **I (desequilíbrio):** `(altura máxima − altura mínima) / 7`.

A linha 7 é o limiar de perigo. Uma coluna que chega à linha de overflow conta como cheia, então o overflow nunca reduz a pressão.

A pressão bruta máxima alcançável em um tabuleiro empilhado (sempre o caso, pela gravidade) é **0,84**: quatro colunas cheias e uma vazia. Um tabuleiro com as 35 células visíveis ocupadas dá **0,80**. Por isso, o agendamento usa a pressão **normalizada** = bruta / 0,84, limitada a 1, para que o topo da escala seja alcançável.

#### Pontuação dos candidatos

Cada valor elegível recebe quatro componentes em [0, 1], em que valores maiores significam mais favorecido na seleção:

| Componente | Cálculo |
|---|---|
| **F, frequência** | Probabilidade base de `SpawnTable`, dividida pela maior probabilidade entre os candidatos. |
| **M, flexibilidade de combinação** | Média por coluna do valor de combinação disponível. O valor depende do número de participantes (2, 3, 4 e 5 peças: 0,6, 0,8, 0,9 e 1,0) e é maior em combinações mais altas na coluna. Favorece jogadas flexíveis. |
| **C, congestionamento** | Risco por coluna = fração preenchida após a jogada × (1 − 0,6 × valor da combinação). `C = 0,6 × menor risco + 0,4 × risco médio`. Favorece peças sem bom encaixe. |
| **P, progressão** | Posição do valor numa escala logarítmica entre `2` e o maior candidato elegível (0 para o menor, 1 para o maior). |

Pontuação final: `score = wF·F + wM·M + wC·C + wP·P`.

Os pesos são interpolados linearmente conforme a pressão normalizada, em três âncoras (0, 0,5 e 1). Os valores são os padrões do asset `PieceGenerationConfig`:

| Pressão | F | M | C | P |
|---|---:|---:|---:|---:|
| Baixa (0) | 0,45 | 0,40 | 0,15 | 0,00 |
| Moderada (0,5) | 0,25 | 0,35 | 0,30 | 0,10 |
| Alta (1) | 0,10 | 0,20 | 0,50 | 0,20 |

Efeito esperado: em pressão baixa, a geração favorece peças com boas combinações, para que o início seja tranquilo. Em pressão alta, o congestionamento domina, mas peças que combinam continuam possíveis, então a recuperação segue viável.

#### Seleção

- `peso(v) = exp((score(v) − maior score) / T)`, com `T = 0,8`. Valores com score maior têm peso maior.
- As probabilidades são normalizadas e misturadas com um piso uniforme de 1% (limitado a `1/n`), para que todo candidato legal continue possível.
- A escolha usa um único sorteio de `IRandomSource` por peça (`SpawnTable.Pick`).
- Se nenhum candidato for pontuado, a geração usa as probabilidades base, sem valores sem pontuação.

### Combinação

- Apenas peças iguais adjacentes **ortogonalmente** (cima, baixo, esquerda, direita).
- Participantes: mínimo 2, máximo 5 (a peça de origem mais até 4 vizinhos).
- Resultado: `valor × 2^(participantes − 1)`, ou seja, dobra a cada participante extra.
- Teto de combinação (`MergeCeilingValue`, potência de 2 entre 2 e 2^30): peças com valor igual ou acima do teto não combinam, e nenhum resultado pode passar dele. O mesmo valor limita o maior valor que pode nascer e o cálculo de pontos máximos por jogada. Padrão do código: `8192`; asset atual: `16384`.
- Prioridade: candidatos com mais vizinhos iguais são resolvidos primeiro.
- Empate: sorteio entre os candidatos da mesma prioridade.
- A peça de origem recebe o resultado e os vizinhos são removidos.
- Após cada combinação, a gravidade é aplicada e o processo continua até não haver mais combinações.

Exemplos:

| Peça | Participantes | Resultado | Pontos |
|---|---:|---:|---:|
| 2 | 2 | 4 | 4 |
| 2 | 3 | 8 | 8 |
| 2 | 4 | 16 | 16 |
| 2 | 5 | 32 | 32 |
| 4 | 2 | 8 | 8 |
| 4 | 3 | 16 | 16 |

### Pontuação e recorde

- Cada combinação adiciona o **valor resultante** à pontuação.
- A pontuação é acumulada por toda a cascata da jogada.
- `ScoreService` usa `long` e verifica overflow antes de somar (`CanAdd`/`TryAdd`). Antes de cada jogada, `BoardController` confirma que a pontuação suporta o pior caso possível (`MaxPossibleCascadePoints`: 8 linhas × 5 colunas × 8192).
- O recorde é atualizado sempre que a pontuação atual o supera e é salvo junto com a partida (ver seção 8).
- A remoção do reviver não dá pontos. As combinações causadas pela resolução do tabuleiro pontuam normalmente.

### Combos e cadeias

Uma **cadeia** é a sequência de combinações que uma mesma jogada produz na cascata. Cada combinação da cascata é um elo da cadeia. A cadeia é o que a jogada causou; o **combo** é a contagem de elos além do primeiro.

- A primeira combinação de uma jogada **não** é combo.
- Cada combinação seguinte soma 1 ao contador de combos.
- O contador é zerado depois que a jogada termina e a tela de resultado é disparada. Cada jogada começa do zero.
- Jogada sem combinação, ou com uma só: 0 combos.

Exemplos:

| Combinações na jogada | Combos (contador) | Texto da tela |
|---|---:|---|
| 1 | 0 | não aparece |
| 2 | 1 | “2x” |
| 3 | 2 | “3x” |
| 4 | 3 | “4x” |

O texto da tela é o contador + 1, ou seja, o número de combinações da jogada. A tela só aparece se o contador for igual ou maior que `MinCombosToShow` (asset atual `1`; padrão do código `2`). Com o asset atual, a tela aparece a partir de 2 combinações na mesma jogada.

**Tela de resultado (`ComboResultScreen`).** Aparece no centro da tela logo após a animação da jogada. Sequência, em tempo não escalado (funciona com o jogo pausado):

1. Fade-in com escala de `StartScale` (0,5) até `EndScale` (1), `FadeInDuration` (0,3 s no asset), com `FadeInEase` (easeOutBack).
2. Mantém-se visível por `HoldDuration` (0,7 s no asset).
3. Fade-out por `FadeOutDuration` (0,3 s no asset).

Se outra jogada mostrar a tela antes do fim da anterior, a sequência atual é cancelada e a nova começa. A tela não bloqueia o input: a jogada seguinte pode começar enquanto ela ainda está visível.

**Som de cada elo (cadeia).** Cada combinação da cascata toca `SfxId.Combination` com pitch `1 + índice × ChainPitchStep`, em que o índice começa em 0 em cada jogada. Com o padrão `ChainPitchStep = 0,1`, os elos tocam em 1x, 1,1x, 1,2x, … Não há limite de pitch nesse caminho. Cada elo usa uma fonte de áudio própria, então um pitch alto não altera sons que ainda estão tocando.

**Som de combo (tela de resultado).** Toca uma vez quando a tela aparece, com pitch definido por `ComboResultConfig.GetComboPitch(contador)`:

- Abaixo de `PitchStartCount` (padrão 3): 1x.
- A partir de `PitchStartCount`: cada combo soma `ChainPitchGain` (padrão 0,1), limitado a `MaxPitch` (padrão 2).

Com os padrões, o contador 2 (3 combinações) toca em 1x, o contador 3 em 1,1x, o contador 4 em 1,2x, e assim por diante até 2x.

**Vibração da tela de combo.** Junto com o som, `ComboResultScreen.Show` chama `Haptics.Vibrate` com duração `VibrationPerCombo × (contador + 1)`, ou seja, `VibrationPerCombo × multiplicador` (padrão `0,05 s`: 2x = 0,1 s, 3x = 0,15 s). Som e vibração são isolados em `try/catch`, então uma falha em um deles não impede a exibição da tela.

### Game over

- Ocorre quando, após uma jogada, alguma coluna tem 8 peças.
- A tela de game over mostra pontos e recorde e oferece dois botões:
  - **Novo Jogo:** apaga o save da partida, restaura os revives para o padrão, restaura os usos de Undo e Destroy e recarrega a cena.
  - **Reviver:** habilitado só se o jogador tiver revives e um anúncio recompensado estiver pronto. Ao assistir ao anúncio até o fim, gasta 1 revive (ver seções 9.16 e 9.20).
- O save não é apagado em game over. Se o jogo for fechado na tela de game over, ao reabrir a partida ela volta no estado anterior à jogada que causou o game over, com a mesma peça atual.

## 7. Fluxo de uma jogada

1. O jogador pressiona a tela. `GameplayScreen.Update` detecta `Pointer.current.press.wasPressedThisFrame`.
2. `BeginPreview` ativa a prévia, traz a peça atual para frente e muda o status para “Solte para inserir”.
3. O arraste chama `UpdatePreview`, que calcula a coluna mais próxima e move a peça com LeanTween.
4. Ao soltar, `CommitPreview` chama `PlayColumn(coluna)`.
5. `BoardController.TryPlay` bloqueia se o jogo acabou ou se a pontuação não suporta o pior caso, captura o estado antes, insere a peça e resolve a cascata.
6. `CascadeResolver.Resolve` aplica gravidade, resolve combinações uma a uma e devolve todas as etapas.
7. `BoardController` soma os pontos, atualiza o recorde e verifica overflow (`IsGameOver`).
8. Em caso de sucesso:
   - `PieceGenerator.Advance(board)` promove a próxima peça e gera uma nova, usando o tabuleiro já resolvido.
   - `PieceQueueView.Advance` promove a segunda peça e cria uma nova.
   - Se houve game over, o save é apagado imediatamente.
   - `BoardView.PlayMove` anima inserção, gravidade e combinações.
9. Ao terminar a animação, `SaveProgress` salva o recorde e o estado da partida (ou apaga o save em game over). Em seguida, se a jogada teve combos suficientes, `ComboResultScreen.Show` mostra a tela de combo. O contador de combos é zerado, o input volta ao jogador e a interface é atualizada. A tela de combo não atrasa o input.
10. Em caso de falha (coluna cheia):
    - A fila volta ao centro.
    - O status mostra “Coluna cheia”.
    - A peça atual não é consumida.

Durante animação, game over, overlay de debug aberto ou arraste sem coluna válida, o input é ignorado.

## 8. Persistência

Arquivo: `Assets/!/Scripts/Save/SaveSystem.cs`. Usa `PlayerPrefs`, que funciona em Windows, Android e WebGL.

| Chave | Conteúdo | Quando é salva | Quando é apagada |
|---|---|---|---|
| `NumberMerge.Record` | Recorde como texto (`long`) | Ao final de cada jogada e na inicialização | Pelo overlay de debug |
| `NumberMerge.Board` | `BoardState` em JSON | Na inicialização, ao final de cada jogada válida e ao final de cada reviver | Em “Novo Jogo”, ou quando o dado é inválido. Não é apagada em game over |
| `NumberMerge.Revives` | Revives restantes (`int`) | Ao gastar um revive, em “Novo Jogo” e em reinício pela pausa | Pelo overlay de debug. Ausente em instalação nova: vale `1` (`SaveSystem.DefaultRevives`) |
| `NumberMerge.UndoUses` | Usos de Undo restantes (`int`) | Ao usar Undo, e ao recarregar | Em “Novo Jogo” e no reinício pela pausa (apagada). Pelo overlay de debug. Ausente: vale `UndoConfig.MaxUses` |
| `NumberMerge.DestroyUses` | Usos de Destroy restantes (`int`) | Ao usar Destroy, e ao recarregar | Em “Novo Jogo” e no reinício pela pausa (apagada). Pelo overlay de debug. Ausente: vale `DestroyConfig.MaxUses` |
| `NumberMerge.Language` | Idioma escolhido | Ao trocar o idioma pelo botão | Não é apagada. Sem valor, usa o idioma do sistema (ver seção 9.23) |
| `NumberMerge.Volume.<canal>` | Volume de cada canal de áudio (música, efeitos) | Ao mover o controle de volume da pausa | Não é apagada pelo jogo |

`BoardState` guarda:

- Dimensões do tabuleiro (`ColumnCount`, `VisibleRowCount`).
- Todas as células, incluindo a linha de overflow, em ordem linha-major.
- Peça atual e próxima.
- Pontuação como texto (`JsonUtility` não suporta `long`).
- Contador de jogadas desde a última recarga (`MovesSinceRecharge`).
- Snapshot de Undo (campos `Undo*`), ou ausência dele. Limpo por qualquer remoção de peças (reviver ou Destroy).

Ao iniciar `Gameplay`:

1. Carrega o recorde.
2. Se houver um `BoardState` válido, com dimensões compatíveis e peças maiores que zero, restaura o tabuleiro, a fila e a pontuação. Se o estado restaurado já for game over, o save é apagado.
3. Se o dado for inválido ou incompatível, ele é descartado e uma nova partida começa.

Observação: o save é gravado depois que a animação termina. Se o jogo for fechado no meio de uma jogada, a partida é retomada a partir do estado anterior à jogada, com a mesma peça atual.

## 9. Implementação por parte

### 9.1 `BoardModel`

Arquivo: `Assets/!/Scripts/Gameplay/BoardModel.cs`

- Matriz `int[TotalRowCount, ColumnCount]`; `0` é célula vazia.
- `IsValidColumn`, `IsValidRow` e `IsEmpty` validam posições antes da remoção do reviver.
- `TryInsert` encontra a linha vazia mais baixa.
- `ApplyGravity` compacta as peças para baixo.
- `GetPieceCount`, `GetHeight`, `IsColumnFull`, `HasOverflow`.
- `TrySetValue` e `TryRemove` são usados pela resolução de combinações.
- Mantém contagem por valor (`GetValueCount`) e os dois maiores valores distintos (`HighestValue`, `SecondHighestValue`), usados pela `SpawnTable`.

A linha `0` é a base; a linha `7` é o overflow.

### 9.2 Snapshots e resultados

Arquivos: `BoardSnapshot.cs`, `MoveResult.cs`, `CascadeResult.cs`, `CascadeStep.cs`, `MergeOutcome.cs`, `BoardPosition.cs`.

- `BoardSnapshot` copia o tabuleiro para animar transições sem alterar o modelo vivo.
- `MoveResult` guarda: tabuleiro antes da jogada, após a inserção, coluna, valor, linha inserida, cascata completa e tabuleiro final.
- `CascadeStep` guarda snapshots antes da combinação, depois da combinação e depois da gravidade.
- `CascadeResult` guarda as combinações, o número de etapas, as etapas, o snapshot após a primeira gravidade e o tabuleiro final.
- `MergeOutcome` descreve origem, valor original, valor resultante, vizinhos removidos e quantidade de participantes.

### 9.3 Geração de peças

Arquivos: `PieceGenerator.cs`, `PieceGenerationSettings.cs`, `BoardPressureCalculator.cs`, `PieceDifficultyEvaluator.cs`, `CandidateSelection.cs`, `PieceGenerationDecision.cs`, `SpawnTable.cs`, `RandomSource.cs`

Pipeline de cada peça (`PieceGenerator.GenerateValue`):

1. `SpawnTable.Build(board)`: valores elegíveis e probabilidades base.
2. `BoardPressureCalculator.Calculate(board)`: pressão bruta e normalizada.
3. `PieceDifficultyEvaluator.Evaluate(...)`: componentes F, M, C, P e score de cada candidato, com os pesos da pressão.
4. `CandidateSelection.Compute(...)`: softmax com temperatura e piso uniforme.
5. `SpawnTable.Pick(...)`: um sorteio com `IRandomSource`.

Propriedades:

- `PieceGenerator` mantém a API anterior: `Reset(board)`, `Restore(current, next)`, `Advance(board)`, `Current` e `Next`.
- Não altera o tabuleiro. Consome um sorteio por peça (`Reset` consome dois, `Advance` consome um). A avaliação não consome aleatoriedade.
- As listas de trabalho são reaproveitadas entre jogadas, para evitar alocações a cada peça.
- Todas as classes da pipeline são puras (sem `MonoBehaviour`) e recebem dependências por construtor.
- `IRandomSource` permite substituir o gerador. `SystemRandomSource` usa `System.Random`. Com uma semente fixa, a sequência é reproduzível.

Diagnóstico:

- `RecordDecisions` (bool, padrão `false`): quando `true`, `LastDecision` guarda a pressão, os pesos, os componentes de cada candidato, a probabilidade e o valor escolhido.
- `LogDecisions` (existe só em editor e builds de desenvolvimento, padrão `false`): imprime cada decisão no console do Unity.

Balanceamento por asset. Todos os parâmetros ficam no asset `Assets/!/Settings/PieceGenerationConfig.asset` (tipo `PieceGenerationConfig`, ScriptableObject). Para criar outro, use Assets > Create > Number Merge > Piece Generation Config.

- `GameplayScreen` tem o campo `Piece Generation Config`. Ele passa `Settings` para `new PieceGenerator(random, settings)`. Se o campo estiver vazio, o jogo usa os valores padrão de `PieceGenerationSettings`.
- Alterar o asset no Inspector muda o jogo na próxima partida iniciada. Não é preciso mudar código.
- `OnValidate` do asset registra no console um erro com o nome do asset quando um valor é inválido. O `PieceGenerator` também recusa valores inválidos ao ser criado.
- Os campos têm tooltips e sliders (`Range`) no Inspector.

Parâmetros (`PieceGenerationSettings`, serializados no asset):

| Parâmetro | Padrão | Efeito |
|---|---|---|
| `HeightPressureWeight` / `DensityPressureWeight` / `ImbalancePressureWeight` | 0,50 / 0,30 / 0,20 | Peso de cada sinal da pressão. |
| `LowPressureWeights` / `ModeratePressureWeights` / `HighPressureWeights` | ver seção 6 | Pesos de F, M, C e P nas três âncoras. |
| `ModeratePressurePoint` | 0,5 | Posição da âncora moderada na pressão normalizada. |
| `AbsentValueWeight` | 0,5 | Peso de cada potência de 2 ausente do tabuleiro (em peças). `0` restaura a regra antiga de só nascer o que já está no tabuleiro. |
| `MergeCeilingValue` | 8192 (asset: 16384) | Valor em que as combinações param. Peças nesse valor não combinam e nenhum resultado passa dele. Também é o maior valor que pode nascer. Potência de 2 de 2 a 2^30. |
| `SpawnCeilingLevelOffset` | -1 | Teto de geração em níveis a partir da maior peça: `maior × 2^nível`, limitado a `MergeCeilingValue`. Negativo = abaixo da maior peça, positivo = acima. Faixa de -10 a 10. |
| `SpawnHardCeiling` | 0 | Teto fixo para peças geradas: nenhuma peça acima deste valor nasce. `0` = sem teto. Potência de 2 de 2 até `MergeCeilingValue`. Não limita o resultado das combinações. |
| `Temperature` | 0,8 | Nitidez da seleção. Valores menores tornam a escolha mais decisiva. |
| `MinimumCandidateProbability` | 0,01 | Piso uniforme por candidato, limitado a `1/n`. |
| `MergeParticipantValues` | 0,6 / 0,8 / 0,9 / 1,0 | Valor da combinação por número de participantes (2 a 5). |
| `MergeHeightBias` | 0,5 | Quanto uma combinação perto da base da coluna vale menos. |
| `MergeReliefFactor` | 0,6 | Quanto uma combinação reduz o risco de uma coluna. |
| `CongestionBestColumnWeight` | 0,6 | Peso da coluna mais segura no congestionamento (o restante é a média). |

O piso `SpawnTable.MinimumValueChance` (20% para o `2`) continua em `SpawnTable.cs`. Ele alimenta a probabilidade base F.

### 9.4 Combinação

Arquivos: `MergeMath.cs`, `MergeResolver.cs`

`MergeMath` centraliza:

- Participantes mínimos (`2`) e máximos (`5`).
- `IsValidCeiling(valor)`: aceita potências de 2 de 2 a 2^30 (`MaxSupportedCeiling`).
- `CanCombine(valor, teto)`: valor abaixo do teto.
- Cálculo do resultado: `valor << (participantes − 1)`, em `long`, rejeitado se passar do teto configurado (`MergeCeilingValue`).

`MergeResolver.TryResolveOnce`:

1. Percorre todas as células com valor.
2. Coleta vizinhos ortogonais iguais.
3. Ignora candidatos cujo resultado não é válido.
4. Se alguma peça recém-chegada (peça jogada ou peça movida pela última gravidade) inicia uma combinação válida, considera só essas combinações. Caso contrário, considera todas. Assim, o resultado sempre fica na coluna e na linha dessa peça.
5. Usa a maior prioridade (número de vizinhos) disponível.
6. Sorteia um candidato da prioridade (`IRandomSource`).
7. Aplica o resultado na origem e remove os vizinhos.

### 9.5 Cascatas

Arquivo: `CascadeResolver.cs`

1. Aplica gravidade inicial e captura o snapshot correspondente. A peça jogada (`BoardController.TryPlay`) é passada como peça recém-chegada para a primeira combinação.
2. Resolve uma combinação por vez.
3. Verifica progresso: a quantidade de peças deve cair exatamente em `participantes − 1`; caso contrário, lança exceção.
4. Aplica gravidade e guarda as peças que ela moveu; a próxima combinação começa por elas, quando possível.
5. Detecta ciclos por snapshot textual (lança exceção se o tabuleiro se repetir).
6. Limita a execução a `10000` etapas (`DefaultMaxSteps`).
7. Retorna `CascadeResult` com todas as etapas.

As proteções de progresso, ciclo e limite evitam loops infinitos em caso de bug.

### 9.6 `BoardController` e pontuação

Arquivos: `BoardController.cs`, `ScoreService.cs`

`BoardController.TryPlay(coluna, valor, out MoveResult)` é a operação principal:

- Bloqueia se o jogo acabou.
- Verifica se a pontuação suporta o pior caso possível.
- Insere a peça; se a coluna estiver cheia, retorna `false`.
- Resolve a cascata.
- Soma os valores resultantes e atualiza a pontuação.
- Define `IsGameOver` pelo overflow de qualquer coluna.
- Produz `MoveResult`.

`BoardController` recebe `mergeCeilingValue` (`PieceGenerationSettings.MergeCeilingValue`) no construtor e o usa em `MaxPossibleCascadePoints`. Ele precisa ser o mesmo valor usado pelo `MergeResolver`.

`TryDestroyTiles(posições, out DestructionResult)` remove as peças indicadas de uma vez e depois resolve o tabuleiro (gravidade e combinações). Diferente de `TryPlay`, funciona em game over, porque é como o jogo se recupera. Retorna `false`, sem alterar o tabuleiro, se alguma posição for inválida, vazia ou repetida. `GetOverflowedColumns()` lista as colunas que chegam à linha de overflow.

Após resolver a cascata, `BoardController` alimenta `Combos` (`ComboCounter`) com o número de combinações da cascata (`AddCascade`). A tela de combo e o `GameplayScreen` leem `Combos.Count` e depois chamam `Combos.Reset()`. Detalhes na seção 9.15.

Ao construir o controlador com um tabuleiro restaurado, `IsGameOver` já é calculado a partir do estado. O contador de combos não é salvo: uma partida restaurada começa sem combo pendente.

`ScoreService` mantém `CurrentScore` e `Record`, ambos `long`. Ao restaurar, o recorde nunca fica abaixo da pontuação restaurada.

### 9.7 `BoardView`

Arquivo: `Assets/!/Scripts/UI/BoardView.cs`

Responsável pela representação visual do tabuleiro:

- Cria as células de fundo (`Cell_c_r`) apenas para as linhas visíveis, em `EnsureBuilt`. A linha de overflow não tem célula de fundo.
- Tamanho da célula: o maior valor que cabe no `RectTransform` do próprio objeto, a menos que `CellSizeOverride` seja maior que zero. Espaçamento vem do config (`Spacing`).
- Cria e destrói `TileView` conforme os snapshots (`SetBoard`).
- `GetNearestColumn` converte posição local em coluna; `GetColumnCenterX` retorna o centro da coluna; `GetDropStartLocalY` retorna o ponto acima da linha de entrada.
- Durações das animações (inserção, combinação, pop e gravidade) vêm do config.

Configuração (`BoardViewConfig`, ScriptableObject):

- O `BoardView` tem o campo `Config` (`_config`), que aponta para `Assets/!/Data/BoardViewConfig.asset`. Sem config atribuído, o `BoardView` registra um erro e usa os valores padrão internos.
- Valores de grade: `ColumnCount` (5), `VisibleRowCount` (7), `Spacing` (padrão 6 px; o asset usado na cena `Gameplay` está em 3 px) e `CellSizeOverride` (0 = ajustar ao `RectTransform`).
- Durações em segundos: `InsertDuration` (0,18), `MergeDuration` (0,12), `PopDuration` (0,12) e `GravityDuration` (0,12).
- Os valores são copiados para campos de runtime em `Start`. Como o `GameplayScreen.Awake` lê `ColumnCount` e chama `Initialize` antes de `Start`, a configuração também é carregada no primeiro acesso (`EnsureConfigLoaded`), então a ordem de execução não afeta o resultado.
- Alterar o asset no Inspector muda o tabuleiro na próxima vez que a cena for carregada. Não é preciso mudar código.
- `TileTheme` e o prefab `Tile` continuam como referências diretas no `BoardView`, fora do config.

`PlayMove` executa:

1. Restaura o snapshot anterior.
2. Cria a peça inserida na posição inicial da prévia.
3. Anima a inserção (LeanTween).
4. Anima a gravidade até `AfterInitialGravity`.
5. Para cada `CascadeStep`, anima a combinação e a gravidade seguinte.
6. Sincroniza o grid com `FinalBoard` (`EnsureGridMatches`).

### 9.8 `TileView` e `TileTheme`

Arquivos: `TileView.cs`, `TileTheme.cs`, `Assets/!/Themes/DefaultTileTheme.asset`

`TileView`:

- Exibe o valor em um `TMP_Text` filho.
- Recebe o sprite de fundo do tema para o seu valor (`GetPieceSprite`) e a cor do texto do tema.
- Controla escala via `transform.localScale` e transparência via `CanvasGroup`.
- `ResetVisual()` restaura escala 1 e alpha 1.

`TileTheme` (ScriptableObject, menu `Number Merge/Tile Theme`):

- `SlotSprite`: sprite de cada célula vazia.
- `TextColor`: cor do valor em todas as peças.
- `PieceSprites`: sprites por ordem crescente a partir de `2` (índice 0 = 2, 1 = 4, 2 = 8, …).
- `FallbackPieceSprite`: usado para valores sem sprite próprio.
- `BadTileSprite`: reservado, ainda sem uso.

O prefab `Tile.prefab` contém um `Image` com `TileView` e `CanvasGroup`, e um filho `Label` com `TMP_Text`. O raycast está desativado.

### 9.9 `PieceQueueView`

Arquivo: `Assets/!/Scripts/UI/PieceQueueView.cs`

Responsável pela fila visual de duas peças:

- `Initialize` cria `QueueCurrent` (escala 1, centro acima do tabuleiro) e `QueueNext` (escala `0.7`, canto superior direito).
- `BeginPreview` cancela tweens, restaura o visual e coloca a peça atual na frente.
- `MovePreviewTo` move a peça atual com LeanTween `easeOutQuad`.
- `CancelPreview` devolve a peça ao centro.
- `Advance`:
  1. Destrói a peça atual.
  2. Promove a próxima peça para atual e a move ao centro com `easeOutBack`, escalando de `0.7` para `1`.
  3. Cria a nova próxima já visível em escala `0.7`.

Os dois tiles são criados em runtime; o `QueueRoot` não tem filhos salvos na cena.

### 9.10 `GameplayScreen`

Arquivo: `Assets/!/Scripts/UI/GameplayScreen.cs`

É o controlador da cena e o ponto de composição:

- Em `Awake`, carrega o jogo salvo ou inicia um novo, inicializa a `BoardView` e a fila, e salva o estado inicial.
- Lê `Pointer.current` em `Update` e ignora o input durante animação, game over ou com o overlay de debug aberto.
- As animações de jogada, destruição e Undo rodam em `try/finally` (`EndAnimation`): se uma delas falhar, o input é liberado e o status volta ao texto padrão, em vez de ficar em “Resolvendo...”.
- Implementa prévia, arraste e commit.
- Expõe `PlayColumn(int)` para inserção direta (usada também em testes manuais).
- Atualiza pontuação e status.
- Executa a coroutine de animação da jogada e salva o progresso ao final dela.

Textos de status:

- “Toque e arraste para escolher a coluna”
- “Solte para inserir”
- “Resolvendo...”
- “Coluna cheia”

Pontuação e recorde são dois `TMP_Text` separados (`_scoreText` e `_recordText`), formatados por `ScoreFormatter` (separador de milhar conforme a cultura). Quando a pontuação ou o recorde sobe em uma jogada, o texto correspondente recebe um `ScorePulse` (pulso de escala). O primeiro refresh ao carregar a cena não pulsa.

`GameplayScreen` também expõe `DestroyTiles` (usado pelo reviver, seção 9.16) e aceita `DebugRevive` pela tecla **F11** (editor e builds de desenvolvimento, sem gastar revive).

### 9.11 `GameOverScreen`

Arquivo: `Assets/!/Scripts/UI/GameOverScreen.cs`

- Mostra um overlay com “Pontos” e “Recorde”, e recebe o número de revives restantes. O overlay abre e fecha com `OverlayFade` (fade e escala, em tempo não escalado).
- **Novo Jogo** (`_restartButton`): apaga o save do tabuleiro, restaura os revives para `DefaultRevives`, apaga os contadores de Undo e Destroy (que voltam ao máximo) e recarrega a cena `Gameplay`. É o mesmo efeito do reinício pela pausa (seção 9.25).
- **Reviver** (`_continueButton`): fica habilitado só com revives > 0. Chama `TriggerContinue`, que desabilita os dois botões e faz o fade-out. Ao terminar, dispara `ContinueConfirmed`, tratado pelo `GameplayScreen`.
- Os botões ficam desabilitados durante o fade, para que o reviver não seja disparado duas vezes.

### 9.12 `DebugScreen`

Arquivo: `Assets/!/Scripts/UI/DebugScreen.cs`

- Abre e fecha com **F12** (lido com `Keyboard.current`).
- Enquanto estiver aberto, bloqueia o input de jogo (`DebugScreen.IsOpen`).
- Botões: fechar, reiniciar a partida, e **limpar dados e reiniciar** (apaga o recorde e o save).

É um recurso de desenvolvimento. Não há controle para desligá-lo em build.

### 9.13 `AudioManager`

Arquivo: `Assets/!/Scripts/Audio/AudioManager.cs`

- Singleton (`AudioManager.Instance`) com `DontDestroyOnLoad`. Duplicatas se destroem.
- Cria três `AudioSource`, roteados para os grupos Music, Sfx e Ui de um `AudioMixer`.
- Toca a música de fundo (`_backgroundMusic`, em loop) ao iniciar. A cena `Gameplay` já referencia o mixer e o clipe.
- Métodos disponíveis: `PlayMusic`, `StopMusic`, `PlaySfx`, `PlayUi`, `SetVolume`, `GetVolume`. Volume é linear (0 a 1), convertido para decibéis. Os parâmetros do mixer são `MusicVolume`, `SfxVolume` e `UiVolume`.
- `Play(SfxId)` escolhe um clipe aleatório de `SfxLibrary` e envia para o canal de UI (`ButtonPress`) ou de SFX (os demais). `PlaySfx` e `PlayUi` são os métodos que ele usa internamente.
- `PlayChained(SfxId, índice)` e `PlayComboSfx(pitch)` tocam os sons de cadeia e de combo com pitch definido por chamada (ver seção 9.15).
- Os volumes de música e efeitos são salvos em `NumberMerge.Volume.<canal>` e restaurados ao iniciar, pelos sliders do menu de pausa (seção 9.25).

### 9.14 `FullscreenBackground`

Arquivo: `Assets/!/Scripts/UI/FullscreenBackground.cs`

- Em cada frame, posiciona o `SpriteRenderer` na frente da câmera e escala-o para cobrir toda a área visível (“cover”), mantendo a proporção.
- Funciona com câmera ortográfica ou em perspectiva. Usa a câmera atribuída ou `Camera.main`.
- Roda também no Editor (`[ExecuteAlways]`).

### 9.15 Combos e cadeias

Arquivos: `ComboCounter.cs`, `ComboResultScreen.cs`, `ComboResultConfig.cs`, `Haptics.cs`, `SfxLibrary.cs`, `AudioManager.cs`, `BoardView.cs`, `GameplayScreen.cs`

**`ComboCounter`** (`Managers`, puro, sem `MonoBehaviour`):

- `Count`: combos acumulados na jogada atual.
- `AddCascade(mergeCount)`: soma `max(0, mergeCount − 1)`. Lança exceção para valor negativo.
- `Reset()`: zera o contador.
- Vive em `BoardController.Combos`. Não é salvo em `BoardState`.

**`GameplayScreen`:** em `AnimateMove`, depois de `SaveProgress`, chama `_comboResultScreen.Show(_controller.Combos.Count)` e então `_controller.Combos.Reset()`. O campo `_comboResultScreen` é opcional; sem ele, a tela não aparece.

**`ComboResultScreen`** (`UI`):

- Campos no Inspector: `Config`, `Overlay` (objeto raiz, desativado no Awake), `CanvasGroup`, `Content` (`RectTransform` com a escala) e `CountText` (`TMP_Text`).
- `Show(count)`: ignora se `count < MinCombosToShow`. Do contrário, define o texto como `count + 1 + "x"`, ativa o overlay, inicia a sequência, toca o som de combo e vibra (ver “Vibração da tela de combo” na seção 6).
- `SetTextColor(color)`: chamado por `GameplayScreen` com a cor do tema, junto com o texto de status e a tela de game over.
- A sequência usa `WaitForSecondsRealtime` e `setIgnoreTimeScale(true)` no LeanTween.

**`ComboResultConfig`** (ScriptableObject, menu `Number Merge/Combo Result Config`, asset `Assets/!/Settings/ComboResultConfig.asset`):

| Parâmetro | Padrão | Efeito |
|---|---:|---|
| `FadeInDuration` | 0,5 s (asset: 0,3 s) | Duração do fade-in e da escala de entrada. |
| `FadeInEase` | easeOutBack | Curva do fade-in (alpha e escala). |
| `HoldDuration` | 1 s (asset: 0,7 s) | Tempo totalmente visível. |
| `FadeOutDuration` | 0,5 s (asset: 0,3 s) | Duração do fade-out. |
| `StartScale` / `EndScale` | 0,5 / 1 | Escala no início e no fim do fade-in. |
| `MinCombosToShow` | 2 (asset: 1) | Contador mínimo para mostrar a tela. Com o asset, a tela aparece a partir de 2 combinações na jogada. |
| `PitchStartCount` | 3 | Primeiro contador que eleva o pitch. Mínimo 1. |
| `ChainPitchGain` | 0,1 | Pitch somado por combo a partir de `PitchStartCount`. |
| `MaxPitch` | 2 | Limite do pitch do som de combo. |
| `VibrationPerCombo` | 0,05 s | Vibração por multiplicador (2x = 0,1 s). |

`GetComboPitch(contador) = min(1 + max(0, contador − PitchStartCount + 1) × ChainPitchGain, MaxPitch)`.

Se o `ComboResultConfig` não estiver atribuído, `Show` não faz nada.

**Sons de cadeia e de combo** (`AudioManager`, `SfxLibrary`):

- `SfxLibrary` (ScriptableObject, asset `Assets/!/Settings/SfxLibrary.asset`) tem os campos `_combination` (clipes dos elos de cadeia), `_comboSfx` (clipes da tela de combo) e `_chainPitchStep` (0,1). Cada momento aceita vários clipes; um é sorteado a cada toque.
- `BoardView.PlayMove` chama `PlayChained(SfxId.Combination, i)` para cada `CascadeStep` `i` da cascata, em sincronia com a animação de combinação. Por isso, o primeiro elo de uma jogada toca em 1x, e os seguintes sobem `ChainPitchStep` cada um.
- `PlayComboSfx(pitch)` é chamado por `ComboResultScreen.Show` com o pitch de `GetComboPitch`. Sem clipe atribuído em `ComboSfx`, não toca nada.
- Os sons de cadeia e de combo usam um pool de `AudioSource` (`GetIdleChainSource`), reaproveitando a primeira fonte que não está tocando.

Observação: o som de inserção (`SfxId.TileInsert`) toca quando a peça pousa, antes da cascata. Os elos de cadeia começam depois dele.

### 9.16 Reviver

Arquivos: `ReviveSelection.cs`, `ReviveConfig.cs`, `DestructionResult.cs`, `BoardController.cs`, `GameplayScreen.cs`, `GameOverScreen.cs`, `BoardView.cs`, `TileView.cs`, `OverlayFade.cs`, `SaveSystem.cs`

Fluxo, do game over ao jogo retomado:

1. `GameOverScreen` mostra o botão **Reviver**. Ao clicar, faz o fade-out e dispara `ContinueConfirmed`.
2. `GameplayScreen` espera `DestructionDelay` (em tempo real, `ReviveConfig`).
3. `ReviveSelection.Choose` escolhe as peças a remover (ver abaixo).
4. `GameplayScreen.DestroyTiles` chama `BoardController.TryDestroyTiles`. A remoção acontece de uma vez e a cascata é resolvida normalmente.
5. `BoardView.PlayDestruction` anima: toca `SfxId.TileDestroy`, faz a explosão de pétalas, o pulso de escala (`PunchScale`), a piscada para `BlinkColor` (`BlinkDuration`) e o fade-out (`DestroyDuration`). Depois anima a gravidade e as combinações da cascata.
6. Ao terminar a animação, o tabuleiro é salvo. Só então o revive é gasto (`SaveSystem.SaveRevives`). Se a cascata causou combinações, `ComboResultScreen` as mostra como em uma jogada normal.
7. Se a remoção não puder ser feita (por exemplo, nenhuma peça escolhida), a tela de game over volta a aparecer com o mesmo número de revives.

Escolha das peças (`ReviveSelection.Choose`):

- **Quantidade:** `floor(peças no tabuleiro × MaxDestroyedFraction)`, com mínimo `MinDestroyedTiles`, limitada ao total de peças.
- **Obrigatórias:** o topo de cada coluna que chegou ao overflow. Sem elas o tabuleiro continuaria em game over depois da gravidade. Por isso a quantidade pode ser maior que a calculada.
- **Demais:** sorteio (Fisher-Yates) com `IRandomSource`. Só a escolha é aleatória.

Parâmetros (`ReviveConfig`, asset `Assets/!/Settings/ReviveConfig.asset`, menu `Number Merge/Revive Config`):

| Parâmetro | Padrão (código) | Asset atual | Efeito |
|---|---:|---:|---|
| `MinDestroyedTiles` | 1 | 3 | Mínimo de peças removidas. |
| `MaxDestroyedFraction` | 0,2 | 0,2 | Fração máxima de peças removidas, arredondada para baixo. |
| `DestructionDelay` | 0,5 s | 0,7 s | Espera, após o fade-out, antes da remoção (tempo real). |

Revives:

- Cada jogador começa com `SaveSystem.DefaultRevives` (1). O valor é salvo em `NumberMerge.Revives`.
- O revive é gasto só depois que a remoção foi resolvida e salva (ver passo 6).
- “Novo Jogo” e o reinício pela pausa restauram o padrão.
- A tecla **F11** (editor e builds de desenvolvimento) reinicia a partir do game over sem gastar revive. Usa `_debugFreeRevive`. Só funciona se a partida estiver em game over.

Efeito visual: `TilePetalBurst.prefab` (UIParticle com `ParticleSystem`), criado em cada peça removida. A forma do emissor é um box cobrindo a peça, escalado por `PetalEmitterScale`. A instância é destruída depois que a partícula termina. Material: `ComboPetals.mat`.

Configuração visual (`BoardViewConfig`):

| Parâmetro | Padrão | Efeito |
|---|---:|---|
| `DestroyDuration` | 0,5 s | Fade-out das peças removidas. |
| `BlinkDuration` | 0,2 s | Tempo até a cor de piscada. A explosão começa junto. |
| `BlinkColor` | vermelho claro | Cor mantida durante o fade-out. |
| `PunchScale` | 1,2 | Escala máxima do pulso (volta para 1). |
| `PetalEmitterScale` | 0,2 | Tamanho do emissor em relação à peça. |

Como as peças removidas ficam visíveis durante a animação, `TileView.SetTint` é usado para a piscada. `ResetVisual` restaura a cor branca.

### 9.17 Undo

Arquivos: `UndoConfig.cs`, `BoardState.cs`, `GameplayScreen.cs`, `PieceQueueView.cs`, `BoardView.cs`, `SaveSystem.cs`, `UndoStateTests.cs`

- Botão **Undo** em `GameplayScreen.OnUndoClicked`, que chama `TryUndo`.
- Desfaz a última inserção: restaura tabuleiro, pontuação, fila e estado de aleatoriedade. O recorde não é revertido.
- Após cada jogada válida, o jogo guarda um snapshot da jogada anterior. O snapshot é descartado quando a jogada termina em game over. Qualquer remoção de peças (reviver ou Destroy) também o apaga.
- Animação: `BoardView.PlayUndo` (peça volta deslizando, com fade-in), em `UndoConfig.AnimationDuration`.
- Uma desfeita não conta como jogada para a recarga (seção 9.19).

Condições para o botão funcionar: há snapshot, restam usos, não há game over, não há animação nem prévia em andamento, e nenhum anúncio está aberto.

Configuração (`UndoConfig`, asset `Assets/!/Settings/UndoConfig.asset`):

| Parâmetro | Asset | Efeito |
|---|---:|---|
| `MaxUses` | 5 | Usos por instalação (ou após “Novo Jogo” e reinício pela pausa). |
| `AnimationDuration` | 0,35 s | Duração da animação de volta. |

Save: `NumberMerge.UndoUses` (contador) e os campos `Undo*` dentro de `NumberMerge.Board`.

### 9.18 Destroy

Arquivos: `DestroyConfig.cs`, `ReviveSelection.cs`, `ReviveConfig.cs`, `GameplayScreen.cs`, `BoardController.cs`, `DestroyTests.cs`

- Botão **Destroy** em `GameplayScreen.OnDestroyClicked`, que chama `TryDestroy`.
- Remove peças escolhidas pelo mesmo critério do reviver (`ReviveSelection`), mas fora do game over. A remoção usa `BoardController.TryDestroyTiles` e a animação é a mesma do reviver (seção 9.16).
- Gasta 1 uso somente depois que a remoção foi resolvida e salva.
- Limpa o snapshot de Undo (seção 9.17).

Condições para o botão funcionar: restam usos, não há game over, o jogo não está ocupado e há pelo menos `MinDestroyedTiles` peças no tabuleiro (valor de `ReviveConfig`).

Configuração (`DestroyConfig`, asset `Assets/!/Settings/DestroyConfig.asset`):

| Parâmetro | Asset | Efeito |
|---|---:|---|
| `MaxUses` | 1 | Usos por instalação (ou após “Novo Jogo” e reinício pela pausa). |

A quantidade de peças removidas vem de `ReviveConfig` (seção 9.16).

Save: `NumberMerge.DestroyUses`.

### 9.19 Recarga de Undo e Destroy

Arquivos: `RechargeConfig.cs`, `GameplayScreen.cs`, `PowerupRechargeFeedback.cs`, `BoardState.cs`, `RechargeTests.cs`

- Quando Undo ou Destroy estão zerados, o botão mostra o ícone de anúncio no lugar do contador. Tocar nele pede um anúncio recompensado (seção 9.20).
- Ao receber a recompensa, o contador volta ao máximo (`UndoConfig.MaxUses` ou `DestroyConfig.MaxUses`) e o jogo salva.
- **Feedback da recarga** (`PowerupRechargeFeedback`, um componente em cada botão): depois que o anúncio fecha (incluindo a tolerância de 2 s, seção 9.20) e de `FeedbackDelay`, o botão recarregado toca `SfxId.PowerupRecharge` (`recharge.wav`), solta pétalas (`TilePetalBurst.prefab`, em forma de disco) e dá um pulso de escala (`PunchScale` até voltar a 1). A rotina é `GameplayScreen.PlayRechargeFeedback`.
- O contador `MovesSinceRecharge` conta as inserções desde a última recarga. É compartilhado por Undo e Destroy e fica salvo em `BoardState`.

Condições para oferecer a recarga:

- O contador do botão está em zero.
- Houve pelo menos `MovesPerRecharge` inserções desde a última recarga.
- O anúncio está pronto (`CanShow`).
- Não há game over e o jogo não está ocupado.
- Para Undo: existe um snapshot. Para Destroy: há pelo menos 3 peças no tabuleiro.

Configuração (`RechargeConfig`, asset `Assets/!/Settings/RechargeConfig.asset`):

| Parâmetro | Asset | Efeito |
|---|---:|---|
| `MovesPerRecharge` | 20 (asset: 30) | Inserções necessárias desde a última recarga. Mínimo 1. |
| `FeedbackDelay` | 0,25 s (asset: 0,2 s) | Espera, após o anúncio fechar, antes do feedback do botão (tempo real). |
| `PetalEmitterScale` | 0,2 | Tamanho do emissor de pétalas em relação ao botão. |
| `PunchScale` | 1,2 (asset: 1,25) | Escala máxima do pulso do botão. |
| `PunchDuration` | 0,2 s | Duração total do pulso (subida e descida). |

### 9.20 Anúncios recompensados

Arquivos: `AdsManager.cs`, `RewardedAdService.cs`, `AdIconTilt.cs`, `GameOverScreen.cs`, `GameplayScreen.cs`
Prefab: `Assets/!/Prefabs/AdsManager.prefab` (presente em `Splash` e `Gameplay`)

- `AdsManager` (singleton) inicializa o LevelPlay (ironSource) com a App Key do asset e carrega o formato recompensado. Se houver uma segunda instância, ela se destrói.
- `RewardedAdService` cuida do carregamento e da exibição. Em caso de falha no carregamento, tenta de novo com espera de 2 s, dobrando a cada falha até o máximo de 60 s.
- Se o anúncio for fechado sem recompensa, há uma tolerância de 2 s antes de considerar o fechamento. Se a recompensa chegar depois do fechamento, o anúncio termina na hora (`HandleRewarded`).
- `_useTestAds` (padrão do código: `true`) pede anúncios de teste em **todas** as builds, inclusive as de release. `_enableTestSuite` (padrão `false`) só liga a suíte de teste do SDK em builds de depuração. O prefab `AdsManager.prefab` tem `_enableTestSuite` = 1 e não grava `_useTestAds`, então vale o padrão `true`. O valor é aplicado na inicialização: é preciso reiniciar o jogo depois de mudá-lo.
- `AdIconTilt` faz o ícone de anúncio balançar e pulsar (inclinação de 10°, escala de pico 1,08, 0,6 s, a cada 3 s).

Usos do anúncio no jogo:

1. **Reviver** (`GameOverScreen`): o botão “Reviver” só fica habilitado com revives > 0 e anúncio pronto. A remoção só acontece dentro do callback de recompensa, então fechar o anúncio sem recompensa não gasta nada.
2. **Recarga de Undo e Destroy** (seção 9.19).

Apenas o formato recompensado está ligado ao jogo.

### 9.21 Texto flutuante de pontuação

Arquivos: `ScoreFloater.cs`, `ScoreFloatConfig.cs`, `ScoreDisplayCounter.cs`, `GameplayScreen.cs`
Prefab: `Assets/!/Prefabs/UI/ScoreFloater.prefab`

- A cada combinação, um “+N” sai do painel de pontuação e voa até o texto de pontuação.
- `ScoreDisplayCounter` mantém dois valores: o exibido e os pontos em trânsito. O número na tela só sobe quando cada floater chega, então o total não “pula” antes da animação.
- O input fica bloqueado até todos os floaters chegarem (`WaitForScoreFloaters`). Se algum não chegar em 3 s (`FloaterWaitTimeout`, tempo escalado), o jogo mostra a pontuação real, registra um aviso no console e ignora as chegadas atrasadas desse lote (contador `_floaterGeneration`).
- Se o `ScoreFloater` não tiver o rótulo ou o callback de chegada falhar, o componente se destrói mesmo assim (`try/finally`).

Configuração (`ScoreFloatConfig`, asset `Assets/!/Settings/ScoreFloatConfig.asset`):

| Parâmetro | Asset | Padrão no código | Efeito |
|---|---:|---:|---|
| `SpawnOffset` | 90 | 40 | Distância (em unidades do canvas) abaixo do centro da âncora onde o floater nasce. |
| `Duration` | 0,5 s | 0,45 s | Tempo de voo (tempo escalado). |
| `MoveEase` | easeInQuad | easeInQuad | Curva do movimento. |
| `StartScale` / `EndScale` | 1 / 0,6 | 1 / 0,6 | Escala no início e na chegada. O floater some durante o voo. |

### 9.22 Tela de abertura (`Splash`)

Arquivos: `Assets/Scripts/Splash/SplashScreen.cs`, `Assets/!/Scenes/Splash.unity`

- Primeira cena do build (índice 0). Mostra o logo e carrega `Gameplay` pelo nome ao terminar.
- Sequência, com os valores serializados na cena: espera de 0,5 s, fade-in de 1 s, permanência de 2 s, fade-out de 1 s e espera final de 0,5 s.
- Não salva nada.

### 9.23 Localização

Arquivos: `LanguageManager.cs`, `LanguageSwitcher.cs`, `UiText.cs`, `LocalizedUiRefresher.cs`, `LanguageManagerTests.cs`, `LocalizationTableTests.cs`
Pasta: `Assets/!/Localization/` (Unity Localization)

- Idiomas, na ordem do botão: português (Brasil), espanhol e inglês.
- Primeira execução: usa o idioma do sistema (português → pt-BR, espanhol → es, qualquer outro → en).
- `GameplayScreen.Awake` chama `LanguageManager.Initialize()`, então o idioma salvo vale desde o primeiro texto da cena, e não só depois de abrir o menu de pausa.
- O botão `LanguageSwitcher` avança para o próximo idioma e salva a escolha em `NumberMerge.Language`.
- `UiText` e `LocalizedUiRefresher` atualizam os textos da tela quando o idioma muda.

Tabelas:

- `UI Shared Data` com 11 chaves: `status.resolving`, `status.release_to_drop`, `status.column_full`, `status.drag_to_choose_column`, `score.points`, `score.record`, `queue.next`, `game_over.title`, `pause.title`, `button.new_game`, `button.continue`.
- Tabelas por idioma: `UI_en`, `UI_es` e `UI_pt-BR`.
- Não há chaves para Undo nem para Destroy. Esses botões não têm texto localizado.

### 9.24 Bloqueio de input sobre a UI

Arquivos: `UiInputBlocker.cs`, `GameplayScreen.cs` (`IsPressBlocked`)

- `UiInputBlocker` é um componente de marcação colocado em um gráfico transparente sobre os painéis.
- `GameplayScreen.IsPressBlocked` ignora toques sobre `UiInputBlocker` e sobre qualquer `Selectable` (botões, sliders). Assim, tocar em um botão ou no painel de controles não inicia uma jogada.

### 9.25 Menu de pausa

Arquivo: `Assets/!/Scripts/UI/PauseMenu.cs`

- Botão de pausa abre o overlay. Enquanto aberto, `Time.timeScale` fica em 0 e `PauseMenu.IsPaused` é verdadeiro.
- Dois sliders controlam música e efeitos (`AudioManager`, canais `Music` e `Sfx`). Os valores são salvos pelo `AudioManager`.
- Fechar retoma a partida (fade-out).
- **Reiniciar:** apaga o tabuleiro em andamento, restaura os revives para o padrão, apaga os contadores de Undo e Destroy, mantém o recorde e recarrega `Gameplay`. Ao reiniciar, o botão é desabilitado para evitar duas cargas de cena.
- Ao iniciar a cena que contém o `PauseMenu`, `Time.timeScale` volta a 1, para que a partida nunca comece pausada.

## 10. Cena e layout

### Objetos da cena `Gameplay`

Objetos identificados no arquivo da cena:

- `Main Camera`
- `GameCanvas`, com `Canvas`, `CanvasScaler`, `GraphicRaycaster` e `GameplayScreen`
- `BackgroundSprite` (com `FullscreenBackground`)
- `Board` (com `BoardView`)
- `Title`, `ScoreText`, `RecordText`, `StatusText`
- `QueueRoot` (com `PieceQueueView`)
- `GameOverScreen`, com `Overlay`, `Panel`, `ScoreText`, `RecordText`, `Title` e `RestartButton`
- Botões de **Undo** e **Destroy**, com contador ou ícone de anúncio, e cada um com um `PowerupRechargeFeedback` (seções 9.17 a 9.19)
- `PauseMenu`, com botão de pausa, overlay, sliders de música e efeitos, fechar e reiniciar (seção 9.25)
- `LanguageSwitcher` (seção 9.23) e textos com `UiText` e `LocalizedUiRefresher`
- `UiInputBlocker` sobre os painéis de controle (seção 9.24)
- `ScoreFloater` (prefab `UI/ScoreFloater`) criado em tempo de execução por combinação (seção 9.21)
- `AdsManager` (prefab instanciado; também em `Splash`) (seção 9.20)
- `AudioManager`
- `ContinueButton` (sem script associado no código atual)
- `EventSystem`, com `InputSystemUIInputModule`

A cena `Splash` contém o logo, o `SplashScreen` e o `AdsManager` (seção 9.22).

O gameplay lê o ponteiro diretamente. O `EventSystem` existe para a UI de botões.

### Layout

- A posição e o tamanho do tabuleiro são definidos no `RectTransform` de `Board`.
- A posição da fila atual é derivada do topo do tabuleiro (`GetDropStartLocalY`), e a próxima fica deslocada para a direita e para cima (`+280` em X, `+75` em Y do ponto de entrada).
- As escalas são: atual `1`, próxima `0.7`.
- Os valores numéricos anteriores (por exemplo, o tabuleiro de `444×714` com células de `84 px`) não foram reverificados nesta atualização, porque o tamanho das células agora é calculado a partir do `RectTransform`.

## 11. Input e animações

### Input

- O projeto usa o novo Input System.
- `GameplayScreen.Update` lê `Pointer.current` (mouse e toque).
- Não há botões de coluna. A coluna é escolhida pela posição horizontal do ponteiro, convertida para coordenadas locais do tabuleiro e limitada entre `0` e `4`.
- A prévia só é atualizada quando a coluna muda.
- Soltar confirma a jogada. Se a coluna estiver cheia, a peça volta ao centro.

O caminho de input foi implementado com a API padrão do Input System, mas a simulação automatizada de toque no Editor não foi confiável. O teste de toque real deve ser manual.

### Animações

| Animação | Implementação |
|---|---|
| Prévia horizontal | LeanTween `move`, `easeOutQuad`, `0.12s` |
| Retorno ao centro | LeanTween `move`, `easeOutQuad`, `0.12s` |
| Promoção da fila | LeanTween `move` + `scale`, `easeOutBack`, `0.3s` |
| Inserção no tabuleiro | LeanTween `move` + `scale` + `value`, duração `InsertDuration` (0,18s) |
| Combinação | Coroutine com interpolação smoothstep, duração `MergeDuration` (0,12s) |
| Pop do resultado | Coroutine com interpolação, duração `PopDuration` (0,12s) |
| Gravidade | Coroutine com interpolação smoothstep, duração `GravityDuration` (0,12s) |
| Tela de combo | LeanTween de alpha e escala (`easeOutBack` na escala), com tempos de `ComboResultConfig` (asset: 0,3 s + 0,7 s + 0,3 s) |
| Feedback de recarga (Undo/Destroy) | Pétalas (`TilePetalBurst`) e pulso de escala no botão (LeanTween, `easeOutQuad` e depois `easeInQuad`), em tempo não escalado, com `RechargeConfig` |

As durações marcadas acima vêm do `BoardViewConfig`, salvo indicação contrária.

As animações de combinação e gravidade continuam em coroutines com interpolação manual. Isso foi mantido porque o fluxo já estava estável.

## 12. Como executar e testar

1. Abrir o projeto no Unity `6000.3.10f1`.
2. Abrir `Assets/!/Scenes/Gameplay.unity`.
3. Entrar em Play Mode.
4. Pressionar e arrastar com mouse ou toque; soltar para inserir.
5. Verificar:
   - Fila inicial com duas peças.
   - Prévia acompanhando a coluna.
   - Inserção na coluna escolhida.
   - Fila avançando após uma jogada válida.
   - Combinações, cascatas e pontuação.
   - Combos: jogada com 2 combinações sem tela; jogada com 3 ou mais mostra “3x”, “4x”, … no centro, sem travar a próxima jogada.
   - Sons de cadeia: cada combinação de uma mesma jogada sobe o pitch (1x, 1,1x, 1,2x, …).
   - Som de combo: o pitch sobe a partir do 3º combo na jogada (padrão), até 2x.
   - Coluna cheia mantendo a peça atual.
   - Recorde mantido após fechar e reabrir o jogo.
   - Partida retomada após fechar e reabrir o jogo.
   - Game over com pontos e recorde, e “Novo Jogo”.
   - Reviver no game over: peças removidas com piscada e pétalas, cascata resolvida, revive gasto (1 por jogador). Com 0 revives, o botão fica desabilitado.
    - F11 (editor ou build de desenvolvimento): reviver sem gastar revive.
    - F12 abrindo o overlay de debug, com “limpar dados e reiniciar”.
    - Splash: logo e transição automática para `Gameplay`.
    - Texto “+N” voando do painel de pontuação até o texto de pontuação, e o número só subindo na chegada.
    - Undo: desfaz a última jogada, restaura pontuação e fila, e gasta 1 uso (5 no total).
    - Destroy: remove peças escolhidas, gasta 1 uso (o asset atual tem 1 uso no total), e não pode ser usado com menos de 3 peças.
    - Recarga: com Undo ou Destroy zerados, tocar no ícone de anúncio oferece a recarga após 30 inserções. Ao fechar o anúncio com recompensa, o botão recarregado solta pétalas, pulsa e toca o som de recarga.
    - Novo Jogo (game over) e reinício pela pausa: Undo e Destroy voltam ao máximo.
    - Combo: com 2 combinações na jogada, aparece “2x”; o som e a vibração acompanham a tela (vibração de 0,1 s em 2x, 0,15 s em 3x, em Android).
    - Reviver e recarga pedem anúncio recompensado; sem anúncio pronto, o botão fica indisponível.
    - Pausa: sliders de música e efeitos, fechar, e reiniciar (restaura revives, undo e destroy; mantém o recorde).
    - Idioma: troca pelo botão, na ordem pt-BR, es, en, com a escolha mantida após reiniciar o jogo.
    - Toques em botões e painéis não iniciam jogada.

Testes automatizados:

1. Abrir Window > General > Test Runner.
2. Selecionar a aba EditMode e executar todos os testes, ou filtrar pela assembly `Assembly-CSharp-Editor`.
3. Resultado esperado: todos os testes aprovados. A geração de peças tem 72 testes (`BoardPressureCalculatorTests`, `PieceDifficultyEvaluatorTests`, `CandidateSelectionTests`, `PieceGeneratorTests`, `PieceGenerationConfigTests`).

Demais testes, na mesma assembly:

- Combos: `ComboCounterTests` (contagem de combos por cascata e reset) e `ComboResultConfigTests` (limiar, pitch e limite do pitch).
- Teto e reviver: `MergeCeilingTests`, `ReviveSelectionTests` e `TileDestructionTests`.
- Destroy, recarga e undo: `DestroyTests`, `RechargeTests` e `UndoStateTests`.
- Localização: `LanguageManagerTests` e `LocalizationTableTests`.
- Pontuação: `ScoreDisplayCounterTests` (valor exibido e pontos em trânsito).
- Áudio: `SfxLibraryTests`.

Os testes exigem a janela do Editor em foco. Sem foco, a execução fica bloqueada.

Build: `EditorBuildSettings.asset` contém `Assets/!/Scenes/Splash.unity` (índice 0) e `Assets/!/Scenes/Gameplay.unity` (índice 1).

## 13. Verificações realizadas

As verificações abaixo foram feitas em 2026-10-28, com o Unity Editor conectado, após a mudança na geração de peças:

| Verificação | Estado |
|---|---|
| Compilação sem erros | Verificada: 0 erros, em `Assembly-CSharp` e `Assembly-CSharp-Editor` |
| Testes EditMode da geração de peças | 72 de 72 aprovados em 2026-10-28 (assembly `Assembly-CSharp-Editor`) |
| Testes dos recursos de 2026-10-30 a 2026-12-06 (undo, destroy, recarga, localização, pontuação, feedback de recarga) | Existem, mas não foram executados nas atualizações do documento |
| Conferência de valores dos assets (atualização de 2026-12-06) | Feita por leitura dos YAML: valores de `RechargeConfig`, `DestroyConfig`, `ComboResultConfig`, `PieceGenerationConfig`, `ReviveConfig`, `UndoConfig`, `ScoreFloatConfig` e `BoardViewConfig`, e referências de `Gameplay.unity` para `PowerupRechargeFeedback` |
| Referências ausentes na cena | Não verificadas com o Unity aberto (último registro: 0, versão anterior) |
| Referências de inspector em `Gameplay.unity` | Presentes para `AudioManager`, `BoardView`, `PieceQueueView`, `PowerupRechargeFeedback` (Undo e Destroy) e `GameplayScreen` (verificado por leitura do YAML) |
| Toque real no Editor | Pendente de teste manual |

## 14. Limitações e próximos passos

### Prioridade alta

1. Verificar referências ausentes na cena com o Unity aberto.
1a. Playtest da geração adaptativa. Ajustar primeiro `Temperature` e, depois, os pesos de congestionamento (alta pressão) e de flexibilidade (baixa pressão), no asset `PieceGenerationConfig`.
2. Testar toque real em dispositivo ou no Editor com mouse.
3. Definir a orientação e a resolução alvo, e revisar o CanvasScaler.
4. Testar um build com `Splash` e `Gameplay` (inclui o ciclo de save, game over, reinício e anúncio recompensado em dispositivo).
5. Desligar o modo de anúncios de teste antes de publicar: `AdsManager._useTestAds` (padrão `true`, vale em todas as builds). Ver seção 9.20.

### Prioridade média

6. Remover ou ligar o `ContinueButton`, que existe na cena `Gameplay` sem script associado.
7. Adicionar testes automatizados para `BoardModel`, `MergeResolver`, `CascadeResolver`, `ScoreService` e `BoardState`.
8. Conferir o clipe de `SfxId.GameOver` (a `GameOverScreen` já o toca) e ligar os formatos intersticial e banner do `AdsManager`, se forem usados.
9. Adicionar textos localizados para Undo e Destroy (hoje não há chaves na tabela).
10. Rever os valores do `ReviveConfig`, do `ScoreFloatConfig`, do `RechargeConfig`, do `DestroyConfig`, do `ComboResultConfig` e do `AbsentValueWeight`: o código e o asset têm padrões diferentes (ver seções 9.3, 9.6, 9.16, 9.18, 9.19, 9.21 e 9.15). O asset é o que vale em tempo de execução. Ao mudar um padrão do código, o asset existente não muda sozinho.

### Prioridade baixa

11. Decidir se o “bad tile” entra no jogo ou se o campo `BadTileSprite` é removido.
12. Avaliar pooling de tiles e de floaters de pontuação.
13. Remover assets não utilizados ou documentar seu propósito (por exemplo, `Particles`, `scrath.png` e `tile click.mp3`).
14. Desligar ou remover o overlay de debug em builds finais.
15. Remover os usos de `using UnityEngine.InputSystem;` duplicados em `GameplayScreen.cs`, e conferir se `RequestRecharge` deve dar feedback quando o anúncio recusar a exibição.

## 15. Referência rápida

| Arquivo | Responsabilidade |
|---|---|
| `Assets/!/Scripts/Gameplay/BoardModel.cs` | Estado e operações básicas do tabuleiro |
| `Assets/!/Scripts/Gameplay/BoardController.cs` | Orquestra jogada, cascata, pontuação e game over |
| `Assets/!/Scripts/Gameplay/CascadeResolver.cs` | Resolve cascatas com proteções |
| `Assets/!/Scripts/Gameplay/MergeResolver.cs` | Escolhe e aplica uma combinação |
| `Assets/!/Scripts/Gameplay/MergeMath.cs` | Fórmula e limites de combinação |
| `Assets/!/Scripts/Gameplay/PieceGenerator.cs` | Fila de peças (atual e próxima); orquestra a geração |
| `Assets/!/Scripts/Gameplay/PieceGenerationSettings.cs` | Todos os parâmetros de ajuste da geração |
| `Assets/!/Scripts/Gameplay/BoardPressureCalculator.cs` | Pressão do tabuleiro (bruta e normalizada) |
| `Assets/!/Scripts/Gameplay/PieceDifficultyEvaluator.cs` | Componentes F, M, C, P e score de cada candidato |
| `Assets/!/Scripts/Gameplay/CandidateSelection.cs` | Softmax e piso uniforme das probabilidades |
| `Assets/!/Scripts/Gameplay/PieceGenerationDecision.cs` | Registro de diagnóstico de cada geração |
| `Assets/!/Scripts/Gameplay/PieceGenerationConfig.cs` | ScriptableObject com os parâmetros de balanceamento |
| `Assets/!/Settings/PieceGenerationConfig.asset` | Asset de balanceamento usado pelo `GameplayScreen` |
| `Assets/!/Scripts/Gameplay/SpawnTable.cs` | Elegibilidade e probabilidades base |
| `Assets/!/Scripts/Managers/ComboCounter.cs` | Contador de combos da jogada atual |
| `Assets/!/Scripts/UI/ComboResultScreen.cs` | Tela “NNx” no centro após a jogada |
| `Assets/!/Scripts/UI/ComboResultConfig.cs` | ScriptableObject com tempos, limiar e pitch do combo |
| `Assets/!/Settings/ComboResultConfig.asset` | Asset de configuração usado pelo `ComboResultScreen` |
| `Assets/!/Scripts/Managers/Haptics.cs` | Vibração com duração escolhida (Android) |
| `Assets/!/Scripts/UI/PowerupRechargeFeedback.cs` | Pétalas, som e pulso do botão de Undo/Destroy ao recarregar |
| `Assets/!/Scripts/Audio/SfxLibrary.cs` | Clipes dos efeitos sonoros, incluindo cadeia, combo e recarga |
| `Assets/!/Settings/SfxLibrary.asset` | Asset de efeitos sonoros |
| `Assets/!/Tests/Editor/` | Testes EditMode da geração de peças |
| `Assets/!/Scripts/Gameplay/RandomSource.cs` | Fonte de aleatoriedade substituível |
| `Assets/!/Scripts/Gameplay/BoardSnapshot.cs` | Cópia do tabuleiro para animação |
| `Assets/!/Scripts/Gameplay/MoveResult.cs` | Dados de uma jogada completa |
| `Assets/!/Scripts/Gameplay/CascadeResult.cs` | Resultado agregado da cascata |
| `Assets/!/Scripts/Gameplay/CascadeStep.cs` | Snapshots de uma etapa da cascata |
| `Assets/!/Scripts/Gameplay/MergeOutcome.cs` | Dados de uma combinação |
| `Assets/!/Scripts/Managers/ScoreService.cs` | Pontuação e recorde |
| `Assets/!/Scripts/Save/SaveSystem.cs` | Leitura e escrita do recorde e do save da partida |
| `Assets/!/Scripts/Save/BoardState.cs` | Formato serializado da partida em andamento |
| `Assets/!/Scripts/Audio/AudioManager.cs` | Música e volumes via AudioMixer |
| `Assets/!/Scripts/UI/GameplayScreen.cs` | Controlador da cena, input e salvamento |
| `Assets/!/Scripts/UI/BoardView.cs` | Visual do tabuleiro e animações |
| `Assets/!/Scripts/UI/BoardViewConfig.cs` | ScriptableObject com grade e durações do tabuleiro |
| `Assets/!/Data/BoardViewConfig.asset` | Asset de configuração usado pelo `BoardView` |
| `Assets/!/Scripts/UI/PieceQueueView.cs` | Fila visual de duas peças |
| `Assets/!/Scripts/UI/TileView.cs` | Visual individual de tile |
| `Assets/!/Scripts/UI/TileTheme.cs` | Sprites e cores das peças e do tabuleiro |
| `Assets/!/Scripts/UI/GameOverScreen.cs` | Tela de game over, “Novo Jogo” e “Reviver” |
| `Assets/!/Scripts/Gameplay/ReviveSelection.cs` | Escolha das peças removidas pelo reviver |
| `Assets/!/Scripts/Gameplay/ReviveConfig.cs` | ScriptableObject com os parâmetros do reviver |
| `Assets/!/Settings/ReviveConfig.asset` | Asset de balanceamento do reviver |
| `Assets/!/Scripts/Ads/AdsManager.cs` | Inicialização do LevelPlay (ironSource) |
| `Assets/!/Scripts/UI/OverlayFade.cs` | Fade in/out de overlays (game over e pausa) |
| `Assets/!/Scripts/UI/ScorePulse.cs` | Pulso de escala nos textos de pontuação e recorde |
| `Assets/!/Scripts/UI/ScoreFormatter.cs` | Formatação de milhar da pontuação |
| `Assets/!/Scripts/UI/DebugScreen.cs` | Overlay de debug (F12) |
| `Assets/!/Scripts/UI/FullscreenBackground.cs` | Fundo em tela cheia |
| `Assets/!/Prefabs/Tile.prefab` | Prefab base do tile |
| `Assets/!/Themes/DefaultTileTheme.asset` | Tema padrão |
| `Assets/!/Scenes/Gameplay.unity` | Cena jogável atual |
| `Assets/!/Scenes/Splash.unity` | Tela de abertura (primeira cena do build) |
| `Assets/Scripts/Splash/SplashScreen.cs` | Sequência da tela de abertura |
| `Assets/!/Scripts/Gameplay/UndoConfig.cs` | Usos e duração do Undo |
| `Assets/!/Settings/UndoConfig.asset` | Asset do Undo |
| `Assets/!/Scripts/Gameplay/DestroyConfig.cs` | Usos do Destroy |
| `Assets/!/Settings/DestroyConfig.asset` | Asset do Destroy |
| `Assets/!/Scripts/Gameplay/RechargeConfig.cs` | Jogadas até a recarga de Undo e Destroy |
| `Assets/!/Settings/RechargeConfig.asset` | Asset da recarga |
| `Assets/!/Scripts/Ads/RewardedAdService.cs` | Carregamento e exibição do anúncio recompensado |
| `Assets/!/Scripts/UI/PauseMenu.cs` | Pausa, volumes e reinício |
| `Assets/!/Scripts/UI/ScoreFloater.cs` | Texto flutuante “+N” |
| `Assets/!/Scripts/UI/ScoreDisplayCounter.cs` | Pontuação exibida e pontos em trânsito |
| `Assets/!/Scripts/UI/ScoreFloatConfig.cs` | Parâmetros do texto flutuante |
| `Assets/!/Settings/ScoreFloatConfig.asset` | Asset do texto flutuante |
| `Assets/!/Scripts/Localization/LanguageManager.cs` | Idioma atual e troca |
| `Assets/!/Scripts/UI/LanguageSwitcher.cs` | Botão de troca de idioma |
| `Assets/!/Scripts/UI/UiText.cs`, `LocalizedUiRefresher.cs` | Textos localizados |
| `Assets/!/Scripts/UI/UiInputBlocker.cs` | Bloqueio de toques sobre a UI |
| `Assets/LeanTween` | Biblioteca de animações |

## 16. Mudanças desde a versão anterior

Esta seção resume o que mudou em relação ao documento de 2026-10-23.

#### Atualização de 2026-12-06

Cobre os commits de `44b1573` até `d39238a`, e uma alteração ainda não commitada.

- **Recarga com feedback:** ao receber a recompensa, o botão de Undo ou Destroy solta pétalas, toca `SfxId.PowerupRecharge` e pulsa. Novo componente `PowerupRechargeFeedback`. Seção 9.19.
- **Recarga em 30 jogadas (asset):** `RechargeConfig.MovesPerRecharge` subiu de 20 para 30 no asset. Seções 6, 9.19 e 12.
- **Destroy com 1 uso (asset):** `DestroyConfig.MaxUses` passou de 2 para 1 no asset. Seções 2, 9.18 e 12.
- **Vibração na tela de combo:** `Haptics` vibra com duração proporcional ao multiplicador. Seções 6, 9.15 e 15.
- **Tela de combo mais curta e com limiar menor (asset):** fade-in e fade-out de 0,3 s, hold de 0,7 s, e `MinCombosToShow` = 1. A tela aparece a partir de 2 combinações. Seções 6 e 9.15.
- **Pontuação com tempo limite:** `WaitForScoreFloaters` desiste dos floaters após 3 s. Seção 9.21.
- **Animações com `try/finally`:** o input é liberado mesmo se uma animação falhar. Seção 9.10.
- **Idioma aplicado no `Awake` do jogo:** Seção 9.23.
- **Anúncios:** `_useTestAds` (padrão `true`, vale em todas as builds) e recompensa tardia termina o anúncio na hora (`RewardedAdService`). Seção 9.20.
- **Versão de build:** `bundleVersion` = `.8` (pasta `Builds/0.8`).
- **Uncommitted:** “Novo Jogo” agora também apaga `NumberMerge.UndoUses` e `NumberMerge.DestroyUses`, como o reinício pela pausa. Esta é a resolução da inconsistência que estava pendente. Seções 6, 8, 9.11 e 9.25.

#### Atualização de 2026-11-04

Cobre os commits de `ac53b03` até `e1ac6ba`.

- **Undo (`e1ac6ba`):** desfaz a última jogada, com 5 usos. Seção 9.17.
- **Destroy (`e1ac6ba`, `ac53b03`):** remove peças escolhidas manualmente, com 2 usos. Seção 9.18.
- **Recarga por anúncio (`e1ac6ba`):** Undo e Destroy voltam ao máximo após 20 inserções, pelo anúncio recompensado. Seção 9.19.
- **Anúncio recompensado (`e683d17`, `2c2af2f`):** `RewardedAdService` e `AdIconTilt`. Usado no reviver e nas recargas. Seção 9.20.
- **Texto flutuante de pontuação (`2b54b14`):** “+N” voa até o placar a cada combinação, e o input espera a chegada. Seção 9.21.
- **Tela de abertura (`ff13f68`):** `Splash` é a primeira cena do build. `MainMenu` foi removida. Seção 9.22.
- **Localização (`63d5dba`, `433c236`):** português (Brasil), espanhol e inglês, com botão de troca. Seção 9.23.
- **Bloqueio de input sobre a UI (`5946b5c`):** toques em botões e painéis não iniciam jogada. Seção 9.24.
- **Menu de pausa (`433c236`, `112258a`, `e1ac6ba`):** sliders de volume, reinício com Undo e Destroy. Seção 9.25.
- **Pontuação (`f936a21`):** formatação e ajustes de desempenho.
- **Persistência:** novas chaves `NumberMerge.UndoUses`, `NumberMerge.DestroyUses`, `NumberMerge.Language` e `NumberMerge.Volume.<canal>`. O `BoardState` passa a guardar o contador de recarga e o snapshot de Undo. Seção 8.
- **Build:** `Splash` (índice 0) e `Gameplay` (índice 1). Seção 12.

#### Atualização de 2026-10-30

- **Reviver no game over (`8b65171`, `31d2434`):** a tela de game over tem o botão “Reviver”. Ele remove peças aleatórias (`ReviveSelection`, com o topo das colunas em overflow sempre incluído) e resolve a cascata. O revive é gasto só depois que o tabuleiro é salvo. Cada jogador começa com 1, salvo em `NumberMerge.Revives`. Detalhes na seção 9.16.
- **Game over não apaga mais o save (`31d2434`):** o save fica no estado anterior à jogada que causou o game over. Antes era apagado. Seções 6, 8 e 9.11 atualizadas.
- **“Novo Jogo” separado de “Reviver” (`31d2434`):** o botão de reinício da tela de game over apaga o save e restaura os revives. Reinício pela pausa também restaura os revives.
- **Efeito visual do reviver (`31d2434`):** explosão de pétalas (`TilePetalBurst.prefab`, material `ComboPetals.mat`), pulso de escala, piscada vermelha e fade-out das peças removidas. Novos campos em `BoardViewConfig`. Novo som `SfxId.TileDestroy`.
- **Teto de combinação configurável (`9a6f062`):** `MergeCeilingValue` em `PieceGenerationSettings` substitui o `8192` fixo. Vale para as combinações, para o teto de geração e para o cálculo de pontos máximos. O asset atual usa `16384`. `BoardController`, `MergeResolver` e `SpawnTable` recebem o valor por construtor ou parâmetro.
- **Anúncios (`9a6f062`):** `AdsManager` inicializa o LevelPlay (ironSource) com App Key e user ID. Pacotes e arquivos de dependência Android foram adicionados. Nenhum formato de anúncio está ligado ao jogo.
- **Pausa com fade (`c6ce95d`):** `OverlayFade` faz fade e escala no overlay de pausa e no de game over, em tempo não escalado. Ao reiniciar pela pausa, o botão é desabilitado para evitar duas cargas de cena.
- **Pontuação e recorde (`3c7ff13`, `4ab6035`):** são dois textos separados. A formatação de milhar segue a cultura (`ScoreFormatter`). `ScorePulse` pulsa quando sobem.
- **Efeito de combo (`3f6e75e`, `83c8ee7`):** a tela de combo dispara uma explosão de partículas (`ComboPetals`) a cada exibição. A curva de entrada é configurável (`FadeInEase`, padrão `easeOutBack`).
- **Testes novos:** `MergeCeilingTests`, `ReviveSelectionTests` e `TileDestructionTests`. `SpawnTableTests` e `PieceGeneratorTests` foram atualizados para o novo teto.
- **Tecla F11 (`31d2434`):** reviver a partir do game over sem gastar revive, em editor e builds de desenvolvimento.

#### Atualização de 2026-10-29

- **Combos e cadeias (2026-10-29):** `ComboCounter` conta as combinações além da primeira em cada jogada. A tela `ComboResultScreen` mostra “NNx” no centro quando a jogada tem 3 ou mais combinações (`MinCombosToShow` = 2 combos). Cada combinação da cascata toca `Combination` com pitch crescente por elo (`ChainPitchStep`), e a tela toca `ComboSfx` com pitch crescente a partir do 3º combo (`ComboResultConfig`). Detalhes nas seções 6 (“Combos e cadeias”) e 9.15.

- **Configuração do tabuleiro em ScriptableObject (2026-10-29):** `ColumnCount`, `VisibleRowCount`, `Spacing`, `CellSizeOverride` e as quatro durações de animação saíram do `BoardView` e foram para o `BoardViewConfig` (`Assets/!/Data/BoardViewConfig.asset`). O `BoardView` carrega esses valores em `Start` (também no primeiro acesso, antes de `Start`). O asset foi criado com os valores que a cena usava, incluindo `Spacing` = 3. Detalhes na seção 9.7.

- **Geração de peças com pressão do tabuleiro (2026-10-28):** a escolha final passou a depender da pressão do tabuleiro. A pressão combina altura, densidade e desequilíbrio. Cada candidato é pontuado em frequência, flexibilidade de combinação, congestionamento e progressão, com pesos que mudam com a pressão. A seleção usa softmax com temperatura 0,8. A elegibilidade e a probabilidade base continuam vindo de `SpawnTable`, sem alteração de regra. Detalhes na seção 6 e na seção 9.3.
- **Balanceamento por asset (2026-10-28):** os parâmetros da geração de peças estão no ScriptableObject `PieceGenerationConfig` (`Assets/!/Settings/PieceGenerationConfig.asset`). O `GameplayScreen` o usa para criar o `PieceGenerator`.
- **Peças fora do tabuleiro (2026-10-28):** potências de 2 abaixo do limite agora podem nascer mesmo sem estar no tabuleiro, com peso `AbsentValueWeight`. Antes só nascia o que já estava no tabuleiro, mais o `2`.
- **Teto de geração (2026-10-28):** o teto passou de "menor que a segunda maior peça" para "até a segunda maior peça, inclusive". Medição com jogadas aleatórias nas 25 primeiras peças de 300 partidas: peças com uma única opção caíram de 63% para 30%, e o `2` de 83% para 59%.
- **Teto configurável (2026-10-28):** o teto de geração deixou de ser a segunda maior peça e passou a ser `maior peça × 2^SpawnCeilingLevelOffset` (padrão -1), exposto no asset `PieceGenerationConfig`. Positivos permitem valores acima da maior peça; negativos, valores abaixo dela.
- **Teto fixo de geração (2026-10-28):** `SpawnHardCeiling` limita o maior valor que pode nascer, independentemente do tabuleiro. Não afeta as combinações. Padrão `0` (sem teto).
- **Testes automatizados:** 72 testes EditMode para a geração de peças.
- **Geração de peças:** deixou de ser fixa (90% `2`, 10% `4`). Passou a ser adaptativa (`SpawnTable`), com o `2` com no mínimo 20%.
- **Fórmula de combinação corrigida na documentação:** o resultado é `valor × 2^(participantes − 1)`. A versão anterior descrevia `valor × (participantes − 1) × 2`, que dá resultados diferentes para 4 e 5 participantes (por exemplo, 16 em vez de 12 para 4 participantes com `2`).
- **Recorde persistido:** deixou de ser apenas em memória. Salvo em `PlayerPrefs`.
- **Partida retomável:** o tabuleiro, a fila e a pontuação são salvos após cada jogada e restaurados ao abrir o jogo.
- **Game over:** agora tem tela própria com pontos, recorde e reinício.
- **Overlay de debug (F12):** adicionado.
- **Áudio:** `AudioManager` com AudioMixer e música de fundo. Efeitos sonoros ainda não estão ligados.
- **Textos:** a UI usa TextMeshPro, não mais `UnityEngine.UI.Text`.
- **Tema:** as cores e sprites das peças vêm de `TileTheme` (ScriptableObject).
- **Tamanho das células:** calculado a partir do `RectTransform` do tabuleiro, não mais fixo em `84 px`.
- **Build:** `EditorBuildSettings.asset` agora aponta para `Gameplay.unity` (antes apontava para `SampleScene.unity`).
- **Histórico de commits:** `6d8951b Game Over and Save system`, `2a61669 icon` e `9d541ef bug fix` foram incluídos nesta atualização.
