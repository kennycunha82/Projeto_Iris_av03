# Questão 15 - Aula 15 - Escolha de k e interpretação dos clusters

**Componente Curricular**: Machine Learning Aplicado (60h)  
**Instituição**: CETAM / Governo do Amazonas  
**Pontuação da Questão**: 20 pontos  

---

## 📋 Enunciado e Contexto

> Consulte no notebook: `2 Cópia de ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb` (SEMENTE = 42).

---

## ✏️ Respostas Detalhadas por Item

### Item a)
**Pergunta**: Qual k a silhueta aponta como melhor? Por que o notebook escolheu k = 3? Qual a lição?  
**Resposta**:  
- A silhueta aponta **$k = 2$** ($0,580$) como o melhor isolamento estatístico.
- O notebook escolheu **$k = 3$** por motivação de domínio (distinguir as 3 espécies conhecidas).
- **Lição**: Indicadores matemáticos orientam, mas o conhecimento do problema orienta a decisão final.

---

### Item b)
**Pergunta**: Calcule a pureza do agrupamento com k = 3, rotulando cada grupo pela espécie majoritária.  
**Resposta**:  
G1: 50 setosa; G2: 39 versicolor; G3: 36 virginica.
- $\text{Pureza} = \frac{50 + 39 + 36}{150} = \frac{125}{150} \approx 0,833$ ($83,3\%$).

---

### Item c)
**Pergunta**: A inércia caiu quanto de k=2 para 3 e de 3 para 4? Por que a inércia sozinha não escolhe k?  
**Resposta**:  
- De $k=2$ para $3$: Queda de $82,766$ ($223,732 - 140,966$).
- De $k=3$ para $4$: Queda de $26,348$ ($140,966 - 114,618$).
- **Inércia sozinha**: Ela sempre cai conforme $k$ aumenta (seria $0$ com $k=150$), exigindo o método do cotovelo ou métricas complementares.

---

### Item d)
**Pergunta**: Sem padronizar o ARI foi 0,730 e com padronização 0,620. Explique por que padronizar piorou.  
**Resposta**:  
Como todas as medidas já estão em centímetros, a padronização deu peso igual para a `larg_sepala` (pouco discriminante), reduzindo a influência relativa das medidas da pétala.

---

## 📊 Visualização de Resultados

![Gráfico Questão 15](grafico_q15_silhueta_cotovelo.png)

- 🔗 **Link direto para a imagem**: [grafico_q15_silhueta_cotovelo.png](grafico_q15_silhueta_cotovelo.png)

---

[⬅️ Voltar para o README Principal](../../README.md)
