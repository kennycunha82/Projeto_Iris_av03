# 🌿 Guia Definitivo do Assistente GitHub - Avaliação AV03
### Machine Learning Aplicado - Curso Técnico em Inteligência Artificial
**GOVERNO DO ESTADO DO AMAZONAS | CENTRO DE EDUCAÇÃO TECNOLÓGICA DO AMAZONAS (CETAM)- UNIDADE GALILEIA**

---

## 📌 Apresentação do Projeto
Este repositório contém a **solução completa, estruturada e organizada da Avaliação AV03** do componente curricular **Machine Learning Aplicado (60h)**. O projeto abrange as **20 Aulas do curso**, utilizando a base de dados clássica `iris.csv` (150 flores, 3 espécies e 4 medições em cm) e o notebook executado sob a semente fixa **SEED = 42**.

---

## 📊 Resumo do Desempenho no Teste (30 flores)

| Métricas do Canvas Previsto vs Realizado | Meta | Resultado no Teste | Situação |
| :--- | :---: | :---: | :---: |
| **Acurácia Global (Classificação)** | $\ge 0,930$ | **0,933** ($93,3\%$) |  Atingida |
| **Menor Recall por Espécie** | $\ge 0,900$ | **0,900** ($90,0\%$) |  Atingida |
| **$R^2$ do Comprimento da Pétala** | $\ge 0,900$ | **0,970** ($97,0\%$) |  Atingida |
| **Erro Médio Absoluto (MAE Regressão)** | — | **0,20 cm** | Excelente |

---

## 📂 Estrutura de Pastas do Repositório

O repositório foi organizado com separação modular por questão, contendo a pergunta, desenvolvimento dos cálculos, respostas explicativas e imagens dos gráficos gerados.

```
.
├── README.md                              <- README Principal de Apresentação
├── .gitignore                             <- Arquivos ignorados pelo Git
├── requirements.txt                       <- Dependências e versões exatas
└── questoes/                              <- Pastas individuais por questão
    ├── q01_fundamentos/                   <- Questão 01
    │   ├── README.md
    │   └── grafico_q01_regras_arvore.png
    ├── q02_canvas/                        <- Questão 02
    │   ├── README.md
    │   └── grafico_q02_vazamento.png
    ├── q03_eda/                           <- Questão 03
    │   ├── README.md
    │   └── grafico_q03_eda_hist_boxplot.png
    ├── ...
    └── q20_apresentacao_canvas/           <- Questão 20
        ├── README.md
        └── grafico_q20_canvas_previsto_realizado.png
```

---

## 🗺️ Índice Geral das Questões (01 a 20)

| # | Aula / Tema | Pontos | README da Questão | Imagem do Gráfico |
| :-: | :--- | :-: | :---: | :---: |
| **01** | Aula 1 - Programação Tradicional vs ML | 30 | [Visualizar Q01](questoes/q01_fundamentos/README.md) | [Gráfico Q01](questoes/q01_fundamentos/grafico_q01_regras_arvore.png) |
| **02** | Aula 2 - Canvas de Projeto & Vazamento | 20 | [Visualizar Q02](questoes/q02_canvas/README.md) | [Gráfico Q02](questoes/q02_canvas/grafico_q02_vazamento.png) |
| **03** | Aula 3 - Dicionário de Dados & EDA | 20 | [Visualizar Q03](questoes/q03_eda/README.md) | [Gráfico Q03](questoes/q03_eda/grafico_q03_eda_hist_boxplot.png) |
| **04** | Aula 4 - Faltantes, Duplicadas & Outliers | 20 | [Visualizar Q04](questoes/q04_qualidade_dados/README.md) | [Gráfico Q04](questoes/q04_qualidade_dados/grafico_q04_imputacao_rmse.png) |
| **05** | Aula 5 - Escala, Codificação & Pipeline | 20 | [Visualizar Q05](questoes/q05_preprocessamento/README.md) | [Gráfico Q05](questoes/q05_preprocessamento/grafico_q05_escalonamento.png) |
| **06** | Aula 6 - Regressão Linear Simples/Múltipla | 20 | [Visualizar Q06](questoes/q06_regressao_linear/README.md) | [Gráfico Q06](questoes/q06_regressao_linear/grafico_q06_residuos_regressao.png) |
| **07** | Aula 7 - Regressão Logística & Limiar | 20 | [Visualizar Q07](questoes/q07_regressao_logistica/README.md) | [Gráfico Q07](questoes/q07_regressao_logistica/grafico_q07_sigmoide_limiares.png) |
| **08** | Aula 8 - k-NN & Árvore de Decisão | 20 | [Visualizar Q08](questoes/q08_knn_arvore/README.md) | [Gráfico Q08](questoes/q08_knn_arvore/grafico_q08_arvore_decisao.png) |
| **09** | Aula 9 - Random Forest | 20 | [Visualizar Q09](questoes/q09_random_forest/README.md) | [Gráfico Q09](questoes/q09_random_forest/grafico_q09_importancia_rf.png) |
| **10** | Aula 10 - SVM & Kernels | 20 | [Visualizar Q10](questoes/q10_svm_kernels/README.md) | [Gráfico Q10](questoes/q10_svm_kernels/grafico_q10_svm_luas.png) |
| **11** | Aula 11 - Matriz de Confusão & Métricas | 20 | [Visualizar Q11](questoes/q11_metricas_classificacao/README.md) | [Gráfico Q11](questoes/q11_metricas_classificacao/grafico_q11_matriz_confusao.png) |
| **12** | Aula 12 - Validação Cruzada (CV) | 20 | [Visualizar Q12](questoes/q12_metricas_regressao_cv/README.md) | [Gráfico Q12](questoes/q12_metricas_regressao_cv/grafico_q12_instabilidade_cv.png) |
| **13** | Aula 13 - Overfitting & Regularização | 20 | [Visualizar Q13](questoes/q13_overfitting_regularizacao/README.md) | [Gráfico Q13](questoes/q13_overfitting_regularizacao/grafico_q13_overfitting_curvas.png) |
| **14** | Aula 14 - Agrupamento K-Means por Dentro | 20 | [Visualizar Q14](questoes/q14_kmeans_algoritmo/README.md) | [Gráfico Q14](questoes/q14_kmeans_algoritmo/grafico_q14_kmeans_passos.png) |
| **15** | Aula 15 - Escolha de k & Clusters | 20 | [Visualizar Q15](questoes/q15_escolha_k_clusters/README.md) | [Gráfico Q15](questoes/q15_escolha_k_clusters/grafico_q15_silhueta_cotovelo.png) |
| **16** | Aula 16 - Hierárquico & DBSCAN | 20 | [Visualizar Q16](questoes/q16_hierarquico_dbscan/README.md) | [Gráfico Q16](questoes/q16_hierarquico_dbscan/grafico_q16_dendrograma_dbscan.png) |
| **17** | Aula 17 - PCA & t-SNE | 20 | [Visualizar Q17](questoes/q17_pca_tsne/README.md) | [Gráfico Q17](questoes/q17_pca_tsne/grafico_q17_pca_variancia.png) |
| **18** | Aula 18 - Reprodutibilidade & Git | 20 | [Visualizar Q18](questoes/q18_reprodutibilidade_git/README.md) | [Gráfico Q18](questoes/q18_reprodutibilidade_git/grafico_q18_importancias_comparadas.png) |
| **19** | Aula 19 - Comunicação & Confiança | 20 | [Visualizar Q19](questoes/q19_comunicacao_confianca/README.md) | [Gráfico Q19](questoes/q19_comunicacao_confianca/grafico_q19_confianca_acerto.png) |
| **20** | Aula 20 - Apresentação & Canvas Final | 20 | [Visualizar Q20](questoes/q20_apresentacao_canvas/README.md) | [Gráfico Q20](questoes/q20_apresentacao_canvas/grafico_q20_canvas_previsto_realizado.png) |

---

## 🛠️ Como Adicionar e Publicar no Seu GitHub

1. Faça o download do arquivo compactado `repositorio_av03_github.zip`.
2. Extraia o conteúdo no seu computador.
3. Abra o terminal na pasta extraída e execute os comandos:

```bash
git init
git add .
git commit -m "Adiciona repositório estruturado da Avaliação AV03 com READMEs e gráficos"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/NOME_DO_REPOSITORIO.git
git push -u origin main
```
