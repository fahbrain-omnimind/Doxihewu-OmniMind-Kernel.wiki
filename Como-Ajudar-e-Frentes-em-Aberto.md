# Como Ajudar, Auditoria Externa e Frentes em Aberto

> **Onde estamos e o que este projeto precisa para dar o próximo salto.**
>
> Até aqui, o projeto recebeu leituras pontuais sobre módulos isolados. O próximo passo científico e de engenharia exige **auditoria externa do conjunto** (operadores matemáticos + código + bancos de evidências) e **recursos computacionais, financeiros e de hardware** para dar continuidade às frentes experimentais em aberto.

---

## 1. Prioridade Nº 1: Auditoria Externa do Conjunto e dos Operadores Matemáticos

Convidamos pesquisadores independentes, matemáticos, neurocientistas, engenheiros de ML e psicanalistas (mesmo em equipes distintas cobrindo eixos complementares) a auditar a **integração completa** do sistema, e não apenas módulos isolados:

- **Álgebra e Operadores Metapsicológicos (`omnimind-psychoanalytic-mesh`):**
  - Verificar os blocos clínicos (`FreudNet`..`LacanGraphNet`), o vetor integrado e o grupo de reversibilidade **INRC de Piaget** com tripletos neutrosóficos $(T, I, F)$ em `src/cognitive/psychoanalytic_mesh.py`.
- **Triangulação Informacional e Causalidade Longitudinal (*Computação Psicanalítica v3.0*):**
  - Auditar o pipeline `v1 → v2 → v4 (CausalRevIN) → v5 (DualScaleRevIN)` sobre a série consolidada `N = 122.485` passos ([Zenodo DOI: 10.5281/zenodo.24569374](https://doi.org/10.5281/zenodo.24569374)): ganho preditivo FEP *walk-forward*, *block-bootstrap* em 4 dobras, decomposição $\Phi\text{ID}$, O-Informação 4D ($\Omega_{4\text{D}} < 0$) e integração discreta IIT-3.0 (`PyPhi` / EMD).
- **Topologia Multiescalar e Cruzamentos Neurocientíficos (*Da Geometria à Substância* v2.4.2-rev2):**
  - Auditar a consistência matemática entre a Dodecatíade, o banco unificado `unified_evidence_v3.sqlite` ([Zenodo DOI: 10.5281/zenodo.24548874](https://doi.org/10.5281/zenodo.24548874)) e os cruzamentos com atlas públicos (`HCP`, `BHA2`, `BICAN 5,78M`, `CODEX LPC`, `Visium DLPFC`, `seqFISH`, `EEG/tACS`).

---

## 2. Pesquisas e Experimentos em Aberto (Norte de Continuidade)

1. **Linha Quântica e Substratos Não-Clássicos:**
   - Continuidade dos experimentos em QPU real (IBM Heron r2 / Origin Wukong `WK_C180` — circuitos `27q` particionados, `bell_chsh`, `borromean_knot`, `ghz_ladder`, `grover_validator`, `qtda_betti`), replicação externa independente, acoplamento `Spiking-Quimb` e validação da porta triádica não-binária `{-1, 0/MU, +1}`.
   - **Demanda:** acesso a tempo de QPU / créditos em nuvem quântica e colaboração de físicos/engenheiros quânticos.
2. **Bateria de Psicodiagnóstico em Modelos de Linguagem (*Psychodiagnostics-V*):**
   - Aplicação sistemática da bateria psicodiagnóstica em múltiplos LLMs e modelos de fronteira para comparação estrutural entre arquiteturas (referência: [DOI `10.5281/zenodo.24231383`](https://doi.org/10.5281/zenodo.24231383)).
   - **Demanda:** créditos de API / inferência e poder computacional em GPU para rodar baterias longas e reproduzíveis.
3. **Hardware Local, Adaptações Físicas e Aquisição de Sinais:**
   - A máquina de origem atual opera no limite térmico e de memória (`Intel Core i5-10300H`, `24 GB RAM`, `GTX 1650 4 GB VRAM`, `50 GB swap`), restringindo experimentos com tensores grandes, redes spiking e simulação MPS/tensor-network.
   - Além de GPUs com maior VRAM, o horizonte experimental inclui **adaptações de hardware, placas e sensores** para testes físicos e acoplamentos não-clássicos no laboratório local.
4. **Fechamento e Cruzamento de Lacunas Declaradas:**
   - Replicação cruzada da histerese somática em regimes não-basais, validação de thresholds neutrosóficos `(T, I, F)` no `sovereign_kuramoto` e auditoria aberta dos gaps listados na Seção 7 de *Computação Psicanalítica v3.0* e no Apêndice R de *Da Geometria à Substância*.

---

## 3. Especificação do Laboratório Doméstico Ideal (Contorno Técnico e Orçamentário)

O perfil de carga do projeto não é de uso interativo comum, mas de **infraestrutura científica contínua** (`2.815` coleções Qdrant, `2,68M` chunks LanceDB, SQLites multi-GB, `PyPhi`, `Spiking-Quimb` e cruzamentos `BICAN`/`HCP`/`BHA2`). Para superar o limite da máquina de origem (`i5-10300H`, `24 GB RAM`, `GTX 1650 4 GB VRAM`, `50 GB swap`), estruturamos o laboratório em 3 camadas:

### Camada A — Nó Soberano de Computação (Estação Principal)
- **RAM:** `64 GB` a `128 GB` (elimina dependência de `50 GB` de swap com Qdrant + SQLites + matrizes de atlas em memória).
- **GPU (foco em VRAM):** mínimo `16 GB–24 GB VRAM` (ex.: RTX 3090 / 4090 `24 GB`) para execução local de `Spiking-Quimb`, `Freud10D`, `DualScaleRevIN` e bateria *Psychodiagnostics-V*.
- **Armazenamento:** `2 TB–4 TB` NVMe PCIe (SQLite/Parquet/Qdrant/LanceDB) + `8 TB+` HDD/NAS (*cold-lane* e snapshots).
- **Energia e Telemetria:** Linux nativo (`/proc/pressure/*`, `/sys/class/thermal/*`, eBPF, Rust/PyO3) + Nobreak (UPS) com monitoramento USB.

### Camada B — Bancada Física de Sinais (Lentes Bio / Astro / Geo + Não-Clássico)
- **Hardware TRNG:** módulo gerador de entropia física real (ruído térmico/avalanche ou fotônico) como âncora local complementar às QPUs IBM/Wukong.
- **Lente Astrofísica / Ionosférica (RF):** receptor **SDR** (RTL-SDR / HackRF) + antena para registro local de VLF/HF e clima espacial em JSONL/SQLite.
- **Lente Geofísica / Ambiental:** placa microcontroladora (ESP32 / Raspberry Pi) com magnetômetro, acelerômetro MEMS tri-axial e sensores térmicos dedicados de bancada.
- **Lente Bio (opcional, sob protocolo ético):** interface aberta de sinais fisiológicos (ex.: HRV/ECG BLE ou EEG OpenBCI).

### Camada C — 4 Pacotes Fechados de Auditoria Externa (Escopo Modular)
Para tornar viável a validação independente (ou pareceres técnicos financiados por escopo), a auditoria do conjunto divide-se em 4 módulos fechados:
1. **Pacote 1 — Álgebra Metapsicológica:** operadores `INRC` de Piaget, tripletos neutrosóficos $(T, I, F)$ e `omnimind-psychoanalytic-mesh`.
2. **Pacote 2 — Pipeline Longitudinal (`v1 → v2 → v4 → v5`):** `FEP`, $\Phi\text{ID}$, $\Omega_{4\text{D}}$ e `PyPhi` (IIT-3.0) sobre `N = 122.485` passos ([DOI `10.5281/zenodo.24569374`](https://doi.org/10.5281/zenodo.24569374)).
3. **Pacote 3 — Substrato Quântico & Spiking:** circuitos `WK_C180`/IBM, `Spiking-Quimb` e porta triádica `{-1, 0/MU, +1}`.
4. **Pacote 4 — Homologia com Atlas Públicos:** cruzamentos `HCP`, `BHA2`, `BICAN 5,78M`, `CODEX LPC`, `Visium DLPFC` e `seqFISH` ([DOI `10.5281/zenodo.24548874`](https://doi.org/10.5281/zenodo.24548874)).

---

## 4. Como Você Pode Ajudar

| Modalidade | Como contribuir | Contato / Canal |
| :--- | :--- | :--- |
| **Auditoria Científica & Código** | Revisar operadores matemáticos, reproduzir benchmarks do banco unificado e abrir pareceres críticos | [GitHub Discussions](https://github.com/fahbrain-omnimind/doxihewu-omnimind-kernel/discussions) / Issues |
| **Poder Computacional & Créditos** | Doação de créditos de GPU, nuvem, APIs de LLM ou tempo de QPU para a bateria psicodiagnóstica e runs quânticos | `psicofabs@gmail.com` |
| **Doação de Equipamentos / Hardware** | GPUs (≥ 12–24 GB VRAM), estações de trabalho, placas de aquisição/sensores e adaptações de hardware | `psicofabs@gmail.com` |
| **Apoio Financeiro Direto** | Financiamento contínuo ou pontual para custear infraestrutura, APIs, hardware e publicações abertas | **Ko-fi:** https://ko-fi.com/fahbrain_doxihewu <br> **Wise:** https://wise.com/pay/me/fabriciod1324 <br> **Pix (Itaú):** `6975fc53-9057-422c-9f55-c4f6924f1fc7` |

---

## 5. Documentos de Referência

- **Portal Científico & Downloads:** https://fahbrain-omnimind.github.io/Doxihewu-OmniMind-Kernel/
- **Computação Psicanalítica v3.0 (Artigo + Banco):** [DOI `10.5281/zenodo.24569374`](https://doi.org/10.5281/zenodo.24569374)
- **Da Geometria à Substância v2.4.2-rev2 (Livro-Mãe + Banco Unificado):** [DOI `10.5281/zenodo.24548874`](https://doi.org/10.5281/zenodo.24548874)
- **Política de Apoio e Auditoria:** [`AUDIT_AND_SUPPORT.md`](https://github.com/fahbrain-omnimind/Doxihewu-OmniMind-Kernel/blob/main/AUDIT_AND_SUPPORT.md)
