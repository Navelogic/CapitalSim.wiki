A implementação no `CrewMemberGenderService` é uma geração probabilística ponderada, que atribui diferentes probabilidades a cada gênero e, crucialmente, ajusta essas probabilidades com base no contexto (neste caso, se o indivíduo é adulto ou não).

Em vez de cada resultado ter uma chance igual, atribuímos "pesos" ou "probabilidades" diferentes a cada um. A geração é então feita com base nesses pesos.

# 1. Implementação e análise por faixa etária
O serviço utiliza o parâmetro `isAdult` para selecionar qual modelo de probabilidade aplicar.

### Caso 1: Adultos (isAdult = true)
Para a população adulta, o modelo visa uma representação mais próxima da demografia, incluindo identidades não-binárias.
* Probabilidade Masculino: 49% (0.49)
* Probabilidade Feminino: 49% (0.49)
* Probabilidade Não-Binário: 2% (0.02)

A lógica de implementação é a seguinte:

1. Gera-se um número aleatório `roll` entre 0.0 e 1.0.
Se `roll < 0.49`, o resultado é `MALE`.
Caso contrário, se `roll < 0.98` (que é 0.49 do masculino + 0.49 do feminino), o resultado é `FEMALE`.
Caso contrário (se `roll` estiver nos 2% restantes, de 0.98 a 1.0), o resultado é `NON_BINARY`.

### Caso 2: Não-Adultos (isAdult = false)
Para crianças e adolescentes, o modelo é simplificado para uma divisão binária, com 50% de chance para cada um dos gêneros masculino e feminino.
* Probabilidade Masculino: 50% (0.5)
* Probabilidade Feminino: 50% (0.5)