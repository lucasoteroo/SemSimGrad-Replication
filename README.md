# Replicação e Extensão do SemSimGrad

Projeto da disciplina **Mineração de Texto — UFRPE/UABJ**.

Autor: **Lucas Sotero**

Artigo replicado: **Short answer grading with sentence similarity and a few given grades**  
Desmarais et al., Educational Data Mining (EDM), 2025.

## Objetivo

Reproduzir os principais experimentos do SemSimGrad e investigar uma extensão:
**a estratégia usada para escolher as 15 respostas corrigidas manualmente
influencia o desempenho?**

A extensão compara:

1. seleção uniforme por posição (`uniform_index`);
2. seleção distribuída pela faixa real de similaridade (`quantile_similarity`);
3. seleção aleatória (`random`) com cinco sementes.

## Estrutura do repositório

```text
SemSimGrad-Replication/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── SemSimGrad_Projeto_MT_2026_FINAL.ipynb
├── data/
│   └── README.md
└── results/
    ├── README.md
    ├── tables/
    ├── figures/
    └── logs/
```

## Dataset

O notebook baixa automaticamente o **Mohler ASAG**.

- configuração: `raw`
- split: `open_ended`
- idioma: inglês
- 2.273 respostas abertas
- 81 IDs públicos de questões abertas
- licença: CC BY 4.0

Consulte `data/README.md` para detalhes e fallback.

## Modelos avaliados

- `sentence-transformers/all-MiniLM-L6-v2`
- `BAAI/bge-m3`
- `mixedbread-ai/mxbai-embed-large-v1`

O artigo também avalia `text-embedding-3-small`. A implementação opcional está
no notebook, mas não foi usada nos resultados principais porque requer API externa.

## Protocolo principal

- sem pré-processamento textual;
- sem fine-tuning;
- similaridade de cosseno entre resposta de referência e resposta do aluno;
- 15 respostas corrigidas por questão;
- suavização Gaussiana;
- `sigma = 0.046`;
- métricas: correlação de Pearson, micro-RMSE e macro-RMSE;
- sementes: `42, 7, 21, 123, 2026`.

## Como reproduzir no Google Colab

1. Abra `notebooks/SemSimGrad_Projeto_MT_2026_FINAL.ipynb`.
2. Em **Runtime / Change runtime type**, selecione GPU.
3. Execute as células em ordem.
4. O notebook baixa o dataset automaticamente.
5. Os modelos são baixados automaticamente na primeira execução.
6. Os resultados são gravados em `results/`.

O ambiente original utilizou:

- Python 3.13.16
- NVIDIA Tesla T4
- CUDA 13.0
- PyTorch 2.14.1+cu130

As demais dependências estão em `requirements.txt`.

## Resultados principais

### Correlação similaridade × nota

| Modelo | Artigo | Replicação |
|---|---:|---:|
| all-MiniLM-L6-v2 | 0.482 | 0.493 |
| BGE-M3 | 0.517 | 0.516 |
| mxbai-embed-large | 0.523 | 0.527 |

### SemSimGrad — mxbai, k=15, sigma=0.046

| Medida | Artigo | Replicação |
|---|---:|---:|
| Correlação | 0.623 | 0.634 |
| RMSE do artigo / macro-RMSE da réplica | 0.726 | 0.742 |

A implementação `floor` produziu macro-RMSE de aproximadamente **0.704**,
enquanto `round` produziu aproximadamente **0.742**, evidenciando sensibilidade
a uma decisão de implementação não detalhada no artigo.

### Extensão

A seleção distribuída por similaridade apresentou menor RMSE que a seleção
uniforme nos três encoders.

No `mxbai-embed-large`:

- uniforme: micro-RMSE ≈ 0.816;
- por similaridade: micro-RMSE ≈ 0.801;
- aleatória (5 sementes): média ≈ 0.849 ± 0.060.

## Reprodutibilidade

O notebook:

- fixa cinco sementes;
- registra versões e hardware;
- gera CSVs de resultados;
- gera figuras;
- registra manifesto da execução;
- mantém explícitas as ambiguidades 80×81 questões e `round`×`floor`.

## Resultados e logs

Veja `results/README.md`.

Os arquivos existentes no repositório foram extraídos da execução registrada
no notebook. Ao executar o notebook novamente, os CSVs completos e logs são
regenerados.

## Referências

- Desmarais, M. C. et al. (2025). *Short answer grading with sentence similarity and a few given grades*. EDM 2025.
- Mohler, M. and Mihalcea, R. (2009). *Text-to-Text Semantic Similarity for Automatic Short Answer Grading*.
