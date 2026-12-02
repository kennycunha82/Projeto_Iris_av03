# Questão 12 - Aula 12 - Métricas de regressão e validação cruzada

**Componente Curricular**: Machine Learning Aplicado (60h)  
**Instituição**: CETAM / Governo do Amazonas  
**Pontuação da Questão**: 20 pontos  

---

## 📋 Enunciado e Contexto

> Consulte no notebook: `2 Cópia de ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb` (SEMENTE = 42).

---

## ✏️ Respostas Detalhadas por Item

### Item a)
**Pergunta**: Com os cinco erros (-0,161; 0,001; 0,028; -0,274; 0,012), calcule MAE e RMSE. Por que RMSE é maior?  
**Resposta**:  
- **MAE**: $\frac{0,161 + 0,001 + 0,028 + 0,274 + 0,012}{5} = \frac{0,476}{5} = 0,0952\text{ cm}$.
- **RMSE**: $\sqrt{\frac{(-0,161)^2 + (0,001)^2 + (0,028)^2 + (-0,274)^2 + (0,012)^2}{5}} = \sqrt{\frac{0,101926}{5}} \approx 0,1428\text{ cm}$.
- **Motivo**: O RMSE é maior que o MAE porque eleva os erros ao quadrado antes da média, atribuindo peso desproporcional a erros maiores (como $-0,274\text{ cm}$).

---

### Item b)
**Pergunta**: Interprete R2 = 0,982 e explique como ele é calculado a partir das somas de quadrados.  
**Resposta**:  
$R^2 = 0,982$ indica que o modelo de regressão explica $98,2\%$ da variabilidade do comprimento da pétala. É calculado como $1 - \frac{\text{Soma dos Quadrados dos Resíduos (SQres)}}{\text{Soma dos Quadrados Totais (SQtot)}}$.

---

### Item c)
**Pergunta**: Na tabela, a acurácia variou de 0,833 a 1,000. Quantas flores a mais/menos representa em 30? Que lição se tira?  
**Resposta**:  
Representa uma variação de **5 flores** em 30 ($25/30 = 0,833$ vs $30/30 = 1,000$). Lição: validações de divisão única oscilam fortemente por amostragem aleatória; deve-se usar validação cruzada.

---

### Item d)
**Pergunta**: Na CV de 5 dobras (120 flores), a logística teve 0,958 vs k-NN 0,925. O que mostra? Quantas flores por dobra?  
**Resposta**:  
Mostra que a regressão logística é superior e mais consistente. Cada dobra possui $\frac{120}{5} = 24\text{ flores}$.

---

## 📊 Visualização de Resultados

![Gráfico Questão 12](grafico_q12_instabilidade_cv.png)

- 🔗 **Link direto para a imagem**: [grafico_q12_instabilidade_cv.png](grafico_q12_instabilidade_cv.png)

---

[⬅️ Voltar para o README Principal](../../README.md)
