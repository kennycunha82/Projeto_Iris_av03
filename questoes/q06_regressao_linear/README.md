# Questão 06 - Aula 6 - Regressão linear: comprimento da pétala

**Componente Curricular**: Machine Learning Aplicado (60h)  
**Instituição**: CETAM / Governo do Amazonas  
**Pontuação da Questão**: 20 pontos  

---

## 📋 Enunciado e Contexto

> Consulte no notebook: `2 Cópia de ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb` (SEMENTE = 42).

---

## ✏️ Respostas Detalhadas por Item

### Item a)
**Pergunta**: Use a reta simples (^y = 1,0657 + 2,2450 * larg_petala) para prever o comprimento de flores com larg_petala = 1,0 cm e 2,0 cm. Interprete b1.  
**Resposta**:  
- Para $\text{larg\_petala} = 1,0\text{ cm}$: $\hat{y} = 1,0657 + 2,2450(1,0) = 3,31\text{ cm}$.
- Para $\text{larg\_petala} = 2,0\text{ cm}$: $\hat{y} = 1,0657 + 2,2450(2,0) = 5,56\text{ cm}$.
- **Interpretação de $b_1$**: A cada aumento de $1,0\text{ cm}$ na largura da pétala, o comprimento previsto da pétala aumenta, em média, $2,245\text{ cm}$.

---

### Item b)
**Pergunta**: Quanto o MAE caiu, em porcentagem, do modelo 1 para o modelo 3? Todos superam o baseline e a meta?  
**Resposta**:  
- **Queda do MAE**: De $0,431\text{ cm}$ (Modelo 1) para $0,174\text{ cm}$ (Modelo 3): $\frac{0,431 - 0,174}{0,431} \approx 59,63\%$ de redução.
- **Metas**: Todos superam amplamente o baseline ($R^2 = -0,002$) e a meta ($R^2 \ge 0,90$), atingindo $R^2$ de $0,907$, $0,974$ e $0,982$.

---

### Item c)
**Pergunta**: Nos resíduos do modelo 3 (média 0,060 cm, desvio 0,229 cm), o que a média perto de zero indica? E um padrão curvo?  
**Resposta**:  
- Média perto de zero ($0,060\text{ cm}$) indica ausência de viés sistemático de superestimar ou subestimar.
- Um padrão curvo indicaria não-linearidade não capturada pelo modelo linear.

---

### Item d)
**Pergunta**: No modelo 3, o coeficiente de especie_virginica é 1,886. O que ele significa?  
**Resposta**:  
Significa que, mantendo as demais medidas constantes, pertencer à espécie *virginica* adiciona em média $1,886\text{ cm}$ ao comprimento da pétala em relação à espécie de referência (*setosa*).

---

## 📊 Visualização de Resultados

![Gráfico Questão 06](grafico_q06_residuos_regressao.png)

- 🔗 **Link direto para a imagem**: [grafico_q06_residuos_regressao.png](grafico_q06_residuos_regressao.png)

---

[⬅️ Voltar para o README Principal](../../README.md)
