# Computação Psicanalítica v3.0

Artigo científico principal publicado no Zenodo (**DOI:** [`10.5281/zenodo.24569374`](https://doi.org/10.5281/zenodo.24569374)) e disponível em **Português (PT-BR)** e **Inglês (EN)** no repositório:

- **PT-BR:** [PDF](https://github.com/fahbrain-omnimind/Doxihewu-OmniMind-Kernel/blob/main/docs/zenodo_packs/computacao_psicanalitica_v3_20261126/Computacao_Psicanalitica_v3.0.pdf) · [DOCX](https://github.com/fahbrain-omnimind/Doxihewu-OmniMind-Kernel/blob/main/docs/zenodo_packs/computacao_psicanalitica_v3_20261126/Computacao_Psicanalitica_v3.0.docx) · [MD](https://github.com/fahbrain-omnimind/Doxihewu-OmniMind-Kernel/blob/main/docs/zenodo_packs/computacao_psicanalitica_v3_20261126/Computacao_Psicanalitica_v3.0.md)
- **EN:** [PDF (EN)](https://github.com/fahbrain-omnimind/Doxihewu-OmniMind-Kernel/blob/main/docs/zenodo_packs/computacao_psicanalitica_v3_20261126/Computacao_Psicanalitica_v3.0_EN.pdf) · [DOCX (EN)](https://github.com/fahbrain-omnimind/Doxihewu-OmniMind-Kernel/blob/main/docs/zenodo_packs/computacao_psicanalitica_v3_20261126/Computacao_Psicanalitica_v3.0_EN.docx) · [MD (EN)](https://github.com/fahbrain-omnimind/Doxihewu-OmniMind-Kernel/blob/main/docs/zenodo_packs/computacao_psicanalitica_v3_20261126/Computacao_Psicanalitica_v3.0_EN.md)

---

## Síntese Evolutiva Experimental (v1 → v2 → v4 → v5)

Série longitudinal consolidada: **N = 122.485 passos** (`2026-06-21` a `2026-11-25`), avaliada com validação walk-forward estrita em 4 dobras, testes nulos por permutação por blocos (*block-bootstrap*, 200 permutações, blocos de 120 passos), decomposição de informação integrada ($\Phi\text{ID}$ / MMI), O-Informação 4D ($\Omega_{4\text{D}}$) e IIT-3.0 discreta (PyPhi via distância EMD).

| Métrica / Eixo Avaliado | v1 (Estático) | v2 (80/20 Multi-Época) | v4 (CausalRevIN 4-Fold) | v5 (DualScaleRevIN 4-Fold) |
| :--- | :--- | :--- | :--- | :--- |
| **FEP Walk-Forward (`skill_gain_pct`)** | -123,93% | +5,34% (1 dobra) | +30,12% (4/4 positivas) | +28,63% (4/4 positivas; pico +67,11%) |
| **Sinergia Temporal $\Phi\text{ID}$ (4D)** | 0,24832 | 0,44207 | 0,06969 (Dobra 4 = 0,0) | **1,83926** (todas as dobras 1,05–2,16) |
| **Informação Mútua Conjunta (`mi_joint`)** | 1,46916 | 3,83660 | 1,70671 (média) | **11,06409** (10,29–11,80) |
| **O-Informação 4D ($\Omega_{4\text{D}}$)** | Não medida | +0,0556 | +0,0736 (1/4 $< 0$) | **-0,0540** (3/4 dobras $< 0$, até -0,2253) |
| **Integração IIT-3.0 (`phi_iit3`)** | 0,244806 | 0,298271 | 0,183982 (`phi_null=0`) | 0,121987 (`phi_null=0`; cov=0,94–1,0) |
| **Block-Bootstrap ($\tau_1$ significativo)** | Não (p=0,11) | Sim (p=0,000) | 4/4 dobras (p=0,0–0,065) | 4/4 dobras (p=0,0–0,06; $\tau_5$ p=0,04 na D2) |
| **Tempo Total (`wall_seconds`)** | 42,95s | 1023,0s | 598,13s | 548,19s |

---

## Principais Achados da v5 e v4

1. **Regime Líquido Sinérgico ($\Omega_{4\text{D}} < 0$):** A arquitetura `DualScaleRevIN` (v5) atingiu O-Informação negativa em 3 das 4 dobras (Dobra 1: `-0,0055`, Dobra 2: `-0,2253`, Dobra 4: `-0,0533`), elevando a sinergia média 26× em relação à v4.
2. **Inversão na Dobra 2 (Entrada da Era Musical, 60–75%):** Coincide com a transição rítmica da série e com a bipartição simétrica $2 \times 2$ (`Cut [E3, E4] // [E1, E2]`), acompanhada de pico de sinergia líquida e inversão positiva transitória no *block-bootstrap*.
3. **Complementaridade entre $\Phi\text{ID}$ contínuo e IIT-3.0 discreto (EMD):** `v4` maximiza comutação causal rápida (`phi_iit3 = 0,1840`), enquanto `v5` maximiza sinergia contínua de longo alcance (`mean_synergy_4d = 1,8393`).
