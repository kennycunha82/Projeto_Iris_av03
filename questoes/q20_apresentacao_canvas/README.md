# Questão 20 - Aula 20 - Apresentação final e Canvas previsto x realizado

**Componente Curricular**: Machine Learning Aplicado (60h)  
**Instituição**: CETAM / Governo do Amazonas  
**Pontuação da Questão**: 20 pontos  

---

## 📋 Enunciado e Contexto

> Consulte no notebook: `2 Cópia de ML_Aplicado_Iris_Completo_Aulas_1_a_20.ipynb` (SEMENTE = 42).

---

## ✏️ Respostas Detalhadas por Item

### Item a)
**Pergunta**: Calcule a nota de uma equipe com notas 3, 4, 4, 3, 2 e 4 conforme os pesos da rubrica.  
**Resposta**:  
Ponderação por peso:
$$\text{Nota} = \left(\frac{3}{4}\right)2,5 + \left(\frac{4}{4}\right)2,0 + \left(\frac{4}{4}\right)1,5 + \left(\frac{3}{4}\right)1,5 + \left(\frac{2}{4}\right)1,5 + \left(\frac{4}{4}\right)1,0$$
$$\text{Nota} = 1,875 + 2,0 + 1,5 + 1,125 + 0,75 + 1,0 = 8,25\text{ em 10.}$$

---

### Item b)
**Pergunta**: Verifique se o roteiro de 10 min soma o tempo. Se estourar 1 min, qual bloco encurtar?  
**Resposta**:  
- **Soma**: $1,0 + 1,5 + 2,0 + 2,0 + 1,5 + 1,5 + 0,5 = 10,0\text{ minutos}$.
- **Encurtar**: Encurtaria a seções de 'Comparação de Modelos' ou 'Agrupamento', preservando intactos o Canvas/Problema e os Resultados Finais do Teste.

---

### Item c)
**Pergunta**: No Canvas previsto x realizado, todas as metas foram atingidas? Aponte a mais frágil.  
**Resposta**:  
Todas as metas foram atingidas. A mais frágil foi o **menor recall por espécie** ($0,900$), que atingiu exatamente a meta limite no teste.

---

### Item d)
**Pergunta**: Responda à pergunta: 'Por que escolheram o modelo mais simples?'  
**Resposta**:  
*'Escolhemos a Regressão Logística porque seu desempenho na validação cruzada repetida (0,958 ± 0,031) ficou a menos de 1 desvio-padrão do modelo de maior pontuação (SVM, 0,972 ± 0,026), oferecendo total transparência nos coeficientes e menor custo computacional.'*

---

## 📊 Visualização de Resultados

![Gráfico Questão 20](grafico_q20_canvas_previsto_realizado.png)

- 🔗 **Link direto para a imagem**: [grafico_q20_canvas_previsto_realizado.png](grafico_q20_canvas_previsto_realizado.png)

---

[⬅️ Voltar para o README Principal](../../README.md)
