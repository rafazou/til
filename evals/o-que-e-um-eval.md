# O que é um "eval"

Num teste comum eu comparo o que o sistema devolveu com o que eu esperava. Com IA isso quase nunca funciona, porque a mesma pergunta pode ter várias respostas certas.

Um eval contorna isso em quatro passos:

1. Monto um conjunto de casos: a entrada e o critério de uma resposta boa.
2. Rodo o modelo em todos os casos.
3. Dou nota a cada resposta, com uma regra fixa (contém tal palavra? é um JSON válido?) ou com outro modelo julgando, o chamado "LLM-as-judge".
4. Comparo a taxa de acerto a cada mudança de prompt ou de modelo. Se ela cai, é regressão.

Para quem vem de QA, os passos são conhecidos: casos de teste, critério de aceite e teste de regressão, com uma taxa de acerto no lugar do "passou/falhou".

Para começar:

- [Promptfoo](https://www.promptfoo.dev/): linha de comando, roda no GitHub Actions.
- [DeepEval](https://github.com/confident-ai/deepeval): em Python, no estilo do pytest.
