A ferramenta matemática utilizada para modelar esse comportamento é a Distribuição Normal. Famosa por seu gráfico em formato de "curva de sino", ela é definida por dois parâmetros simples:
    
1. Média (μ - Mu): O ponto central da curva. Representa o valor mais provável ou "típico" do atributo. Em nosso caso, é o nível de criatividade esperado para uma determinada função.

2. Desvio Padrão (σ - Sigma): Mede a "dispersão" ou "espalhamento" dos dados.
    * Um desvio padrão baixo resulta em uma curva alta e estreita, significando que a maioria dos indivíduos terá um valor muito próximo da média.
    * Um desvio padrão alto resulta em uma curva baixa e larga, indicando uma maior variedade de valores.

Ao usar a Distribuição Normal, garantimos que os valores gerados sejam mais frequentemente próximos da média definida para cada profissão, com valores extremos (muito baixos ou muito altos) sendo progressivamente mais raros.

### Implementação e análise de casos de uso
O Java fornece um método direto para isso: `ThreadLocalRandom.current().nextGaussian()`. Ele retorna um valor de uma distribuição normal padrão (média 0, desvio padrão 1). Para usar esse valor, nós o ajustamos para a nossa média e desvio padrão desejados com a fórmula:
```java
valorBruto = media + (amostraGaussiana * desvioPadrao)
```

![image](https://github.com/user-attachments/assets/9c488e26-9b9e-489c-ae73-0f8d7e6cc6e2)

### Clamping
A teoria matemática da Distribuição Normal se estende do infinito negativo ao positivo. Isso significa que a fórmula pode, ocasionalmente, gerar valores fora do nosso intervalo desejado de [0, 100].

Para corrigir isso, aplicamos um "clamping" (fixação de limites) no resultado final, garantindo que qualquer valor abaixo de 0 se torne 0, e qualquer valor acima de 100 se torne 100.
```java
int finalValue = (int) Math.round(Math.max(0, Math.min(100, rawValue)));
```