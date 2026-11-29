# Memorial Descritivo e de Cálculo — Show de Grande Porte (> 40.000 Pessoas)

**Empreendimento (Simulado):** ARENA SÃO FRANCISCO FESTIVAL — SHOW AO AR LIVRE (> 40.000 PESSOAS)  
**Local:** PARQUE DE EVENTOS SÃO FRANCISCO — PETROLINA - PE (ESTUDO TÉCNICO SIMULADO)  
**Caderno de Pranchas:** `10` pranchas executivas formato A1 (`841 × 594 mm`) + arquivos vetoriais `DXF R12`

## 1. Enquadramento Legal e Obrigatoriedade de Projeto PCI
- **Obrigatoriedade de Projeto (Risco III):** atende aos critérios do **Decreto PE nº 52.005/2021 (Art. 6º, I e III)** e da **Portaria CG nº 099/2017 (Art. 1º, V e VI)** — **área de estruturas montadas `2.720,00 m² > 930 m²`** e **controle de acesso de público**.
- **Enquadramento no Método 2 (Norma Federal `NT SENASP`):** pelo critério do CBMPE sobre o **COSCIP-PE Art. 15 § 7º (Decreto nº 58.690/2025)**, a norma federal de estádios é permitida em shows acima de **40.000 pessoas (`> 10.000 m²` de área útil)**. Aqui a pista em pé possui **`11.820 m² > 10.000 m²`**, comportando **`47.280 pessoas > 40.000 pessoas`** (`4 p/m²`), autorizando o cálculo pela **NT SENASP**.

## 2. Complexo Cênico Monumental — Mega-Palco Tipo Festival (`53,00 × 35,00 m`)
- **Boca de Cena Principal (`28,00 × 13,00 m = 364,00 m²`):** piso naval anti-chama `h = +2,20 m` (vazio inferior `100%` livre sem depósito, `SENASP 10.1.1`), `6` torres estruturais pesadas `Box-Truss Q50 / Layher`, *mothergrid* a `H = 15,50 m` e **cobertura em arco treliçado a `H = 18,20 m`** com lonas retardantes ao fogo (`SENASP 10.1.11`), painel de LED curvo de fundo (`20,0 × 7,8 m`) e praticáveis de banda.
- **Avanço Cênico no Frontstage:** **Passarela central (`3,00 × 6,50 m`) + B-Stage octogonal (`6,00 × 4,50 m`, `h = +1,85 m`)**, integralmente envolvidos por **Barreira Antiesmagamento Tipo Mojo contornada** (`Pit de Segurança L = 2,50 a 3,00 m` livre para Brigada/APH) e linha de `12` subwoofers *ground-stack*.
- **2× Side Stages Cobertos (`6,00 × 11,00 m` cada):** *Side Oeste* (*House of Monitors* + *Quick-Change*) e *Side Leste* (*Central Dimmer / Racks RF* + *Backline*), protegidos com `PQS-ABC 4 kg` + `CO2 6 kg` + sinalização `NBR 16820 A5`.
- **2× Torres Duplas de PA & LED (`6,50 × 6,50 m`, `H = 15,20 m`):** clusters *Line-Array* suspensos em curva `"J"`, painéis de LED verticais laterais (`4,4 × 8,4 m`), aterramento `SPDA` (`NBR 5419`) + **2× Torres de Delay (`4,0 × 4,0 m`, `H = 10,0 m`)** flanqueando a House Mix.
- **Doca de Carga, Rampa e Vila de Camarins (`41,00 × 6,00 m`):** doca traseira (`+2,20 m`) com rampa de equipamentos (`i ≤ 10%`), `2` escadas opostas de emergência de `2,00 m` (`8 UP` totais) e vila climatizada com `6` módulos (`Camarim Estrela`, `Bandas 01/02`, `Produção`, `Catering` e `QGBT Palco`), corredor coberto de `1,60 m` e **rota de fuga de artistas 100% independente do público** (`SENASP 5.1.4`).

## 3. Memorial de Cálculo de População e Saídas (NT SENASP Seção 7)
- **Fórmulas:** $E = F \times T$ e $L = \dfrac{P}{E} = \dfrac{P}{F \times T}$ *(arredondado para cima, item 7.4.4)*
- **Termos:** $P$ = população ($D = 4\text{ p/m}^2$ p/ cálculo de saídas e $D = 3\text{ p/m}^2$ p/ lotação real em pé; $2{,}5\text{ p/m}^2$ em camarotes sem cadeiras fixas); $F$ = taxa de fluxo ($83\text{ p/min}\cdot\text{m}$ horizontal; $66$ escadas); $T = 5\text{ min}$ (evento temporário ao ar livre/pista, item 7.2.4); $E$ = capacidade de escoamento ($415\text{ p/m}$ horizontal; $330\text{ p/m}$ escadas).
- **Distância máxima de percurso até saída (`SENASP 7.3.1`):** máx. real **`46,8 m ≤ 60,0 m`** (área de segurança) e **`≤ 120,0 m`** (evento temporário aberto, alínea *d*).

| Setor | Área útil (m²) | Densidade (p/m²) | $P_{\text{saídas}}$ | $P_{\text{real}}$ | $E = F \times T$ | $L_{\text{exig}}$ | $L_{\text{prev}}$ | Status |
|---|---:|---|---:|---:|---|---:|---|---|
| **A — FRONTSTAGE (PISTA PREMIUM)** | 2.520 | 4 / 3 | 10.080 | 7.560 | 83×5=415 | 25 m | 30,00 m (6× Portão 5,00 m (O/L)) | **ATENDE** |
| **B — PISTA GERAL OESTE** | 3.100 | 4 / 3 | 12.400 | 9.300 | 83×5=415 | 30 m | 33,00 m (6× Portão 5,50 m (O/S)) | **ATENDE** |
| **C — PISTA GERAL CENTRAL** | 3.100 | 4 / 3 | 12.400 | 9.300 | 83×5=415 | 30 m | 33,00 m (6× Portão 5,50 m (Sul)) | **ATENDE** |
| **D — PISTA GERAL LESTE** | 3.100 | 4 / 3 | 12.400 | 9.300 | 83×5=415 | 30 m | 33,00 m (6× Portão 5,50 m (L/S)) | **ATENDE** |
| **CO — CAMAROTE VIP OESTE (h=1,5m)** | 600 | 2,5 | 1.500 | 1.500 | 66×5=330 | 5 m | 6,00 m (2× Escada 3,00 m (O/S)) | **ATENDE** |
| **CL — CAMAROTE VIP LESTE (h=1,5m)** | 600 | 2,5 | 1.500 | 1.500 | 66×5=330 | 5 m | 6,00 m (2× Escada 3,00 m (L/S)) | **ATENDE** |
| **TOTAL** | **13.020** | **4/3 e 2,5** | **50.280** | **38.460** | **415 / 330** | **115 m + 10 m esc.** | **129,00 m + 12 m esc.** | **ATENDE** |

## 4. Sistemas Preventivos e Requisitos Complementares (NT SENASP e COSCIP-PE)
- **Catracas reversíveis (`6.1.23–24`):** $\lceil 38460 / 660 \rceil = 59$ mín. → **Previstas `64` catracas** fora da conta de saída.
- **Corredores de Brigada (`10.1.7`, > 10.000 p.) e Rota de Artistas (`5.1.4`):** `3` corredores livres com **`3,00 m ≥ 2,50 m`** + Pit Mojo contornado + saída independente de artistas ao Norte (`3,00 m`).
- **Central de Geradores (`12.9` + `COSCIP Arts. 31, 32 e 42`):** `3× 500 kVA` (2 principais + 1 reserva automática QTA), isolada por **alambrado ou fechamento metálico `≥ 1,80 m`**, contenção portátil em **bandeja PEAD/lona impermeável ou dique de terra/brita forrado com manta PEAD (`≥ 110%`) + Kit de Mitigação Ambiental**, aterramento `NBR 5410/5419`, **Placas `PERIGO — ALTA TENSÃO` (`NBR 16820 cód. A5 / NR-10`, `20 × 30 cm`, `h = 1,80 m`)** e **Opções A, B ou C de extintores** (`Opção A`: `3× PQS-ABC 12 kg` em tripé; `Opção B`: `3× PQS-ABC 12 kg` no gradil c/ abrigo; `Opção C`: `Carretinha PQS 20 kg = 2 UE + complemento manual ≥ 50% UE`, `Art. 31 §§ 3º e 5º`; sem `CO2` avulso no cercado externo, pois cada `PQS 12 kg = 3 UE` B:C já cobre diesel + QTA a `< 4 m ≤ 15 m`).
- **Extintores (`SENASP Anexo B.1.2–B.1.3` + `COSCIP Art. 32`):** `28× PQS-ABC 4 kg` + `3× PQS-ABC 12 kg` (geradores — Opção A ou B, ou Opção C em carretinha) + `9× CO2 6 kg` (Side Stages Monitor/Dimmer, QGBT Palco, House Mix, 2× Torres Delay, Sala de Comando e Bilheteria/TI).
- **Iluminação em Estruturas Efêmeras (`RT 001/2023`), Sonorização e Comando:** `48` aparelhos LED de sobrepor IP65 — projetores de 2 faróis **`2.000 lm`** no *mothergrid* do Mega-Palco, Passarela/B-Stage, camarotes e pórticos (`item 3.3.3.5`: isentos de redução de altura acima de `3,00 m`) e blocos `200 lm` na Vila de Camarins/House Mix/Comando, com eletroduto rígido antichama ou cabo PP duplo isolamento (`h ≥ 2,50 m`) + backup no gerador reserva, sonorização setorizada `≥ 120 min` (`9.8.5`), Sala de Comando panorâmica (`9.8`) e `2` Postos de APH (`12.11`).
