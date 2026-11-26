# Auditoria e Reprodutibilidade

Este repositório expõe a base pública auditável do **Doxihewu-OmniMind Kernel**, com separação explícita entre dados empíricos verificáveis, testes nulos e limites metodológicos.

## Documentos de Referência

- [Guia de Reprodutibilidade (PT-BR)](https://github.com/fahbrain-omnimind/Doxihewu-OmniMind-Kernel/blob/main/docs/REPRODUCIBILITY.md) · [Reproducibility (EN)](https://github.com/fahbrain-omnimind/Doxihewu-OmniMind-Kernel/blob/main/docs/REPRODUCIBILITY_EN.md)
- [Modelo de Ameaças (PT-BR)](https://github.com/fahbrain-omnimind/Doxihewu-OmniMind-Kernel/blob/main/docs/THREAT_MODEL.md) · [Threat Model (EN)](https://github.com/fahbrain-omnimind/Doxihewu-OmniMind-Kernel/blob/main/docs/THREAT_MODEL_EN.md)
- [Auditoria de Segurança](https://github.com/fahbrain-omnimind/Doxihewu-OmniMind-Kernel/blob/main/SECURITY_AUDIT.md)
- [Aviso de Risco](https://github.com/fahbrain-omnimind/Doxihewu-OmniMind-Kernel/blob/main/RISK_NOTICE.md)

## Pipeline de Verificação Empírica

1. **Validação Walk-Forward Estrita (4 Dobras):** Sem vazamento futuro; normalização causal (`CausalRevIN` / `DualScaleRevIN`) ajustada apenas no conjunto de treino de cada dobra.
2. **Controle Nulo por Permutação por Blocos (Block-Bootstrap):** 200 permutações com blocos de 120 passos preservando autocorrelação local.
3. **Triangulação Informacional:**
   - **FEP / Predição Ativa:** `skill_gain_pct` sobre baseline de persistência.
   - **$\Phi\text{ID}$ & O-Informação:** Sinergia vs. redundância contínua nos 4 macro-nós emergentes (`E1..E4`).
   - **IIT-3.0 (PyPhi):** Cálculo de $\Phi$ discreto com distância de Wasserstein (EMD) e verificação contra `phi_null = 0`.
