# Álcool ou Gasolina
## Pega Constellation

## Objetivo

- Informar preço do álcool e preço da gasolina.
- Calcular automaticamente o índice de comparação entre os combustíveis.
- Aplicar regra de decisão (70%) para identificar o combustível mais econômico.
- Exibir ao usuário o resultado com a recomendação de abastecimento.
- Demonstrar no Pega o uso de Case Type, Data Transform.

## Case Type - Álcool ou Gasolina

![alt text](image.png)

## Status

- Pendente-Informar Preços (Entrada)
- Resolvido-Cálculo Concluído (Resultado)

## Data Type

- HistoricoCombustivel
    - CaseID
    - DataCalculo
    - MelhorCombustivel
    - PrecoGasolina
    - PecoAlcool
    - Indice

## Data Page Savable

- **Source:** Data Transform ou Lookup
- **When:** Testa se .CaseID = ""
    - Se vazio -> Data Transform
    - Senão -> Lookup

## Stage: Entrada/ Informar Preços

![alt text](Capturar_2026_03_09_20_02_22_435.png)

## Stage: Resultado / Exibir Resultado

![alt text](Capturar_2026_03_09_20_02_53_477.png)

## Detalhes

![alt text](Capturar_2026_03_09_20_03_08_446.png)

## Histórico de Combustível (Query)

![alt text](Capturar_2026_03_09_20_03_25_434.png)

## Contatos

- E-mail: [kba.2879@gmail.com](mailTo:kba.2879@gmail.com)

- Linkedin: [/katarine-albuquerque](https://www.linkedin.com/in/katarine-albuquerque/)