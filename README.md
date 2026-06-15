# Aula 6 — Word Embeddings com Gensim (Word2Vec)

## Objetivo da aula

Introduzir **representações vetoriais densas de palavras** (word embeddings) utilizando a biblioteca **Gensim** e o algoritmo **Word2Vec**, explorando similaridade semântica, analogias vetoriais e modelos pré-treinados (GloVe).

## Conteúdo do repositório

| Arquivo | Descrição |
|---------|-----------|
| `embedings.ipynb` | Treinamento básico de Word2Vec com parâmetros `vector_size`, `window` e `min_count` |
| `word_embeding.ipynb` | Word2Vec com CBOW, similaridade de cosseno, odd-one-out e carregamento de GloVe |
| `exercicio.ipynb` | Exercícios introdutórios de embeddings |
| `exercicios_gensim_word2vec_corrigido.ipynb` | Lista completa de exercícios: vocabulário, similaridade, analogias e visualização |

## O que foi aprendido

- Diferença entre representações esparsas (BoW/TF-IDF) e **embeddings densos**
- Treinamento de **Word2Vec** (CBOW e Skip-gram) com Gensim
- Cálculo de **similaridade de cosseno** entre palavras
- Busca de **palavras mais próximas** no espaço vetorial
- **Analogias vetoriais** (ex.: rei - homem + mulher ≈ rainha)
- Salvamento e carregamento de modelos (`save_word2vec_format`, `load`)
- Uso de embeddings **pré-treinados** (GloVe via Gensim downloader)

## Dependências

```bash
pip install gensim matplotlib numpy
```

## Como executar

1. Abra `embedings.ipynb` ou `word_embeding.ipynb` para os conceitos base.
2. Resolva os exercícios em `exercicios_gensim_word2vec_corrigido.ipynb`.
3. Na primeira execução, o download de modelos GloVe pode levar alguns minutos.
