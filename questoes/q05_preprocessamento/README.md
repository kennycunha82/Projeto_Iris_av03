# Questão 05 - Aula 5 - Escala, codificação, divisão e pipeline

**Componente Curricular**: Machine Learning Aplicado (60h)  
**Instituição**: CETAM / Governo do Amazonas  
**Pontuação da Questão**: 20 pontos  

---

## 📋 Enunciado e Contexto

> Consulte no notebook: `2 Cópia de ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb` (SEMENTE = 42).

---

## ✏️ Respostas Detalhadas por Item

### Item a)
**Pergunta**: O que significa a divisão ser estratificada e por que ela importa nesta base?  
**Resposta**:  
Significa manter a proporção exata de flores de cada espécie em todos os conjuntos (Treino 60% = 90 flores; Validação 20% = 30 flores; Teste 20% = 30 flores). Garante exatamente 10 flores de cada espécie nos conjuntos de avaliação.

---

### Item b)
**Pergunta**: Calcule o z-score de comp_sepala = 6,7 cm (média 5,837; desvio 0,861) e Min-Max de comp_petala = 4,0 cm (min 1,10; max 6,90).  
**Resposta**:  
- **Z-score**: $Z = \frac{6,7 - 5,837}{0,861} = \frac{0,863}{0,861} \approx 1,00$.
- **Min-Max**: $X_{\text{norm}} = \frac{4,0 - 1,10}{6,90 - 1,10} = \frac{2,90}{5,80} = 0,50$.

---

### Item c)
**Pergunta**: Por que a média, desvio, mínimo e máximo devem vir apenas do treino? Como o Pipeline garante isso?  
**Resposta**:  
Para evitar vazamento de informação do conjunto de teste. O `Pipeline` garante isso executando `.fit()` exclusivamente no treino e aplicando `.transform()` na validação e no teste.

---

### Item d)
**Pergunta**: Com 3 espécies, quantas colunas o one-hot gera usando drop='first'? Por que não usar 0, 1 e 2?  
**Resposta**:  
Gera **2 colunas** (a 3ª espécie é a referência quando ambas são 0). Não se deve usar 0, 1 e 2 porque codificaria uma relação de ordem ou magnitude inexistente entre espécies nominais.

---

## 📊 Visualização de Resultados

![Gráfico Questão 05](grafico_q05_escalonamento.png)

- 🔗 **Link direto para a imagem**: [grafico_q05_escalonamento.png](grafico_q05_escalonamento.png)

---

[⬅️ Voltar para o README Principal](../../README.md)
