# Classificação de tumores de mama benignos e malignos em imagens histopatológicas

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HenriqueSantos102022/breakhis-40x-classificacao/blob/main/classificacao_breakhis_40x.ipynb)

Este repositório classifica imagens de microscopia de tumores de mama como **benignas** ou **malignas** com redes neurais convolucionais. Ele usa as imagens com ampliação de **40X** da base pública [BreaKHis](https://web.inf.ufpr.br/vri/databases/breast-cancer-histopathological-database-breakhis/) (Spanhol et al., 2016).

Três redes pré-treinadas na ImageNet são comparadas: **ResNet50**, **MobileNetV2** e **EfficientNet-B0**. A avaliação segue um protocolo **com divisão por paciente**: as imagens de um mesmo paciente nunca aparecem ao mesmo tempo no treino e no teste.

Trabalho final da disciplina `<Sistemas de Visão Computacional>`, `<Programa de Pós-Graduação em Ciência da Computação / UFPI>`.
Autores: `<Emilly Sátiro>` e `<Henrique dos Santos>`.

---

## Sumário

- [Resultados](#resultados)
- [Como executar no Google Colab](#como-executar-no-google-colab)
- [Como executar localmente](#como-executar-localmente)
- [Estrutura do repositório](#estrutura-do-repositório)
- [O que o notebook faz](#o-que-o-notebook-faz)
- [Parâmetros](#parâmetros)
- [Arquivos gerados](#arquivos-gerados)
- [Reprodutibilidade](#reprodutibilidade)
- [Base de dados e citação](#base-de-dados-e-citação)

---

## Resultados

Média ± desvio padrão nas 5 partições de teste, em porcentagem, exceto a AUC.

| Métrica | ResNet50 | MobileNetV2 | EfficientNet-B0 |
|---|---|---|---|
| Acurácia | **85,6 ± 6,7** | 84,7 ± 7,8 | 82,1 ± 9,0 |
| Acurácia balanceada | **82,1 ± 8,4** | 79,5 ± 10,8 | 77,7 ± 12,0 |
| F1 | **89,7 ± 5,0** | 89,3 ± 5,6 | 87,2 ± 6,7 |
| AUC | **0,899 ± 0,063** | 0,887 ± 0,070 | 0,855 ± 0,107 |
| Sensibilidade | 92,3 ± 6,2 | **93,5 ± 5,2** | 89,4 ± 9,9 |
| Especificidade | **71,9 ± 18,6** | 65,4 ± 22,1 | 66,1 ± 28,6 |
| Taxa de reconhecimento por paciente (pasta) | **87,0 ± 6,1** | 86,5 ± 6,8 | 83,4 ± 7,9 |
| Parâmetros | 23,5 M | 2,2 M | 4,0 M |

**Comparação com o artigo da base.** O melhor resultado de Spanhol et al. (2016) para 40X é **83,8 ± 4,1%** (descritor PFTAS com classificador QDA), na mesma métrica de taxa de reconhecimento por paciente. As redes obtêm valores próximos ou maiores com um protocolo mais restrito. Com 5 partições, porém, a diferença não é estatisticamente significativa: o intervalo de confiança de 95% da ResNet50 vai de 79,4% a 94,6%.

<p align="center">
  <img src="resultados/figuras/roc_40x.png" width="420" alt="Curvas ROC dos três modelos">
</p>

---

## Como executar no Google Colab

É o jeito mais simples: não é preciso instalar nada nem baixar a base manualmente.

1. Clique no botão **Abrir no Colab**, no topo desta página.
2. Confira se a GPU está ativa: `Ambiente de execução > Alterar o tipo de ambiente de execução > GPU T4`.
3. Clique em `Ambiente de execução > Executar tudo`.
4. Autorize o acesso ao Google Drive quando o Colab pedir. Os resultados ficam salvos em `MyDrive/BreaKHis`.

O notebook baixa sozinho a base do site oficial (4,3 GB), extrai só as imagens 40X, treina os 15 modelos (3 redes × 5 partições) e gera todas as tabelas e figuras. Na GPU T4 gratuita, o processo leva cerca de **1h30**.

> **Se a sessão cair**, execute tudo de novo. As rodadas já concluídas estão salvas no Drive e são puladas.
>
> **Para não usar o Drive**, mude `USAR_DRIVE = False` na primeira célula. Nesse caso os resultados são apagados quando a sessão termina.
>
> **Se o download do site oficial estiver lento ou fora do ar**, baixe `BreaKHis_v1.tar.gz` pelo [site da base](https://web.inf.ufpr.br/vri/databases/breast-cancer-histopathological-database-breakhis/) e coloque o arquivo em `MyDrive/BreaKHis/` antes de executar.

## Como executar localmente

É preciso ter Python 3.10 ou mais recente e, de preferência, uma GPU NVIDIA com CUDA. Em CPU o treino funciona, mas é muito lento.

```bash
git clone https://github.com/HenriqueSantos102022/breakhis-40x-classificacao.git
cd breakhis-40x-classificacao
python -m venv .venv
source .venv/bin/activate          # no Windows: .venv\Scripts\activate
pip install -r requirements.txt    # para GPU, instale antes o PyTorch indicado em pytorch.org
jupyter notebook classificacao_breakhis_40x.ipynb
```

Depois, execute todas as células. Fora do Colab, os arquivos ficam dentro da pasta do repositório: as imagens em `imagens/` e os resultados em `resultados/`.

---

## Estrutura do repositório

```
.
├── classificacao_breakhis_40x.ipynb   # notebook com o experimento completo
├── README.md
├── requirements.txt                   # bibliotecas para rodar fora do Colab
├── dados/
│   └── split_40x.csv                  # divisão por paciente usada no trabalho
└── resultados/
    ├── tabela_resumo.csv / .tex       # tabela de resultados (média ± desvio)
    ├── resultados_por_fold.csv        # métricas de cada rodada
    ├── erros_por_subtipo.csv
    ├── comparacao_spanhol.csv
    ├── <modelo>_fold<k>_preds.csv     # predição de cada imagem de teste
    ├── <modelo>_fold<k>_hist.csv      # métricas de validação por época
    ├── <modelo>_fold<k>_info.json     # resumo de cada rodada
    └── figuras/                       # ROC, matrizes de confusão, curvas e exemplos
```

A base de imagens **não** está no repositório. O notebook a baixa do site oficial.

---

## O que o notebook faz

O notebook está dividido em seções numeradas, e cada uma começa com uma explicação.

| Etapa | Seções | Descrição |
|---|---|---|
| Preparação | 1–3 | Configuração, bibliotecas, download da base e extração só das imagens 40X (1.995 imagens). |
| Indexação | 4 | Tabela de imagens com rótulo, subtipo e paciente. As 82 pastas da base correspondem a **70 pacientes**, porque um paciente pode ter várias pastas, uma por seção de lâmina. |
| Divisão por paciente | 5 | Validação cruzada estratificada em 5 partições, feita sobre a lista de pacientes. Cada partição tem 42 pacientes de treino, 14 de validação e 14 de teste, e cada paciente fica no teste uma única vez. O notebook verifica que nenhum paciente aparece em dois conjuntos. |
| Pré-processamento | 6–7 | Imagens reduzidas à metade (350×230) e guardadas em memória. No treino, aumento de dados a cada época: recorte aleatório, inversões e variação de cor. |
| Modelos | 8 | ResNet50, MobileNetV2 e EfficientNet-B0 com pesos da ImageNet, última camada trocada por 2 saídas e rede inteira ajustada. |
| Treino | 10–11 | AdamW, perda ponderada pelo desbalanceamento das classes, escolha da melhor época pela AUC na validação e parada antecipada. |
| Avaliação | 9, 12–16 | Métricas por imagem e taxa de reconhecimento por paciente, curvas ROC, matrizes de confusão, erros por subtipo e curvas de validação. |
| Comparação | 17 | Comparação com os resultados de Spanhol et al. (2016) e intervalo de confiança de 95%. |

---

## Parâmetros

Todos ficam na célula **1. Configuração** do notebook.

| Parâmetro | Valor | Significado |
|---|---|---|
| `USAR_DRIVE` | `True` | salva resultados no Google Drive (só no Colab) |
| `MODELS` | 3 redes | redes avaliadas |
| `N_FOLDS` | 5 | número de partições da validação cruzada |
| `SEED` | 42 | semente da divisão e do treino |
| `EPOCHS` | 25 | máximo de épocas |
| `PATIENCE` | 7 | épocas sem melhora antes de parar |
| `BATCH` | 32 | imagens por lote |
| `LR`, `WD` | 1e-4 | taxa de aprendizado e decaimento de pesos |
| `IMG_HW`, `CROP_HW` | 230×350, 224×336 | tamanho guardado em memória e tamanho que entra na rede |
| `THRESH` | 0,5 | limiar da probabilidade de maligno |

---

## Arquivos gerados

| Arquivo | Conteúdo |
|---|---|
| `split_40x.csv` | uma linha por imagem, com caminho, rótulo, subtipo, pasta, paciente e o conjunto (`train`, `val` ou `test`) em cada partição |
| `resultados/tabela_resumo.*` | tabela principal, em CSV e LaTeX |
| `resultados/*_preds.csv` | para cada imagem de teste: paciente, subtipo, rótulo real, probabilidade de maligno e predição |
| `resultados/figuras/roc_40x.pdf` | curva ROC em PDF vetorial, pronta para o LaTeX |

---

## Reprodutibilidade

- A divisão por paciente é determinística. O notebook gera a divisão a partir da semente e confere se ela é idêntica a `dados/split_40x.csv`.
- As sementes do treino são fixas. Mesmo assim, operações em GPU não são totalmente determinísticas, então um novo treino pode diferir dos resultados acima em algumas casas decimais.
- Para obter as tabelas e figuras sem treinar de novo, copie a pasta `resultados/` deste repositório para `MyDrive/BreaKHis/resultados/` antes de executar. O notebook vai pular o treino e só refazer a avaliação.

---

## Base de dados e citação

A base BreaKHis foi criada pelo Laboratório VRI da UFPR e está disponível para fins de pesquisa no [site oficial](https://web.inf.ufpr.br/vri/databases/breast-cancer-histopathological-database-breakhis/). Ela não é redistribuída aqui. Ao usar a base, cite:

> SPANHOL, F. A.; OLIVEIRA, L. S.; PETITJEAN, C.; HEUTTE, L. A dataset for breast cancer histopathological image classification. *IEEE Transactions on Biomedical Engineering*, v. 63, n. 7, p. 1455–1462, 2016.

**Outras referências**

- HE, K. et al. Deep residual learning for image recognition. *CVPR*, 2016.
- SANDLER, M. et al. MobileNetV2: inverted residuals and linear bottlenecks. *CVPR*, 2018.
- TAN, M.; LE, Q. EfficientNet: rethinking model scaling for convolutional neural networks. *ICML*, 2019.
- LOSHCHILOV, I.; HUTTER, F. Decoupled weight decay regularization. *ICLR*, 2019.
