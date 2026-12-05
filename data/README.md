# Dados — Mohler ASAG

Este projeto **não duplica o dataset no repositório**. O notebook faz o
download automaticamente.

## Fonte principal

Hugging Face:

- Dataset: `yuh-anna/MohlerASAG`
- Configuração: `raw`
- Split: `open_ended`
- Idioma: inglês
- Respostas abertas usadas: **2.273**
- IDs públicos de questões abertas: **81**
- Licença: **CC BY 4.0**

O artigo replicado reporta 80 questões. A distribuição pública contém 81 IDs
de questões abertas; essa discrepância é analisada no notebook.

## Carregamento

```python
from datasets import load_dataset

ds = load_dataset(
    "yuh-anna/MohlerASAG",
    "raw",
    split="open_ended"
)
```

## Fallback

Caso o Hugging Face esteja indisponível, o notebook possui fallback para o
CSV público:

`https://raw.githubusercontent.com/Farhan-Yazdani/short-answer-grading/main/data/datasets/mohler_dataset.csv`

## Observação sobre IDs

No Hugging Face, IDs como `E01.Q01.A00` identificam respostas individuais.
Antes do agrupamento do SemSimGrad, o notebook remove o sufixo `.Axx`, obtendo
o ID da questão (`E01.Q01`).
