# Questão 08 - Aula 8 - k-NN e árvore de decisão

**Componente Curricular**: Machine Learning Aplicado (60h)  
**Instituição**: CETAM / Governo do Amazonas  
**Pontuação da Questão**: 20 pontos  

---

## 📋 Enunciado e Contexto

> Consulte no notebook: `2 Cópia de ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb` (SEMENTE = 42).

---

## ✏️ Respostas Detalhadas por Item

### Item a)
**Pergunta**: Por que k=1 tem acurácia 1,000 no treino e só 0,900 na validação? Por que k-NN exige padronizar e a árvore não?  
**Resposta**:  
- $k=1$ sofre de **overfitting** (decora o treino consultando a própria flor).
- k-NN calcula distância euclidiana (depende da escala das variáveis); árvores fazem divisões ortogonais em eixos individuais, sendo invariantes à escala.

---

### Item b)
**Pergunta**: Calcule o Gini da raiz (90 flores, 30 de cada espécie). A divisão isola 30 setosas (esquerda) e deixa 60 flores (direita). Calcule o Gini dos filhos e o ponderado.  
**Resposta**:  
- **Gini da Raiz**: $G = 1 - \left[\left(\frac{30}{90}\right)^2 + \left(\frac{30}{90}\right)^2 + \left(\frac{30}{90}\right)^2\right] = 1 - 3\left(\frac{1}{9}\right) = 0,667$.
- **Gini Filho Esquerdo** (30 setosas, nó puro): $G = 1 - (1)^2 = 0,000$.
- **Gini Filho Direito** (60 flores, 30 versicolor / 30 virginica): $G = 1 - \left[\left(\frac{30}{60}\right)^2 + \left(\frac{30}{60}\right)^2\right] = 1 - 0,50 = 0,500$.
- **Gini Ponderado**: $G_{\text{pond}} = \left(\frac{30}{90}\right)(0,000) + \left(\frac{60}{90}\right)(0,500) = 0,333$.

---

### Item c)
**Pergunta**: Classifique pelas regras da árvore: (X) comp_petala 4,0; larg_petala 1,3; comp_sepala 5,6. (Y) comp_petala 5,2; larg_petala 1,5; comp_sepala 6,5. (Z) comp_petala 5,0; larg_petala 1,9; comp_sepala 6,0.  
**Resposta**:  
- **(X)**: `comp_petala > 2,45` $\rightarrow$ `larg_petala <= 1,65` $\rightarrow$ `comp_petala <= 5,00` $\rightarrow$ **versicolor**.
- **(Y)**: `comp_petala > 2,45` $\rightarrow$ `larg_petala <= 1,65` $\rightarrow$ `comp_petala > 5,00` $\rightarrow$ `comp_sepala > 6,15` $\rightarrow$ **virginica**.
- **(Z)**: `comp_petala > 2,45` $\rightarrow$ `larg_petala > 1,65` $\rightarrow$ **virginica**.

---

### Item d)
**Pergunta**: As importâncias foram: comp_petala 0,516; larg_petala 0,468; comp_sepala 0,017; larg_sepala 0,000. O que isso diz?  
**Resposta**:  
As duas medidas da pétala concentram **mais de 98% da capacidade discriminatória** da árvore. As medidas da sépala têm relevância quase nula na divisão das espécies.

---

## 📊 Visualização de Resultados

![Gráfico Questão 08](grafico_q08_arvore_decisao.png)

- 🔗 **Link direto para a imagem**: [grafico_q08_arvore_decisao.png](grafico_q08_arvore_decisao.png)

---

[⬅️ Voltar para o README Principal](../../README.md)
