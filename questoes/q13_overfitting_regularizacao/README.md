# Questão 13 - Aula 13 - Overfitting, regularização

**Componente Curricular**: Machine Learning Aplicado (60h)  
**Instituição**: CETAM / Governo do Amazonas  
**Pontuação da Questão**: 20 pontos  

---

## 📋 Enunciado e Contexto

> Consulte no notebook: `2 Cópia de ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb` (SEMENTE = 42).

---

## ✏️ Respostas Detalhadas por Item

### Item a)
**Pergunta**: Diagnostique as profundidades 1 e 6 (underfitting, equilíbrio ou overfitting) e calcule a distância treino - validação.  
**Resposta**:  
- **Profundidade 1**: **Underfitting** (Treino $0,633$, Validação $0,617$, Distância $= 0,016$).
- **Profundidade 6**: **Overfitting** (Treino $0,890$, Validação $0,725$, Distância $= 0,165$).

---

### Item b)
**Pergunta**: Por que o Lasso foi melhor que a regressão linear simples e Ridge no ruído? Por que não significa que Lasso é sempre melhor?  
**Resposta**:  
O Lasso (penalização L1) zera os coeficientes de colunas irrelevantes de ruído (manteve 9 de 23). No projeto real com poucas variáveis legítimas e correlacionadas, o Lasso pode eliminar dados úteis, sendo a Regressão Linear ou Ridge preferíveis.

---

### Item c)
**Pergunta**: A logística (0,958) ficou abaixo do SVM (0,972). Por que o modelo final é mesmo a regressão logística?  
**Resposta**:  
Pela regra 'dentro de 1 desvio-padrão do melhor': O SVM teve $0,972 \pm 0,026$ (limite inferior $= 0,946$). Como a logística ($0,958$) é $\ge 0,946$, ela fica dentro da margem estatística e é escolhida por ser mais simples.

---

### Item d)
**Pergunta**: No teste, a acurácia foi 0,933 (IC 95% 0,83 a 1,00). A meta foi atingida por qual margem? Por que abrir o teste uma única vez?  
**Resposta**:  
- **Margem**: Superou a meta ($0,930$) por $0,003$ ($0,933 - 0,930$).
- **Teste único**: Para evitar vazamento humano e garantir uma estimativa de generalização não enviesada.

---

## 📊 Visualização de Resultados

![Gráfico Questão 13](grafico_q13_overfitting_curvas.png)

- 🔗 **Link direto para a imagem**: [grafico_q13_overfitting_curvas.png](grafico_q13_overfitting_curvas.png)

---

[⬅️ Voltar para o README Principal](../../README.md)
