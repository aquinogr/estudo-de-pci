# Memorial Descritivo e de Cálculo — Condomínio Residencial Buona Vita

**Empreendimento:** CONDOMÍNIO RESIDENCIAL BUONA VITA — ÁREAS COMUNS (1.149 LOTES / 1.187,54 m² CONSTRUÍDOS)  
**Local:** PETROLINA - PE (ESTUDO TÉCNICO DE ENGENHARIA CONTRA INCÊNDIO)  
**Caderno de Pranchas:** `16` pranchas executivas formato A1 (`841 × 594 mm`) + arquivos vetoriais `DXF R12` (inclui Prancha 12 Central de GLP e Prancha 13 Revenda de GLP separadas, Prancha 14 Sprinklers/VGA/Suportes 3D, Prancha 15 SDAI e Prancha 16 SPDA NBR 5419:2026 3D)

> **Aviso técnico:** Estudo técnico simulado de engenharia (não destinado a protocolo no CBMPE), com arquitetura interna de estudo e verificação matemática integral conforme o COSCIP-PE vigente (Decreto nº 19.644/1997 consolidado até os Decretos nº 58.690/2025 e 59.579/2025), NT 1.02, RT 001/2023, NT 1.06/2024 e ABNT NBR 16820.

## 1. Quadro Geral de Quantitativos dos Sistemas Preventivos

| Sistema / Equipamento | Qtd. | Especificação e Fundamento Legal |
|---|---:|---|
| Extintor PQS-ABC 4 kg (1 UE — Classes A/B/C) | **8** | COSCIP-PE Arts. 31–35; Clube (`E01`–`E03`), Portaria (`E04`) e CQ1–CQ4 (`E05`–`E08`); suporte de parede (alça superior ≤ 1,60 m), disco CB 193 (≥ 0,50 m acima) e piso 1,00 × 1,00 m |
| Extintor PQS-ABC 8 kg (2 UE — Classes A/B/C) | **2** | Academia (`E09`) e CQ5/CQ6 (`E10`): áreas > 50 m² exigem 2 UE (Art. 31 § 7º); a carga excedente forma a 2ª UE (§ 2º), com um só aparelho |
| Extintor CO2 6 kg (1 UE — Classes B/C) | **1** | Casa de Bombas (`E11`): motores e quadro elétrico, risco predominantemente elétrico; 30 m² ≤ 50 m² → 1 UE (Art. 31 § 8º) |
| Bloco autônomo LED de teto 100 lm | **9** | COSCIP-PE Art. 206 + RT 001/2023 (`7` no Clube incl. Escritório e Copa/WC + `2` na Academia); bivolt 100–240 V, autonomia ≥ 1 h |
| Placa fotoluminescente S12 (SAÍDA) | **10** | COSCIP-PE Art. 209 § 2º + NBR 16820 ($A > L^2/2000$): **4× 20 × 40 cm, 4× 15 × 30 cm, 2× 25 × 50 cm** |
| Hidrante público de coluna (Vila) | **2** | COSCIP-PE Art. 8º, § 1º (1.149 lotes). R01 verificado pelo critério funcional (Art. 53 §§ 3º–4º) |

## 2. Dimensionamento das Placas de Saída `S12` por Distância Real de Leitura (`ABNT NBR 16820`)

Conforme admitido pelo **COSCIP-PE Art. 209, § 2º**, cada placa `S12` foi dimensionada pela distância real de visualização $L$ no ambiente ($A_{\text{mín}} > L^2 / 2000$, para $4\text{ m} \le L \le 50\text{ m}$), adotando-se sempre o menor formato comercial que atende à leitura sem superdimensionamento:

| Placa | Bloco | Ambiente | Dist. leitura $L$ (m) | Área mín. $L^2/2000$ (m²) | Dimensão Adotada | Alcance máx. da placa (m) |
|---|---|---|---:|---:|---|---:|
| `S12-CL-S1` | CL | Salão Multiuso | 11,85 | 0,0702 | **20 × 40 cm** (0,080 m²) | 12,65 |
| `S12-CL-S2` | CL | Salão Multiuso | 11,85 | 0,0702 | **20 × 40 cm** (0,080 m²) | 12,65 |
| `S12-CL-S3` | CL | Minimercado | 11,85 | 0,0702 | **20 × 40 cm** (0,080 m²) | 12,65 |
| `S12-CL-S4` | CL | Escritório | 9,36 | 0,0438 | **15 × 30 cm** (0,045 m²) | 9,49 |
| `S12-CL-S5` | CL | Jogos | 7,50 | 0,0281 | **15 × 30 cm** (0,045 m²) | 9,49 |
| `S12-CL-S6` | CL | Salão Multiuso | 11,85 | 0,0702 | **20 × 40 cm** (0,080 m²) | 12,65 |
| `S12-PO-S1` | PO | Controle de Acesso | 6,93 | 0,0240 | **15 × 30 cm** (0,045 m²) | 9,49 |
| `S12-AC-S1` | AC | Academia | 15,73 | 0,1237 | **25 × 50 cm** (0,125 m²) | 15,81 |
| `S12-AC-S2` | AC | Academia | 15,73 | 0,1237 | **25 × 50 cm** (0,125 m²) | 15,81 |
| `S12-CB-S1` | CB | Sala Técnica | 5,56 | 0,0154 | **15 × 30 cm** (0,045 m²) | 9,49 |

## 3. Memorial de Cálculo — População, Largura de Saídas e Distância Máxima (`COSCIP-PE Arts. 179–181, Tabelas 1 e 3, NT 1.06/2024`)

- **Fórmula de Unidades de Passagem (`Art. 181`):** $N = \dfrac{P}{C(d)}$ *(arredondado para o inteiro imediatamente superior, § 1º)*, onde:
  - **$N$**: número de Unidades de Passagem (`UP`; $1\text{ UP} = 0{,}55\text{ m}$, Art. 179 § 2º; mínimo geral em acessos: $2\text{ UP}$, Art. 179 § 3º, IV);
  - **$P$**: população do pavimento (`COSCIP-PE Anexo A — Tabela 1`);
  - **$C(d)$**: capacidade do dispositivo de escoamento (`Tabela 1`: $C = 100$ para portas e acessos nos Tipos H, F e L).
- **Equivalência de portas (`Art. 180`, redação do Decreto nº 58.690/2025):** $0{,}80\text{ m} = 1\text{ UP}$ (porta de descarga $\ge 0{,}90\text{ m}$, § 3º); $1{,}00\text{ m} = 2\text{ UP}$; $1{,}50\text{ m} = 3\text{ UP}$; $2{,}00\text{ m} = 4\text{ UP}$.
- **Distância máxima a percorrer até a saída (`Anexo A — Tabela 3`, Decretos nº 53.760/2022 e 58.690/2025):** piso de descarga sem chuveiros para Tipos F, H e L permite **`40,0 m`** (saída única) e **`50,0 m`** (mais de uma saída afastadas $\ge 10\text{ m}$). Distâncias máximas reais: Clube `19,8 m ≤ 50,0 m`, Academia `19,4 m ≤ 50,0 m`, Portaria `8,6 m ≤ 40,0 m`, Casa de Bombas `6,2 m ≤ 40,0 m`.

| Bloco | Ocupação | Área (m²) | Cálculo de $P$ (Tabela 1) | $N = P / C(d)$ | Saídas Previstas (Art. 180) | Cam. Saída (Tab. 3) | Verificação |
|---|---|---:|---|---|---|---|---|
| **CL — Clube Social** | Tipo H | 672,40 | $672{,}40 \times 1\text{ p/m}^2 = \mathbf{673\text{ p.}}$ *(Salão: 188 p.)* | $673/100 = 6{,}73 \rightarrow \mathbf{7\text{ UP}}$ | $3\times\text{PD }2{,}00\text{ m (12)} + 2\times\text{PD }1{,}50\text{ m (6)} + 1\times\text{P }1{,}20\text{ m (2)} = \mathbf{20\text{ UP}}$ | $19{,}8 \le 50\text{ m}$ | **ATENDE** |
| **AC — Academia** | Tipo H | 249,10 | $249{,}10 \times 1\text{ p/m}^2 = \mathbf{250\text{ p.}}$ | $250/100 = 2{,}50 \rightarrow \mathbf{3\text{ UP}}$ | $1\times\text{PD }2{,}00\text{ m (4)} + 1\times\text{PD }1{,}50\text{ m (3)} = \mathbf{7\text{ UP}}$ | $19{,}4 \le 50\text{ m}$ | **ATENDE** |
| **PO — Portaria** | Tipo F | 48,00 | $48{,}00 / 9\text{ m}^2\text{/p} = \mathbf{6\text{ p.}}$ | $6/100 = 0{,}06 \rightarrow \mathbf{1\text{ UP}}$ *(§§ 1º/3º)* | $1\times\text{P }0{,}90\text{ m} = \mathbf{1\text{ UP}}$ *(vão mín. descarga $0{,}90\text{ m}$)* | $8{,}6 \le 40\text{ m}$ | **ATENDE** |
| **CQ5 — Churr. 5/6** | Tipo H | 84,00 | $84{,}00 \times 1\text{ p/m}^2 = \mathbf{84\text{ p.}}$ | $84/100 = 0{,}84 \rightarrow \mathbf{1\text{ UP}}$ | Aberta nos 4 lados (perímetro livre, sem portas) | Saída franca | **ATENDE** |
| **CQ1–4 — Churr. 1–4** | Tipo H | 26,01 | $26{,}01 \times 1\text{ p/m}^2 = \mathbf{27\text{ p.}}$ cada | $27/100 = 0{,}27 \rightarrow \mathbf{1\text{ UP}}$ | Abertas nos 4 lados (perímetro livre, sem portas) | Saída franca | **ATENDE** |
| **CB — Casa de Bombas** | Tipo Q *(NT 1.06 → L)* | 30,00 | $30{,}00 / 20\text{ m}^2\text{/p} = \mathbf{2\text{ p.}}$ | $2/100 = 0{,}02 \rightarrow \mathbf{1\text{ UP}}$ *(§§ 1º/3º)* | $1\times\text{P }1{,}20\text{ m} = \mathbf{2\text{ UP}}$ | $6{,}2 \le 40\text{ m}$ | **ATENDE** |

## 4. Auditoria de Extintores por Caminhamento Real (`COSCIP-PE Art. 32` + `aquinogr.github.io/medidas`)

Todos os caminhamentos foram medidos pelo **trajeto real percorrido pelo operador**, partindo do **canto mais distante** de cada ambiente e passando pelo **centro exato das portas** (nunca em raio/compasso nem atravessando paredes):

| Bloco | Área (m²) | Unidades Previstas | Cobertura Classe A (≤ 500 m²/UE) | Caminhamento Real Máx. (m) | Limite (m) | Status |
|---|---:|---|---:|---:|---:|---|
| CL — Clube Social e Minimercado | 672,40 | `3× PQS-ABC 4 kg` (3 UE) | 224,1 m²/UE | **16,69** *(Depósito NO → E02)* | 20,0 | **ATENDE** |
| PO — Portaria | 48,00 | `1× PQS-ABC 4 kg` *(Art. 31 § 8º ≤ 50 m²; mobiliário + CFTV → ABC)* | 48,0 m²/UE | **8,39** | 20,0 | **ATENDE** |
| CQ1 a CQ4 — Churrasqueiras 1 a 4 | 26,01 cada | `1× PQS 4 kg` cada | 26,0 m²/UE | **5,29** | 20,0 | **ATENDE** |
| AC — Academia | 249,10 | `1× PQS-ABC 8 kg` (2 UE, Art. 31 §§ 2º e 7º) | 124,6 m²/UE | **17,57** *(Sanitários NO → E09)* | 20,0 | **ATENDE** |
| CQ5 — Churrasqueiras 5 e 6 | 84,00 | `1× PQS-ABC 8 kg` (2 UE, Art. 31 §§ 2º e 7º) | 42,0 m²/UE | **7,79** | 20,0 | **ATENDE** |
| CB — Casa de Bombas (abastecimento) | 30,00 | `1× CO2 6 kg` *(Art. 31 § 8º ≤ 50 m²)* | 30,0 m²/UE *(B/C)* | **5,97** | 15,0 | **ATENDE** |

## 5. Iluminação de Emergência Sala a Sala (`RT CBMPE nº 001/2023`, Rev. 01)

- **Pé-direito $h = 3{,}20\text{ m} > 3{,}00\text{ m}$ (`item 3.3.3.4`):** redução de $10\%$ nas distâncias máximas para blocos de $100\text{ lm}$ $\rightarrow$ espaçamento máximo **`13,50 m`** entre pontos e **`6,75 m`** até paredes.
- **Critérios de inclusão/exclusão sala a sala (`item 3.2.1`):**
  - **Incluídos no Clube (`7` blocos):** Salão Multiuso (`2`), Minimercado (`1`) e Jogos (`1`) por reunião de público (`alínea a`); Depósito (`1`) e Copa Elétrica/WC (`1`) por caminhamento até a porta $> 10\text{ m}$ (`alínea b`); Escritório (`1`, $84{,}18\text{ m}^2$) por servir de rota de fuga da Copa/WC (`alínea a`) e possuir área $> 50\text{ m}^2$ (`alínea c`).
  - **Excluídos legalmente no Clube:** Cozinha Elétrica (`6,49 m ≤ 10 m`, serviço), Sanitários (`6,44 m ≤ 10 m`, Nota *c*) e Apoio/DML (`5,69 m ≤ 10 m`, Nota *c*).
  - **Academia (`2` blocos):** salão principal (`179,52 m²`, `alínea a`), com Sanitários e DML dispensados ($\le 10\text{ m}$, Nota *c*).
  - **Portaria (`6 p.`), Casa de Bombas (`2 p.`) e Churrasqueiras abertas (`< 100 p.`):** isentas pelo **COSCIP-PE Art. 206** ($\le 100\text{ pessoas}$ e $\le 1.500\text{ m}^2$).

## 6. Reservatório `R01` e Hidrantes Públicos de Coluna (`COSCIP-PE Art. 8º § 1º` e `Art. 53 §§ 3º–4º`)

- Para vila com `1.149` unidades residenciais (`entre 1.001 e 2.000`), exigem-se **`2` hidrantes públicos de coluna** (`HP01` e `HP02`, afastados `≈ 591 m ≤ 1.000 m`, Art. 8º, III).
- Reservatório `R01` (`500.000 L`, $\varnothing\,12\text{ m}$) apoiado no solo com casa de bombas ao lado caracteriza reservatório de superfície (`Art. 53 § 4º`). Caso em vistoria se constate abastecimento da vila por gravidade (`Art. 53 § 3º`), acrescentar `+1` hidrante público junto ao `R01` (`Art. 8º § 1º, IV`).
