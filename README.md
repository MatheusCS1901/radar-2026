# Radar 2026 — buscador de propostas e planos de governo (Eleições 2026)

Trabalho de Recuperação de Informação na Web. Sistema completo, sem banco de dados:
índice invertido em arquivos, ranqueamento BM25, busca por frase e interface web local.

## Integrantes

Projeto desenvolvido para a disciplina de **Recuperação de Dados e Informações da Web** (PUC Minas):

- Eberson Soares Sena
- Frederico Henrique Pires da Silva
- Gustavo Vieira Fonseca
- Marcos Vinicius Nunes dos Santos
- Maria Luiza de Oliveira Campos
- Matheus da Costa Silva

## Como rodar (Python 3.8)

```
pip install -r requirements.txt          # ou: uv pip install -r requirements.txt
python indexar.py --csv corpus_eleicoes_2026_final.csv preparar     # ~2 min, uma vez
python indexar.py --csv corpus_eleicoes_2026_final.csv construir    # ~1,5 min
python buscador.py                       # abre http://localhost:8026
```

O arquivo `corpus_eleicoes_2026_final.csv` (Etapa 1) deve estar na pasta do projeto.

## Base de Dados (Corpus)

O arquivo `corpus_eleicoes_2026_final.csv` excede o limite de 100 MB do Git e está disponível na aba de Releases:

1. Baixe o arquivo na [Release v1.0](https://github.com/MatheusCS1901/radar-2026/releases/tag/v1.0).
2. Extraia o `corpus_eleicoes_2026_final.csv` na pasta raiz do projeto.
3. Siga os comandos de indexação (`preparar` e `construir`).

## Consultas

- `reforma tributária` — qualquer uma das palavras (ou "Todas", na interface)
- `"segurança pública"` — frase exata (índice posicional)
- `saúde -dengue` — exclui um termo

No terminal: `python indexar.py buscar "\"plano de governo\" saúde" --ano 2026`
Avaliação: `python avaliar.py` (grava `resultados/avaliacao.json`).

## Estrutura

| Arquivo | Função |
|---|---|
| `indexar.py` | linha de comando: preparar, construir, experimentos, buscar, info |
| `buscador.py` | servidor web local e API JSON |
| `avaliar.py` | avaliação automática (MRR, Acerto@1/10) e tempos |
| `riw_indice/preproc.py` | limpeza, tokens, stopwords, stemming |
| `riw_indice/corpus.py` | leitura do CSV, coleção tokenizada, textos.bin |
| `riw_indice/construtor.py` | SPIMI, fusão, buckets, índice posicional |
| `riw_indice/codificacao.py` | d-gap + Variable Byte |
| `riw_indice/leitor.py` | acesso ao índice; TF-IDF da Etapa 2 |
| `riw_indice/busca.py` | BM25, frase, filtros, reordenação, trechos |
| `web/` | interface (HTML, CSS e JavaScript puros) |

Licença MIT (arquivo `LICENSE`).
