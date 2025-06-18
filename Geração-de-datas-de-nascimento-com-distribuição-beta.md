# 1. A limitação da aleatoriedade uniforme.
A abordagem ingênua de minha parte para gerar uma idade foi escolher um número aleatório dentro de um intervalo fixo (18, 80). Isso é conhecido como distribuição uniforme, onde cada idade tem exatamente a mesma probabilidade de ser escolhida.
```java
int idade = ThreadLocalRandom.current().nextInt(18, 81);
```
Mas fica claro que essa abordagem falha em capturar a realidade do mundo. Por exemplo:
* Diretores: É muito mais provável encontrar um diretor de 50 anos, no auge de sua experiência, do que um de 25.
* Dublês: A carreira é fisicamente exigente. Um dublê de 25 anos é muito mais comum do que um de 55.
* Atores: Existem tanto atores mirins quanto atores veteranos de 90 anos, mas a maioria se concentra em uma faixa de idade adulta.

Uma distribuição uniforme trataria todas essas idades como igualmente prováveis, resultando em uma simulação pouco realista e que quebra a imersão.

# 2. Modelagem com a distribuição beta
A Distribuição Beta é uma família de distribuições de probabilidade contínuas definida no intervalo [0, 1]. Sua principal característica é a sua incrível flexibilidade. Usando apenas dois parâmetros, Alpha (α) e Beta (β), ela pode assumir uma vasta gama de formas, o que a torna perfeita para modelar uma grande variedade de fenômenos do mundo real. Os parâmetros α e β (ambos devem ser positivos) controlam a forma da curva de distribuição de probabilidade. A intuição por trás deles é a seguinte:
* Se `α > β`: A distribuição é inclinada para a esquerda. Isso significa que valores mais altos, próximos de 1, são mais prováveis. (Carreiras que exigem mais experiência.)
* Se `α < β`: A distribuição é inclinada para a direita. Valores mais baixos, próximos de 0, são mais prováveis. (Carreiras que dependem de vigor físico e começam cedo.)
* Se `α = β`: A distribuição é simétrica.
    * Se `α = β > 1`: A curva tem formato de sino, concentrando os valores em torno do centro (0.5). (Carreiras com uma progressão padrão.)
* Se `α = β = 1`: A curva é uma linha reta, resultando em uma distribuição uniforme.

## 2.1. Mapeando a distribuição beta para um intervalo de idade
A distribuição beta gera um valor no intervalo [0, 1]. Para usá-la para gerar idades, precisamos mapear esse valor para o nosso intervalo desejado `[idadeMínima, idadeMáxima]`. A fórmula é uma simples interpolação linear:
```java
idadeGerada = idadeMinima + amostraBeta * (idadeMaxima - idadeMinima)
```
Onde amostraBeta é o número aleatório entre 0 e 1 gerado pela distribuição.
* Se amostraBeta for 0.0, a idade será idadeMinima.
* Se amostraBeta for 1.0, a idade será idadeMaxima.
* Se amostraBeta for 0.5, a idade será exatamente o ponto médio do intervalo.

# 3. Implementação e análise de casos de uso
A implementação no `CrewMemberBirthDateService` centraliza a definição desses parâmetros para cada função `(CrewRoleEnum)`.

O método `sampleBeta` implementa uma técnica padrão para gerar um número aleatório que segue a distribuição. Ele se baseia na propriedade de que se X é uma variável aleatória com distribuição Gama `Gamma(α, 1)` e Y é `Gamma(β, 1)`, então a razão X / (X + Y) segue uma distribuição `Beta(α, β)`. O código `Math.pow(random.nextDouble(), 1.0 / alpha)` é uma forma eficiente, via amostragem por transformada inversa, de gerar uma amostra que se aproxima da distribuição Gama para este propósito.

![image](https://github.com/user-attachments/assets/2ba2e56e-a126-4b16-a165-fa1740de5f42)

