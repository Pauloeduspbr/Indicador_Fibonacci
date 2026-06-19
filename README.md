# FiboIndicator — Multi-Source Fibonacci Confluence for MetaTrader 5

> A MetaTrader 5 indicator that maps **Fibonacci confluence**: it detects swings from three
> independent methods, draws Fibonacci retracements/extensions/projections and classic Pivot
> Points, and highlights **price clusters** (zones where several Fibonacci relationships from
> distinct swings converge). All heavy computation runs in a native high-performance engine
> (`fibo_engine.dll`); the indicator only draws on the chart. **It does not place orders.**
>
> Um indicador para MetaTrader 5 que mapeia **confluência de Fibonacci**: detecta topos/fundos
> por três métodos independentes, desenha retrações/extensões/projeções de Fibonacci e Pivot
> Points clássicos, e destaca **clusters de preço** (zonas onde várias relações de Fibonacci de
> pernas distintas convergem). Todo o cálculo pesado roda num motor nativo de alta performance
> (`fibo_engine.dll`); o indicador apenas desenha no gráfico. **Não envia ordens.**

---

## 🇧🇷 Português

### O que é
O **FiboIndicator** é uma ferramenta de **análise** (não negocia) que reúne, num só painel
gráfico, as principais formas de confluência de Fibonacci:

- **Swings multi-fonte** — detecta topos e fundos por **três** métodos: **ZigZag** (padrão
  MetaQuotes), **Fractais** (Bill Williams) e **barra-pivô** (força N). Quando 2+ métodos
  concordam no mesmo ponto, ele é marcado como **confluência**.
- **Níveis de Fibonacci** — traça **retrações** (0.236 / 0.382 / 0.5 / 0.618 / 0.786),
  **extensões** (1.272 / 1.618 / 2.618 / 4.236) e **projeções** a partir da maior perna recente.
- **Pivot Points clássicos** (Floor) — PP + suportes/resistências, com sessão **Diária /
  Semanal / Mensal** selecionável.
- **Clusters de preço (Setup de confluência, estilo Boroden)** — destaca **zonas** onde
  **≥3 relações de Fibonacci de pernas distintas** convergem numa faixa estreita (largura
  proporcional ao **ATR**, então se auto-ajusta a cada ativo). A zona é colorida como
  **suporte** (abaixo do preço) ou **resistência** (acima), e marcada como **acionável**
  quando alinhada à tendência (topos/fundos ascendentes = alta; descendentes = baixa).

### Como funciona (visão geral)
A cada **barra fechada** (não repinta a barra em formação), o motor recebe o candle, atualiza
os swings de forma incremental, recalcula os níveis de Fibonacci da perna dominante, atualiza
os Pivot Points e procura clusters de confluência. O que deve ser desenhado é decidido pelo
motor e apenas **executado** pelo indicador (linhas, retângulos, rótulos e setas). Toda a
lógica vive na DLL nativa (x64), por isso é rápido mesmo com muito histórico.

### Instalação (sem compilar nada)
1. Baixe este repositório (botão **Code → Download ZIP**) ou os dois arquivos da pasta `MQL5/`.
2. No MetaTrader 5: **Arquivo → Abrir Pasta de Dados** (abre a pasta do terminal).
3. Copie os arquivos mantendo a estrutura:
   - `MQL5/Libraries/fibo_engine.dll`  →  `<Pasta de Dados>/MQL5/Libraries/`
   - `MQL5/Indicators/FiboIndicator/FiboIndicator.ex5`  →  `<Pasta de Dados>/MQL5/Indicators/FiboIndicator/`
4. Ative o uso de DLL: **Ferramentas → Opções → Expert Advisors → "Permitir importação de DLL"**
   (ou marque "Allow DLL imports" na janela do indicador ao anexá-lo).
5. No **Navegador** do MT5, clique com o botão direito → **Atualizar**. Arraste **FiboIndicator**
   para um gráfico.

### Principais parâmetros (configuração no MT5)
- **ZigZag**: Depth (12), Deviation (5), Backstep (3) — padrões oficiais MetaQuotes.
- **Fractal**: barras de cada lado (2).
- **Barra-pivô**: força N (barras de cada lado).
- **Merge/Confluência**: tolerância em barras e em ticks (junta swings próximos).
- **Pivot Points**: fonte (Diária/Semanal/Mensal), nº de níveis R/S (1–3).
- **Fibonacci**: quais ratios desenhar, projeção on/off, cores, nº máx. de níveis, perna mínima.
- **Cluster**: ligar/desligar, `TolAtrMult` (largura da zona × ATR), `AtrPeriod`, `MinHits`
  (mínimo de relações coincidentes, ≥3), lookback de pernas, cores de suporte/resistência.
- **Avançado/experimental** (`InpSim_*`, `InpPos_*`, `InpPos_Harness`): ferramentas internas de
  pesquisa/validação — **deixe nos valores padrão (desligadas)**. O indicador **não negocia**.

### Requisitos
- MetaTrader 5 (build recente), **Windows** (a DLL é x64). "Permitir importação de DLL" ligado.

### Aviso
Ferramenta **educacional/analítica**. **Não** é recomendação de investimento. Operar nos
mercados envolve risco. Use por sua conta e risco.

---

## 🇬🇧 English

### What it is
**FiboIndicator** is an **analysis** tool (it does not trade) that brings the main forms of
Fibonacci confluence into a single on-chart panel:

- **Multi-source swings** — detects highs/lows with **three** methods: **ZigZag** (MetaQuotes
  standard), **Fractals** (Bill Williams) and **pivot-bar** (strength N). When 2+ methods agree
  on the same point, it is flagged as **confluence**.
- **Fibonacci levels** — draws **retracements** (0.236 / 0.382 / 0.5 / 0.618 / 0.786),
  **extensions** (1.272 / 1.618 / 2.618 / 4.236) and **projections** from the largest recent leg.
- **Classic (Floor) Pivot Points** — PP + supports/resistances, with selectable **Daily /
  Weekly / Monthly** session.
- **Price clusters (Boroden-style confluence setup)** — highlights **zones** where **≥3
  Fibonacci relationships from distinct swings** converge in a tight band (width is **ATR**-
  relative, so it auto-scales per instrument). The zone is colored **support** (below price) or
  **resistance** (above), and marked **actionable** when aligned with the trend (higher highs/
  lows = uptrend; lower highs/lows = downtrend).

### How it works (overview)
On every **closed bar** (it never repaints the forming bar), the engine receives the candle,
updates swings incrementally, recomputes the Fibonacci levels of the dominant leg, refreshes
the Pivot Points, and looks for confluence clusters. What to draw is decided by the engine and
only **executed** by the indicator (lines, rectangles, labels and arrows). All logic lives in
the native (x64) DLL, so it stays fast even over long history.

### Installation (no compilation needed)
1. Download this repository (**Code → Download ZIP**) or the two files under `MQL5/`.
2. In MetaTrader 5: **File → Open Data Folder**.
3. Copy the files, keeping the structure:
   - `MQL5/Libraries/fibo_engine.dll`  →  `<Data Folder>/MQL5/Libraries/`
   - `MQL5/Indicators/FiboIndicator/FiboIndicator.ex5`  →  `<Data Folder>/MQL5/Indicators/FiboIndicator/`
4. Enable DLLs: **Tools → Options → Expert Advisors → "Allow DLL imports"** (or tick "Allow DLL
   imports" in the indicator dialog when attaching it).
5. In the MT5 **Navigator**, right-click → **Refresh**, then drag **FiboIndicator** onto a chart.

### Key inputs (configure in MT5)
- **ZigZag**: Depth (12), Deviation (5), Backstep (3) — official MetaQuotes defaults.
- **Fractal**: side bars (2). **Pivot-bar**: strength N.
- **Merge/Confluence**: tolerance in bars and ticks (groups nearby swings).
- **Pivot Points**: source (Daily/Weekly/Monthly), number of R/S levels (1–3).
- **Fibonacci**: which ratios to draw, projection on/off, colors, max levels, min leg size.
- **Cluster**: on/off, `TolAtrMult` (zone width × ATR), `AtrPeriod`, `MinHits` (min coincident
  relationships, ≥3), leg lookback, support/resistance colors.
- **Advanced/experimental** (`InpSim_*`, `InpPos_*`, `InpPos_Harness`): internal research/
  validation tooling — **leave at defaults (off)**. The indicator **does not trade**.

### Requirements
- MetaTrader 5 (recent build), **Windows** (the DLL is x64). "Allow DLL imports" enabled.

### Disclaimer
This is an **educational/analytical** tool. It is **not** investment advice. Trading the markets
involves risk. Use at your own risk.

---

## License / Licença
See [LICENSE](LICENSE). Free for personal use; redistribution and reverse-engineering are not
permitted without written permission. / Uso pessoal gratuito; redistribuição e engenharia
reversa não são permitidas sem autorização escrita.
