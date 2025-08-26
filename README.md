
# Classificador de Nível de Herói

## Descrição

Este projeto é um **classificador de heróis por nível** baseado na quantidade de experiência (XP).  
O usuário pode cadastrar vários heróis, informando o **nome** e a **quantidade de XP**, e o programa determina automaticamente o nível correspondente.

## Níveis

- XP < 1.000 → Ferro
- 1.001 ≤ XP ≤ 2.000 → Bronze
- 2.001 ≤ XP ≤ 5.000 → Prata
- 5.001 ≤ XP ≤ 7.000 → Ouro
- 7.001 ≤ XP ≤ 8.000 → Platina
- 8.001 ≤ XP ≤ 9.000 → Ascendente
- 9.001 ≤ XP ≤ 10.000 → Imortal
- XP ≥ 10.001 → Radiante

## Como funciona o código

1. O programa inicia um **loop** para cadastrar heróis repetidamente.
2. Para cada herói, solicita:
   - Nome do herói
   - Quantidade de XP
3. Utiliza **estruturas de decisão** (`if`, `elif`, `else`) para determinar o nível do herói.
4. Armazena o herói e seu nível em uma **lista**.
5. Exibe o nível do herói imediatamente.
6. Pergunta se o usuário deseja cadastrar outro herói.
7. Ao encerrar, exibe um **resumo com todos os heróis cadastrados** e seus níveis.

## Como usar

1. Abra o terminal ou prompt de comando.
2. Navegue até a pasta onde está o arquivo `classificador_herois.py`.
3. Execute o comando:

```bash
python classificador_herois.py
```

4. Siga as instruções para cadastrar os heróis.
