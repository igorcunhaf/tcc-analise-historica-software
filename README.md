# Análise histórica dos itens de licitação relacionados a sistemas de software no Brasil entre 2006 e 2024

## Sobre o trabalho

Trabalho de Conclusão de Curso em Sistemas de Informação da Universidade Federal de Lavras (UFLA), desenvolvido por Igor Cunha Ferreira.

A pesquisa analisa a evolução e a composição dos itens de licitação relacionados a sistemas de software, considerando a quantidade de itens e os valores estimados, organizados em categorias funcionais e macrogrupos.

## Fonte dos dados

Os dados utilizados são provenientes do repositório público do Compras.gov.br, especificamente do conjunto compras_legado.

https://repositorio.dados.gov.br/seges/comprasgov/compras_legado/

Foram analisados os arquivos de itens de licitação referentes ao período de 2006 a 2024.

## Tratamento dos dados

- Seleção de 39 códigos de serviços do CATSER;
- Classificação em categorias funcionais e macrogrupos;
- Identificação e remoção de registros duplicados;
- Triagem e revisão individual de valores atípicos;
- Correção monetária pelo IPCA;
- Análises de sensibilidade.

Após os tratamentos, a base final foi composta por 79.906 itens de licitação.

## Ambiente de execução

- Python 3.15.0
- Pandas 3.0.6
- NumPy 2.5.4
- Matplotlib 3.11.2
- Jupyter Notebook

## Estrutura do repositório

- `analise.ipynb`: notebook completo da análise.
- `outliers_revisados.csv`: decisões e justificativas referentes aos valores atípicos.
- `requirements.txt`: dependências e versões das bibliotecas.
- `.gitignore`: regras de exclusão de arquivos.

## Instruções de execução

1. Baixe este repositório.
2. Instale as dependências:

   ```bash
   python -m pip install -r requirements.txt
   ```

3. Baixe e descompacte os arquivos históricos de 2006 a 2024.
4. Crie uma pasta chamada `arquivos` no mesmo diretório do notebook e coloque os arquivos CSV originais nela.
5. Abra a pasta do projeto no VS Code, com a extensão Jupyter instalada.
6. Execute todas as células do notebook sequencialmente.


Os valores estimados não correspondem necessariamente aos montantes contratados ou efetivamente pagos. A cobertura dos anos finais da série também pode ser influenciada pela transição dos sistemas de contratações públicas.
