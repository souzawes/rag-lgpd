# RAG de ponta a ponta sobre a LGPD

Um RAG (Retrieval-Augmented Generation) completo, construído passo a passo em notebooks, que responde perguntas sobre a Lei Geral de Proteção de Dados (Lei nº 13.709/2018) usando o texto da própria lei como base de conhecimento.

Em vez de responder de memória, o modelo recebe os trechos da lei mais relacionados à pergunta e responde só com base neles, citando de onde tirou cada informação. Quando os trechos não têm a resposta, ele diz isso.

## Pipeline

| Notebook | Etapa | Saída |
|---|---|---|
| `01_extracao_limpeza` | Extrai o texto do PDF (PyMuPDF) e remove cabeçalho, rodapés e o fecho da lei | `data/interim/lgpd_corpo.txt` |
| `02_chunking` | Remove as anotações de alteração e divide o texto em chunks de até 800 caracteres | `data/processed/chunks.json` |
| `03_embeddings_indexacao` | Gera os embeddings (`multilingual-e5-small`, local) e grava no ChromaDB | `chroma_db/` |
| `04_geracao` | Busca os 5 trechos mais parecidos e gera a resposta com o Claude; compara respostas com e sem RAG | `resultados/respostas.json` |

Os resultados e a análise das respostas estão em [`docs/resultados_geracao.md`](docs/resultados_geracao.md).

## Como rodar

1. Ambiente com Python 3.11:
   ```
   conda create --name rag-lgpd python=3.11
   conda activate rag-lgpd
   pip install -r requirements.txt
   ```
2. Chave da API da Anthropic: copie `.env.example` para `.env` e preencha `ANTHROPIC_API_KEY`. O `.env` não é versionado.
3. Rode os notebooks de `src/` em ordem, de `01` a `04`, com o kernel do ambiente `rag-lgpd`.

Na primeira execução do notebook 03, o modelo de embedding é baixado do Hugging Face (~470 MB). Depois disso, só o notebook 04 precisa de internet, para chamar a API.

## Estrutura

```
data/raw/lgpd.pdf          texto compilado da LGPD (Planalto)
src/                       notebooks, em ordem de execução
perguntas/perguntas.json   perguntas usadas no notebook 04
resultados/respostas.json  respostas geradas (histórico de execuções)
docs/                      análise dos resultados
```

## Fonte

Texto compilado da Lei nº 13.709/2018, disponível em https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709compilado.htm (acessado em 25/10/2026).
