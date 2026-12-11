# Antes e depois da pandemia: o perfil da criminalidade registrada no estado do Rio de Janeiro (2016 a 2026)

MVP da disciplina **Análise de Dados e Boas Práticas**.

**Autor:** Guilherme de Assis Mello (matrícula 4052026000598)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/GuilhermeDeAssis123/PUC_RIO_MVP_Analytics/blob/main/MVP_Criminalidade_RJ_Pandemia.ipynb)

## Objetivo

Análise exploratória e pré-processamento da série histórica mensal do Instituto de Segurança Pública do Rio de Janeiro (ISP-RJ). Cada linha da base representa um mês no estado. O trabalho é descritivo e compara três períodos: pré-pandemia (01/2016 a 02/2020), pandemia (03/2020 a 12/2021) e pós-pandemia (01/2022 a 06/2026).

- **H1:** no pós-pandemia, o estelionato passou a superar os roubos como principal crime patrimonial registrado?
- **H2:** quais crimes voltaram ao nível pré-pandemia e quais permaneceram abaixo ou acima dele?
- **H3:** os furtos passaram a superar os roubos, especialmente no caso dos celulares?

## Estrutura do repositório

| Caminho | Conteúdo |
|---|---|
| `MVP_Criminalidade_RJ_Pandemia.ipynb` | Notebook do trabalho (relatório, código e resultados) |
| `dados/DOMensalEstadoDesde1991.csv` | Cópia dos dados analisados (430 meses, 58 colunas), obtida do ISP em 11/12/2026 |
| `README.md` | Este arquivo |

## Como executar

1. Abra o notebook pelo botão **Open in Colab** acima.
2. No menu, escolha **Ambiente de execução > Executar tudo**.

Não é necessário enviar arquivos nem usar credenciais. O notebook lê o CSV deste repositório e confere a assinatura SHA-256 do conteúdo antes da análise, o que garante que a versão usada é sempre a mesma.

## Dependências

Python 3 com `pandas`, `numpy`, `matplotlib` e `seaborn` (já disponíveis no Colab). O notebook registra as versões utilizadas na seção 3. Nenhuma etapa envolve aleatoriedade.

## Fonte dos dados

- ISP-RJ, *Estatísticas de segurança: série histórica mensal no estado desde 01/1991*: https://www.ispdados.rj.gov.br/estatistica.html
- Portal de Dados Abertos do RJ: https://dadosabertos.rj.gov.br/dataset/isp-estatisticas-de-seguranca-publica

Dados públicos e agregados, sem informações pessoais, divulgados com base na Lei nº 12.527/2011. O ISP atualiza o arquivo mensalmente; por isso, a análise usa a cópia versionada neste repositório.

## Principais resultados

- O estelionato quase quadruplicou entre o pré e o pós-pandemia e, desde 11/2022, supera o total de roubos em todos os meses.
- Os roubos não voltaram ao nível anterior à pandemia, enquanto o furto de celular dobrou.
- Desde 09/2021, os furtos superam os roubos em todos os meses, o que retoma o padrão anterior a 2016.

Os detalhes, as limitações e as decisões de pré-processamento estão no notebook.
