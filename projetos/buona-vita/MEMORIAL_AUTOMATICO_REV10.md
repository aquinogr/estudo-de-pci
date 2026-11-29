# Memorial Descritivo e de Cálculo Automático — Buona Vita (REV10 Prévia)

**Gerado automaticamente em:** 2026-11-28 13:41 a partir do modelo único `Buona_Vita_REV10.ifc` (`13` terminais incêndio/hidrantes + `7` luminárias + `10` placas S12).

> **Aviso:** Estudo técnico (não destinado a protocolo). Base de medidas das áreas comuns via satélite (±2 m); arquitetura interna arbitrada para estudo.

## 1. Quadro Geral de Quantitativos (Fonte Única BIM)

| Sistema | Qtd. | Especificação e Fundamento Legal |
|---|---:|---|
| Extintor PQS-ABC 4 kg (1 UE) | **10** | COSCIP-PE Arts. 32–35; suporte (parte sup. ≤ 1,60 m), disco e demarcação 1,00 × 1,00 m |
| Extintor CO2 6 kg (1 UE — Classe B/C) | **3** | Escritório (`E03B`), Portaria (`E04B`) e Casa de Bombas (`E11`) — computadores, CFTV e quadros elétricos |
| Bloco autônomo LED de teto 100 lm | **9** | COSCIP-PE Art. 206 + RT 001/2023 (`7` no Clube incl. Escritório e Copa/WC + `2` na Academia); bivolt 100–240 V, autonomia ≥ 1 h |
| Placa fotoluminescente S12 (SAÍDA) | **10** | COSCIP-PE Art. 209 § 2º + NBR 16820 ($A > L^2/2000$): **4× 20 x 40 cm, 4× 15 x 30 cm, 2× 25 x 50 cm** |
| Hidrante público de coluna (Vila) | **2** | COSCIP-PE Art. 8º, § 1º (1.149 lotes). R01 verificado pelo critério funcional (Art. 53 §§ 3º–4º) |

## 2. Melhoria Técnica Detectada na REV10 — Dimensionamento NBR 16820 das Placas S12

Na REV09 todas as 10 placas S12 estavam fixadas em `15 × 30 cm` (que atende leitura máxima de **9,49 m** pela fórmula $A > L^2/2000$). O validador BIM da REV10 calculou a distância real de leitura em cada ambiente:

| Placa | Bloco | Ambiente | Dist. leitura $L$ (m) | Área mín. (m²) | Dimensão REV10 | Mudou vs REV09? |
|---|---|---|---:|---:|---|---|
| `S12-CL-S1` | CL | Salao multiuso | 11.85 | 0.0702 | **20 x 40 cm** | **SIM (upgrade)** |
| `S12-CL-S2` | CL | Salao multiuso | 11.85 | 0.0702 | **20 x 40 cm** | **SIM (upgrade)** |
| `S12-CL-S3` | CL | Minimercado | 11.85 | 0.0702 | **20 x 40 cm** | **SIM (upgrade)** |
| `S12-CL-S4` | CL | Escritorio | 9.36 | 0.0438 | **15 x 30 cm** | Mantida |
| `S12-CL-S5` | CL | Jogos | 7.50 | 0.0281 | **15 x 30 cm** | Mantida |
| `S12-CL-S6` | CL | Salao multiuso | 11.85 | 0.0702 | **20 x 40 cm** | **SIM (upgrade)** |
| `S12-PO-S1` | PO | Controle de acesso | 6.93 | 0.0240 | **15 x 30 cm** | Mantida |
| `S12-AC-S1` | AC | Academia | 15.73 | 0.1237 | **25 x 50 cm** | **SIM (upgrade)** |
| `S12-AC-S2` | AC | Academia | 15.73 | 0.1237 | **25 x 50 cm** | **SIM (upgrade)** |
| `S12-CB-S1` | CB | Sala tecnica | 5.56 | 0.0154 | **15 x 30 cm** | Mantida |

## 3. Memorial de Cálculo — População e Saídas de Emergência (COSCIP-PE Arts. 179–181, Tabela 1 e NT 1.06/2024)

**Fórmula (COSCIP-PE Art. 181):** $N = \dfrac{P}{C(d)}$ *(arredondado para o inteiro imediatamente superior, § 1º)*, onde:
- **$N$**: número de Unidades de Passagem (`UP`; $1\text{ UP} = 0{,}55\text{ m}$, Art. 179 § 2º; mínimo geral em acessos: $2\text{ UP}$, Art. 179 § 3º, IV);
- **$P$**: população do pavimento de maior lotação (COSCIP-PE Anexo A, Tabela 1);
- **$C(d)$**: capacidade do dispositivo de escoamento (Tabela 1: $C = 100$ para portas e acessos nos Tipos H, F e L).
- **Equivalência de portas (Art. 180, redação do Decreto nº 58.690/2025):** $0{,}80\text{ m} = 1\text{ UP}$ (porta de descarga $\ge 0{,}90\text{ m}$, § 3º); $1{,}00\text{ m} = 2\text{ UP}$; $1{,}50\text{ m} = 3\text{ UP}$; $2{,}00\text{ m} = 4\text{ UP}$.

| Bloco | Ocupação | Área (m²) | Cálculo de $P$ (Tabela 1) | $N = P / C(d)$ | Saídas Previstas (Art. 180) | Verificação |
|---|---|---:|---|---|---|---|
| **CL — Clube Social** | Tipo H | 672,40 | $672{,}40 \times 1\text{ p/m}^2 = \mathbf{673\text{ p.}}$ *(Salão: 188 p.)* | $673/100 = 6{,}73 \rightarrow \mathbf{7\text{ UP}}$ | $3\times\text{PD }2{,}00\text{ m (12)} + 2\times\text{PD }1{,}50\text{ m (6)} + 1\times\text{P }1{,}20\text{ m (2)} = \mathbf{20\text{ UP}}$ | $20 \ge 7\text{ UP}$ (**ATENDE**) |
| **AC — Academia** | Tipo H | 249,10 | $249{,}10 \times 1\text{ p/m}^2 = \mathbf{250\text{ p.}}$ | $250/100 = 2{,}50 \rightarrow \mathbf{3\text{ UP}}$ | $1\times\text{PD }2{,}00\text{ m (4)} + 1\times\text{PD }1{,}50\text{ m (3)} = \mathbf{7\text{ UP}}$ | $7 \ge 3\text{ UP}$ (**ATENDE**) |
| **PO — Portaria** | Tipo F | 48,00 | $48{,}00 / 9\text{ m}^2\text{/p} = \mathbf{6\text{ p.}}$ | $6/100 = 0{,}06 \rightarrow \mathbf{1\text{ UP}}$ *(§ 1º/3º)* | $1\times\text{P }0{,}90\text{ m} = \mathbf{1\text{ UP}}$ *(vão mín. descarga $0{,}90\text{ m}$)* | $1 \ge 1\text{ UP}$ (**ATENDE**) |
| **CQ5 — Churr. 5/6** | Tipo H | 84,00 | $84{,}00 \times 1\text{ p/m}^2 = \mathbf{84\text{ p.}}$ | $84/100 = 0{,}84 \rightarrow \mathbf{1\text{ UP}}$ | Aberta nos 4 lados (perímetro livre, sem portas) | **SAÍDA FRANCA (ATENDE)** |
| **CQ1–4 — Churr. 1–4** | Tipo H | 26,01 | $26{,}01 \times 1\text{ p/m}^2 = \mathbf{27\text{ p.}}$ cada | $27/100 = 0{,}27 \rightarrow \mathbf{1\text{ UP}}$ | Abertas nos 4 lados (perímetro livre, sem portas) | **SAÍDA FRANCA (ATENDE)** |
| **CB — Casa de Bombas** | Tipo Q *(NT 1.06 → L)* | 30,00 | $30{,}00 / 20\text{ m}^2\text{/p} = \mathbf{2\text{ p.}}$ | $2/100 = 0{,}02 \rightarrow \mathbf{1\text{ UP}}$ *(§ 1º/3º)* | $1\times\text{P }1{,}20\text{ m} = \mathbf{2\text{ UP}}$ | $2 \ge 1\text{ UP}$ (**ATENDE**) |

## 4. Verificação de Extintores (COSCIP-PE Art. 32)

| Bloco | Área (m²) | Qtd. | m² / UE (≤ 500) | Caminhamento máx. est. (m) | Limite (m) | Status |
|---|---:|---:|---:|---:|---:|---|
| CL — Clube social e minimercado | 672.40 | 3 | 224.1 | 16.69 *(17.51 grid)* | 20.0 | **ATENDE** |
| PO — Portaria | 48.00 | 1 | 48.0 | 9.66 | 20.0 | **ATENDE** |
| CQ1 — Churrasqueira 1 | 26.01 | 1 | 26.0 | 6.85 | 20.0 | **ATENDE** |
| CQ2 — Churrasqueira 2 | 26.01 | 1 | 26.0 | 6.85 | 20.0 | **ATENDE** |
| CQ3 — Churrasqueira 3 | 26.01 | 1 | 26.0 | 6.85 | 20.0 | **ATENDE** |
| CQ4 — Churrasqueira 4 | 26.01 | 1 | 26.0 | 6.85 | 20.0 | **ATENDE** |
| AC — Academia | 249.10 | 1 | 249.1 | 18.97 | 20.0 | **ATENDE** |
| CQ5 — Churrasqueiras 5 e 6 (contíguas) | 84.00 | 1 | 84.0 | 8.57 | 20.0 | **ATENDE** |
| CB — Casa de bombas (abastecimento) | 30.00 | 1 | 30.0 | 7.28 | 15.0 | **ATENDE** |

## 4. Reservatório R01 e Critério Funcional (Art. 53 §§ 3º–4º + Art. 8º § 1º IV)

- Superfície (apoiado no solo com casa de bombas ao lado → 2 hidrantes públicos). Confirmar em campo se abastece o agrupamento por gravidade; se sim, acrescentar 1 hidrante público junto ao R01 (total 3).
