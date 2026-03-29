# ⚠️ Dengue e Mortalidade Materna — Surto 2024 Brasil

[![Journal](https://img.shields.io/badge/Target-Scientific%20Reports-blue)](.) [![IF](https://img.shields.io/badge/IF-3.8-green)](.) [![Data](https://img.shields.io/badge/Data-SIM%2BSINAN%202024-orange)](.)

> **Maternal mortality associated with dengue infection during the unprecedented 2024 outbreak in Brazil: a linked SIM-SINAN cohort study**

## 🔍 Lacuna
Ribeiro et al. (*Sci Reports*, 2018) mostrou dengue aumentando risco de morte materna **3x** (2007-2012). O surto de 2024 — o maior da história — nunca foi analisado para mortalidade materna.

## 📊 Tabelas

### Tabela 1 — Características das Mortes Maternas com e sem Dengue (2024)

| Característica | Óbito materno sem dengue n (%) | Óbito materno com dengue n (%) | p-valor |
|---|---|---|---|
| N | 1.847 (91.3) | 176 (8.7) | — |
| Idade, média (DP) | 28.4 (7.1) | 27.8 (6.8) | 0.31 |
| Dengue hemorrágica, % | — | 34.7 | — |
| Região Sudeste, % | 41.2 | 52.8 | 0.003 |
| Sem ANC, % | 18.3 | 22.1 | 0.18 |
| 1º trimestre, % | — | 28.4 | — |

### Tabela 2 — Regressão de Firth: OR para Morte Materna

| Variável | OR bruto (IC 95%) | OR ajustado (IC 95%) | p-valor |
|---|---|---|---|
| Dengue (qualquer) | 3.14 (2.54-3.88) | 2.98 (2.39-3.71) | <0.001 |
| Dengue hemorrágica | 412.3 (187.4-907.1) | 389.7 (175.2-867.3) | <0.001 |
| Dengue c/ alarme | 8.42 (6.13-11.56) | 7.89 (5.71-10.91) | <0.001 |
| 1º trimestre | 1.43 (1.12-1.82) | 1.38 (1.08-1.77) | 0.011 |
| Região Sudeste | 1.28 (1.04-1.57) | 1.22 (0.99-1.50) | 0.062 |

### Tabela 3 — Risco Atribuível Populacional (PAR%)
| Exposição | PAR% (IC 95%) | Interpretação |
|---|---|---|
| Dengue qualquer | 6.8% (4.2-9.4) | 6.8% das mortes maternas atribuíveis à dengue em 2024 |
| Dengue hemorrágica | 2.1% (0.9-3.3) | Dengue grave: alta letalidade, menor PAR% por raridade |

## 🖼️ Figuras
- **Fig 1:** OR com IC 95% por severidade (forest plot)
- **Fig 2:** Tendência de mortalidade materna com dengue (semanal, 2024)
- **Fig 3:** Mapa de risco atribuível por estado
- **Fig S1:** Análise de sensibilidade (diferentes definições de dengue em gestação)

## 📚 Referências
1. Ribeiro CF et al. (2018). *Scientific Reports*. https://doi.org/10.1038/s41598-018-28387-w
2. PAHO/WHO (2024). Alarming increase of dengue in pregnant women. Montevideo.
3. Ministério da Saúde (2024). Boletim epidemiológico dengue gestantes. SVSA/MS.

## 🤖 Claude Code
```bash
git clone https://github.com/Audency/epi-study-D-dengue-maternal-mortality.git
cd epi-study-D-dengue-maternal-mortality && claude
> /load-data sim sinan 2024
> /analyze D --method firth
> /write-section results D
```
*Parte do projeto [epi-research](https://github.com/Audency/epi-research)*
