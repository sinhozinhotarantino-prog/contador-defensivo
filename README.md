# Contador em Python com Validação de Dados

Este é um projeto prático de lógica de programação onde o foco principal foi construir um código resiliente, aplicando conceitos de programação defensiva. 

A ideia básica do programa é receber um valor de início, um valor final e um tamanho de passo, para então executar a contagem (seja ela progressiva ou regressiva) de forma automática.

## O grande diferencial do código
Mais do que apenas fazer a contagem matemática funcionar, o objetivo aqui foi blindar o programa contra erros de digitação de quem está usando. A estrutura foi desenhada com os seguintes cuidados:

* **Modularização:** A lógica de cálculo foi separada em funções independentes para a contagem progressiva e regressiva, o que deixa o programa principal muito mais limpo e organizado.
* **Tratamento matemático:** As funções utilizam `abs()` e verificações lógicas simples para evitar que o programa falhe caso o usuário digite um passo negativo no momento errado ou um passo igual a zero. Se o passo for zero, o próprio código ajusta internamente para um passo válido.
* **Validação de entrada estrita:** O sistema conta com um validador de dados construído com um laço `while True` e blocos `try/except`. Se a pessoa tentar digitar letras, palavras ou apertar Enter sem digitar nada, o programa não "crasha". Ele simplesmente barra a entrada e continua exigindo um número inteiro válido até que o dado correto seja inserido.


