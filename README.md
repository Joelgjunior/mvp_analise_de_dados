# MVP Análise de Dados: atuações do Banco Central no mercado de câmbio

**Aluno:** Joel da Silva Gouveia Junior · **Matrícula:** 4052026000472
**Disciplina:** Análise de Dados (Pós-graduação em Ciência de Dados e Analytics, PUC-Rio)

## Problema
Como o Banco Central usou cada instrumento de atuação no câmbio (swap cambial, compra e venda à vista, venda com recompra e outros) desde 1999, e se os dados publicados estão prontos para análise. O trabalho é descritivo e termina na preparação dos dados, sem modelo.

Perguntas:
- **H1:** qual instrumento o BC mais usou em cada período, e isso mudou ao longo do tempo?
- **H2:** quanto do volume oferecido o BC aceita, e isso muda conforme o instrumento e o tratamento dos leilões sem aceite?

## Dados
- **Fonte:** Banco Central do Brasil, Dados Abertos, [Histórico de Atuações no Mercado de Câmbio](https://dadosabertos.bcb.gov.br/dataset/historico-de-atuacoes-no-mercado-de-cambio).
- **Arquivo:** `historico-atuacoes-mercado-cambio.csv`, cópia sem edição do arquivo do BC, que é atualizado todo mês (10.546 linhas, 15 colunas, operações de 22/01/1999 a 30/11/2026, último registro em 30/11/2026).
- **Licença:** [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Crédito: Banco Central do Brasil. O CSV continua sob a mesma licença.
- Sem dados pessoais ou sigilosos.

## Como executar
1. Abrir o notebook no Google Colab: https://colab.research.google.com/github/Joelgjunior/mvp_analise_de_dados/blob/main/mvp_cambio_bc.ipynb
2. Menu **Ambiente de execução > Reiniciar e executar tudo**.
3. Os dados são lidos por URL do GitHub (variável `URL_DADOS`, no começo da seção 3). Não há arquivo local nem senha.

Bibliotecas: Python 3.13.18, pandas 2.2.3, numpy 2.4.6 e matplotlib 3.10.0. Versões em `requirements.txt`. Semente fixa: `SEED = 7` (a análise não usa sorteio).

## Estrutura
- `mvp_cambio_bc.ipynb`: notebook com problema, dados, análise exploratória, decisões e conclusão
- `historico-atuacoes-mercado-cambio.csv`: dados
- `requirements.txt`: bibliotecas

## Decisões em resumo
- **D1:** o período é dividido em duas eras, 1999-2012 e 2013-2026. Comparação com não dividir e com três períodos.
- **D2:** zero na taxa de corte com volume aceito zero vira ausente (759 linhas). Comparação com manter o zero.
- **D3:** leilões sem aceite ficam na razão aceito/ofertado, com a versão sem eles ao lado. Comparação das duas.

## Resultado
- H1: sim, mudou. A compra à vista foi o grupo mais frequente até 2012, e de 2013 em diante os swaps são cerca de 93% das operações.
- H2: o BC aceita, na mediana, metade do que oferece (0,50, ou 0,54 sem os leilões sem aceite). Na venda à vista aceita quase tudo, e em swap e venda com recompra fica perto de metade.
