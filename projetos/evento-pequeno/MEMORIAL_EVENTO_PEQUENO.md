# Memorial Descritivo e de Cálculo — Show Pequeno / Médio (< 40.000 Pessoas)

**Empreendimento (Simulado):** ARENA CULTURAL DO SERTÃO — SHOW DE MÉDIO PORTE (< 40.000 PESSOAS)  
**Local:** ESPAÇO CULTURAL SÃO FRANCISCO — PETROLINA - PE (ESTUDO TÉCNICO SIMULADO)  
**Modelo 3D BIM FreeCAD:** `Evento_Pequeno_COSCIP.FCStd` (16 objetos 3D)

## 1. Enquadramento Legal e Obrigatoriedade de Projeto PCI
- **Obrigatoriedade de Projeto (Risco III):** atende aos critérios do **Decreto PE nº 52.005/2021 (Art. 6º, I e III)** e da **Portaria CG nº 099/2017 (Art. 1º, V e VI)** — **área de estruturas montadas `1.032,00 m² > 930 m²`** e **controle de acesso de público**.
- **Enquadramento no Método 1 (`COSCIP-PE`):** como a área de público é **`2.660,00 m² ≤ 10.000 m²`** (`2.660` pessoas `≤ 40.000`), pelo critério do CBMPE **não se aplica a NT SENASP**; aplica-se obrigatoriamente o **COSCIP-PE (Arts. 179–181, Anexo A Tabela 1, `NT 001/2019-DNT` e `NT 1.06/2024` item 4.5 → Tipo H)**.

## 2. Memorial de Cálculo de População e Saídas (COSCIP-PE Arts. 179–181 e Tabela 1)
- **Fórmula (`Art. 181`):** $N = \dfrac{P}{C(d)}$ *(arredondado para cima, § 1º)*, onde $N$ = Unidades de Passagem (`1 UP = 0,55 m`, Art. 179 § 2º), $P$ = população (`Tabela 1`, Tipo H: `1 pessoa/m²`) e $C(d)$ = capacidade do dispositivo (`100` portas/acessos; `75` escadas Tipo H).
- **Portas (`Art. 180`, Decreto nº 58.690/2025):** `0,80 m = 1 UP` (descarga `≥ 0,90 m`), `1,00 m = 2 UP`, `1,50 m = 3 UP`, `2,00 m = 4 UP` (portão `4,00 m = 8 UP`).

| Setor / Ambiente | Área (m²) | Cálculo de $P$ (Tabela 1) | $N = P / C(d)$ | Saídas Previstas (Art. 180) | Status |
|---|---:|---|---|---|---|
| Pista Geral Descoberta | 1.920,00 | $1.920 \times 1 = 1.920$ p. | $1.920/100 \rightarrow 20$ UP | Saídas gerais | Conjunto |
| Pista VIP Coberta | 180,00 | $180 \times 1 = 180$ p. | $180/100 \rightarrow 2$ UP | Saídas gerais | Conjunto |
| Praça de Alimentação | 320,00 | $320 \times 1 = 320$ p. | $320/100 \rightarrow 4$ UP | Saídas gerais | Conjunto |
| **Camarote Elevado (Escadas)** | 240,00 | $240 \times 1 = 240$ p. | $240/75 = 3{,}2 \rightarrow \mathbf{4\text{ UP}}$ | **2× Escadas 1,65 m (6 UP)** | **ATENDE** |
| **TOTAL RECINTO (Portões)** | **2.660,00** | **$2.660 \times 1 = 2.660$ p.** | **$2.660/100 = 26{,}6 \rightarrow \mathbf{27\text{ UP}}$** | **4× Portão 4,00 m (32 UP)** | **ATENDE** |

## 3. Sistemas Preventivos
- **Extintores (`Art. 32`, verificados pela régua de caminhamento real `aquinogr.github.io/medidas`):** `9× PQS-ABC 4 kg` + **`2× PQS-ABC 12 kg` (`1` por gerador)** + **`4× CO2 6 kg`** (Dimmer, House Mix, Bilheteria/TI e QTA); caminhamento real máx. `16,8 m ≤ 20,0 m`.
- **Iluminação em Estruturas Efêmeras (`Art. 206` + `RT 001/2023`):** `18` blocos/projetores autônomos LED de sobrepor IP65 com eletroduto rígido antichama ou cabo PP duplo isolamento (`h ≥ 2,50 m`) + backup no gerador reserva.
- **Sinalização (`Art. 209 § 2º` + `NBR 16820` + `NT 001/2019 Arts. 7º e 9º`):** `14` placas/faixas `S12` + `2` placas `PERIGO — ALTA TENSÃO` (`NBR 16820 A4 / NR-10`, `20 × 30 cm`, `h = 1,80 m`) + Nota de Controle de Público junto ao carimbo + Placa de Lotação Máxima (`2.660 PESSOAS`) na fachada.
- **Central de Geradores:** `2× 180 kVA` (principal + reserva QTA), isolada por **alambrado ou tapume metálico `≥ 1,80 m`**, **bandeja portátil PEAD/lona impermeável ou dique de terra/brita forrado com manta PEAD (`≥ 110%`) + Kit de Mitigação Ambiental**, aterramento `NBR 5410/5419`.
