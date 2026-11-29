# Memorial Descritivo e de Cálculo — Show Pequeno / Médio (< 40.000 Pessoas)

**Empreendimento (Simulado):** ARENA CULTURAL DO SERTÃO — SHOW DE MÉDIO PORTE (< 40.000 PESSOAS)  
**Local:** ESPAÇO CULTURAL SÃO FRANCISCO — PETROLINA - PE (ESTUDO TÉCNICO SIMULADO)  
**Caderno de Pranchas:** `8` pranchas executivas formato A1 (`841 × 594 mm`) + arquivos vetoriais `DXF R12`

## 1. Enquadramento Legal e Obrigatoriedade de Projeto PCI
- **Obrigatoriedade de Projeto (Risco III):** atende aos critérios do **Decreto PE nº 52.005/2021 (Art. 6º, I e III)** e da **Portaria CG nº 099/2017 (Art. 1º, V e VI)** — **área de estruturas montadas `1.032,00 m² > 930 m²`** e **controle de acesso de público**.
- **Enquadramento no Método 1 (`COSCIP-PE`):** como a área de público é **`2.660,00 m² ≤ 10.000 m²`** (`2.660` pessoas `≤ 40.000`), pelo critério do CBMPE **não se aplica a NT SENASP**; aplica-se obrigatoriamente o **COSCIP-PE (Arts. 179–181, Anexo A Tabelas 1 e 3, `NT 001/2019-DNT` e `NT 1.06/2024` item 4.5 → Tipo H)**.

## 2. Memorial de Cálculo de População e Saídas (COSCIP-PE Arts. 179–181, Tabela 1 e Tabela 3)
- **Fórmula (`Art. 181`):** $N = \dfrac{P}{C(d)}$ *(arredondado para cima, § 1º)*, onde $N$ = Unidades de Passagem (`1 UP = 0,55 m`, Art. 179 § 2º), $P$ = população (`Tabela 1`, Tipo H: `1 pessoa/m²`) e $C(d)$ = capacidade do dispositivo (`100` portas/acessos; `75` escadas Tipo H).
- **Portas (`Art. 180`, Decreto nº 58.690/2025):** `0,80 m = 1 UP` (descarga `≥ 0,90 m`), `1,00 m = 2 UP`, `1,50 m = 3 UP`, `2,00 m = 4 UP` (portão `4,00 m = 8 UP`).
- **Distância máxima a percorrer até a saída (`Anexo A — Tabela 3`, Decretos nº 53.760/2022 e 58.690/2025):** Tipo H no piso de descarga sem chuveiros e com mais de uma saída (afastadas `≥ 10 m`, Nota *c*) permite **`50,0 m`** com leiaute definido e **`35,0 m`** com redução de `30%` para espaço aberto sem leiaute fixo (`Art. 147 § 2º` / Nota *a*). Distância máxima real no recinto: **`18,7 m ≤ 35,0 m`** (público) e **`4,5 m ≤ 40,0 m`** (saída independente de artistas `S05` nos fundos dos camarins).

| Setor / Ambiente | Área (m²) | Cálculo de $P$ (Tabela 1) | $N = P / C(d)$ | Saídas Previstas (Art. 180) | Status |
|---|---:|---|---|---|---|
| Pista Geral Descoberta | 1.920,00 | $1.920 \times 1 = 1.920$ p. | $1.920/100 \rightarrow 20$ UP | Saídas gerais | Conjunto |
| Pista VIP Coberta | 180,00 | $180 \times 1 = 180$ p. | $180/100 \rightarrow 2$ UP | Saídas gerais | Conjunto |
| Praça de Alimentação | 320,00 | $320 \times 1 = 320$ p. | $320/100 \rightarrow 4$ UP | Saídas gerais | Conjunto |
| **Camarote Elevado (Escadas)** | 240,00 | $240 \times 1 = 240$ p. | $240/75 = 3{,}2 \rightarrow \mathbf{4\text{ UP}}$ | **2× Escadas 1,65 m (6 UP)** | **ATENDE** |
| **TOTAL PÚBLICO (Portões S01–S04)** | **2.660,00** | **$2.660 \times 1 = 2.660$ p.** | **$2.660/100 = 26{,}6 \rightarrow \mathbf{27\text{ UP}}$** | **4× Portão 4,00 m (32 UP) + S05 Artistas (3 UP)** | **ATENDE** |

## 3. Sistemas Preventivos
- **Extintores (`Art. 32`, verificados pela régua de caminhamento real `aquinogr.github.io/medidas` exclusivamente até unidades `PQS-ABC` para Classe A):** `11× PQS-ABC 4 kg` + **`2× PQS-ABC 12 kg` nos geradores** (`Opção A` no tripé, `Opção B` no gradil ou `Opção C` em carretinha `PQS 20 kg = 2 UE + manual ≥ 50% UE`, `COSCIP Art. 31 §§ 3º e 5º`; dispensado `CO2` avulso no cercado externo dos geradores, pois `PQS 12 kg = 3 UE` B:C já protege diesel + QTA a `< 4 m ≤ 15 m`) + **`4× CO2 6 kg`** (Palco, Dimmer, House Mix e Bilheteria/TI); caminhamento real máx. até `PQS-ABC`: **`16,0 m ≤ 20,0 m`** (Classe A) e **`≤ 15,0 m`** (Classes B/C).
- **Iluminação em Estruturas Efêmeras (`Art. 206` + `RT 001/2023`):** `21` aparelhos autônomos LED de sobrepor IP65 — projetores de 2 faróis **`2.000 lm`** no palco, camarote, praça de alimentação e pórticos (`item 3.3.3.5`: fluxo `≥ 2.000 lm` isenta a redução de altura acima de `3,00 m`) e blocos `200 lm` nos camarins (`h = 3,00 m`), com eletroduto rígido antichama ou cabo PP duplo isolamento (`h ≥ 2,50 m`) + backup no gerador reserva.
- **Sinalização (`Art. 209 § 2º` + `NBR 16820` + `NT 001/2019 Arts. 7º e 9º`):** `15` placas/faixas `S12` + `2` placas `PERIGO — ALTA TENSÃO` (`NBR 16820 cód. A5 / NR-10`, `20 × 30 cm`, `h = 1,80 m`) + Nota de Controle de Público junto ao carimbo + Placa de Lotação Máxima (`2.660 PESSOAS`) na fachada.
- **Central de Geradores:** `2× 180 kVA` (principal + reserva QTA), isolada por **alambrado ou tapume metálico `≥ 1,80 m`**, **bandeja portátil PEAD/lona impermeável ou dique de terra/brita forrado com manta PEAD (`≥ 110%`) + Kit de Mitigação Ambiental**, aterramento `NBR 5410/5419`.
