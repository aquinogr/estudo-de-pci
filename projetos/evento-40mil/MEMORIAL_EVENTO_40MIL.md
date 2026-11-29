# Memorial Descritivo e de Cálculo — Show de Grande Porte (> 40.000 Pessoas)

**Empreendimento (Simulado):** ARENA SÃO FRANCISCO FESTIVAL — SHOW AO AR LIVRE (> 40.000 PESSOAS)  
**Local:** PARQUE DE EVENTOS SÃO FRANCISCO — PETROLINA - PE (ESTUDO TÉCNICO SIMULADO)  
**Caderno de Pranchas:** `9` pranchas executivas formato A1 (`841 × 594 mm`) + arquivos vetoriais `DXF R12`

## 1. Enquadramento Legal e Obrigatoriedade de Projeto PCI
- **Obrigatoriedade de Projeto (Risco III):** atende aos critérios do **Decreto PE nº 52.005/2021 (Art. 6º, I e III)** e da **Portaria CG nº 099/2017 (Art. 1º, V e VI)** — **área montada `2.160 m² > 930 m²`** e **controle de acesso de público**.
- **Enquadramento no Método 2 (Norma Federal `NT SENASP`):** pelo critério do CBMPE sobre o **COSCIP-PE Art. 15 § 7º (Decreto nº 58.690/2025)**, a norma federal de estádios é permitida em shows acima de **40.000 pessoas (`> 10.000 m²` de área útil)**. Aqui a pista em pé possui **`11.820 m² > 10.000 m²`**, comportando **`47.280 pessoas > 40.000 pessoas`** (`4 p/m²`), autorizando o cálculo pela **NT SENASP**.

## 2. Memorial de Cálculo de População e Saídas (NT SENASP Seção 7)
- **Fórmulas:** $E = F \times T$ e $L = \dfrac{P}{E} = \dfrac{P}{F \times T}$ *(arredondado para cima, item 7.4.4)*
- **Termos:** $P$ = população ($D = 4\text{ p/m}^2$ p/ cálculo de saídas e $D = 3\text{ p/m}^2$ p/ lotação real em pé; $2{,}5\text{ p/m}^2$ em camarotes sem cadeiras fixas); $F$ = taxa de fluxo ($83\text{ p/min}\cdot\text{m}$ horizontal; $66$ escadas); $T = 5\text{ min}$ (evento temporário ao ar livre/pista, item 7.2.4); $E$ = capacidade de escoamento ($415\text{ p/m}$ horizontal; $330\text{ p/m}$ escadas).
- **Distância máxima de percurso até saída (`SENASP 7.3.1`):** máx. real **`46,8 m ≤ 60,0 m`** (área de segurança) e **`≤ 120,0 m`** (evento temporário em local aberto, alínea *d*).

| Setor | Área útil (m²) | Densidade (p/m²) | $P_{\text{saídas}}$ | $P_{\text{real}}$ | $E = F \times T$ | $L_{\text{exig}}$ | $L_{\text{prev}}$ | Status |
|---|---:|---|---:|---:|---|---:|---|---|
| **A — FRONTSTAGE (PISTA PREMIUM)** | 2.520 | 4 / 3 | 10.080 | 7.560 | 83×5=415 | 25 m | 30,00 m (6× Portão 5,00 m (O/L)) | **ATENDE** |
| **B — PISTA GERAL OESTE** | 3.100 | 4 / 3 | 12.400 | 9.300 | 83×5=415 | 30 m | 33,00 m (6× Portão 5,50 m (O/S)) | **ATENDE** |
| **C — PISTA GERAL CENTRAL** | 3.100 | 4 / 3 | 12.400 | 9.300 | 83×5=415 | 30 m | 33,00 m (6× Portão 5,50 m (Sul)) | **ATENDE** |
| **D — PISTA GERAL LESTE** | 3.100 | 4 / 3 | 12.400 | 9.300 | 83×5=415 | 30 m | 33,00 m (6× Portão 5,50 m (L/S)) | **ATENDE** |
| **CO — CAMAROTE VIP OESTE (h=1,5m)** | 600 | 2,5 | 1.500 | 1.500 | 66×5=330 | 5 m | 6,00 m (2× Escada 3,00 m (O/S)) | **ATENDE** |
| **CL — CAMAROTE VIP LESTE (h=1,5m)** | 600 | 2,5 | 1.500 | 1.500 | 66×5=330 | 5 m | 6,00 m (2× Escada 3,00 m (L/S)) | **ATENDE** |
| **TOTAL** | **13.020** | **4/3 e 2,5** | **50.280** | **38.460** | **415 / 330** | **115 m + 10 m esc.** | **129,00 m + 12 m esc.** | **ATENDE** |

## 3. Sistemas Preventivos e Requisitos Complementares (NT SENASP e COSCIP-PE)
- **Catracas reversíveis (`6.1.23–24`):** $\lceil 38460 / 660 \rceil = 59$ mín. → **Previstas `64` catracas** fora da conta de saída.
- **Corredores de Brigada (`10.1.7`, > 10.000 p.) e Rota de Artistas (`5.1.4`):** `3` corredores livres com **`3,00 m ≥ 2,50 m`** + saída independente de artistas ao Norte (`3,00 m`).
- **Acessos e Área de Viaturas (`10.1.13` e `12.6`):** `2` acessos opostos **`5,00 × 4,50 m`** + área reservada **`20,00 × 8,00 m`**.
- **Central de Geradores (`12.9`):** `3× 500 kVA` (2 principais + 1 reserva automática QTA), isolada por **alambrado ou tapume metálico `≥ 1,80 m`**, contenção portátil em **bandeja PEAD/lona impermeável ou dique de terra/brita forrado com manta PEAD (`≥ 110%`) + Kit de Mitigação Ambiental**, aterramento `NBR 5410/5419`, **`3× PQS-ABC 12 kg` (`1` por gerador)** + `1× CO2 6 kg` no QTA + **Placas `PERIGO — ALTA TENSÃO` (`NBR 16820 cód. A5 / NR-10`, `20 × 30 cm`, `h = 1,80 m`)**.
- **Extintores (`SENASP Anexo B.1.2–B.1.3` + `COSCIP Art. 32`):** `26× PQS-ABC 4 kg` (estruturas + baterias nos corredores restritos da brigada a cada `≤ 35 m`) + `3× PQS-ABC 12 kg` (`1` por gerador) + `8× CO2 6 kg` (Sala de Comando, House Mix, Dimmer, Bilheteria/TI e QTA).
- **Iluminação em Estruturas Efêmeras (`RT 001/2023`), Sonorização e Comando:** `44` aparelhos LED de sobrepor IP65 — projetores de 2 faróis **`2.000 lm`** no grid do palco, camarotes e pórticos (`item 3.3.3.5`: fluxo `≥ 2.000 lm` isenta o fator redutor de altura acima de `3,00 m`, mantendo `25,0 m / 12,5 m`) e blocos `200 lm` nos camarins/house mix (`h = 3,00 m`), com eletroduto rígido antichama ou cabo PP duplo isolamento (`h ≥ 2,50 m`) + backup no gerador reserva, sonorização setorizada `≥ 120 min` (`9.8.5`), Sala de Comando panorâmica (`9.8`) e `2` Postos de APH (`12.11`).
