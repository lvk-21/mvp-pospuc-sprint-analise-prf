# Gravidade dos acidentes nas rodovias federais (PRF, 2021 a 2025)

MVP da disciplina de Análise de Dados e Boas Práticas. O notebook faz a análise exploratória e o pré-processamento dos acidentes registrados pela Polícia Rodoviária Federal, com foco no que diferencia um acidente com vítima fatal dos demais.

## Perguntas

- **H1:** acidentes de madrugada e à noite têm proporção de ocorrências fatais maior do que os de pleno dia?
- **H2:** acidentes em pista simples têm proporção de fatais maior do que em pista dupla ou múltipla, mesmo dentro da mesma fase do dia?

## Conteúdo

| Arquivo | Descrição |
|---|---|
| `mvp-pospuc-sprint-analise-prf.ipynb` | Notebook com código, resultados, interpretações e decisões |
| `dados/datatran2021.zip` a `dados/datatran2025.zip` | Arquivos "Agrupados por ocorrência" baixados do portal da PRF em 20/12/2026, sem alteração |
| `dados/sha256.txt` | Hashes dos arquivos zip, para conferir a versão |

## Como executar

1. Abra o notebook no Google Colab: https://colab.research.google.com/github/lvk-21/mvp-pospuc-sprint-analise-prf/blob/main/mvp-pospuc-sprint-analise-prf.ipynb
2. Execute todas as células em ordem (Ambiente de execução > Executar tudo).

Os dados são lidos diretamente deste repositório pelo endereço `raw.githubusercontent.com`, sem upload manual, conta ou credencial. As bibliotecas usadas (pandas, numpy, matplotlib, seaborn e scikit-learn) já vêm instaladas no Colab, e as versões aparecem na primeira célula de código.

## Fonte dos dados

Polícia Rodoviária Federal, Dados Abertos: https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos/dados-abertos-da-prf

Dados públicos, sem identificação de pessoas. A PRF revisa os arquivos ao longo do tempo, por isso a versão usada está congelada na pasta `dados/`.

## Estrutura do notebook

1. Problema e perguntas
2. Fonte e significado dos dados
3. Ambiente e carregamento
4. Análise exploratória
5. Pré-processamento e decisões (D1 a D4, divisão treino/teste e codificação)
6. Respostas, conclusão, referências e declaração de uso de IA
7. Checklist de entrega
