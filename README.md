# Aproximação e erros
- Atividade_Aproximação.ipynb consiste em um algoritmo que faz aproximações e truncamentos. Além disso, é feito o cálculo de erro absoluto, erro relativo e erro percentual. Esses erros são aplicados no cálculo de vazão e pressão, são feitos gráficos com a evolução dos erros e é feita uma explicação do por quê de pequenas variações geométricas poderem alterar intensamente o escoamento em um nanocatéter

# Relação entre estabilidade numérica, passo de tempo e ocorrência de overflow
- Estabilidade_Overflow.ipynb apresenta um experimento que envolve o movimento de fluidos entre duas placas paralelas.
  - O experimento é feito para valores com float32 e float64. Os valores com float64 conseguiram chegar em um teto mais alto que o float32, logo, os valores com float32 acabam dando overflow mais rápido que o float64.
  - Na célula seguinte, temos uma tabela mostrando os diferentes valores obtidos.
  - A próxima célula serve para podermos identificar o passo em que ocorre overflow, permitindo que percebamos que o overflow ocorre mais rápido com float32 que com float64. Além disso, fala também se está estável no passo em questão, permitindo assim que descubramos que instabilidade é diferente de overflow, uma vez que houveram resultados que estavam instáveis, mesmo não tendo tido overflow.

# Método da bisseção, de Newton e da Secante
- Métodos_Bisseção_Newton_Secantes.ipynb contém algoritmos para resolver funções usando o método da bisseção, de Newton e das Secantes. As constantes terminadas em 1 correspondem às constantes da função 1, terminadas em 2 estão relacionadas com a função 2 e as terminadas em 3 correspondem às constantes a função 3. "f" seria a função, "df" a derivada da função e "a" e "b" são os limites do intervalo da forma [a,b] e no fim há um código para gerar uma animação das aproximações geradas pelos métodos para podermos comparar com o valor exato
- Os resultados serão guardados em https://www.mathcha.io/editor/qzzeztQ2IQnTm3KqB9sKQY1E8CmmwjLF646G2g

# Gauss - Seidel
- Animação eliminação Gauss Seidel.ipynb contém uma animação que permite observar como ocorre a eliminação de Gauss no espaço e as mudanças feitas na matriz
- Gauss_Seidel.ipynb consiste em um algoritmo capaz de fazer a solução de Gauss de forma iterativa. É possível se alterar o sistema que será resolvido pelo Gauss seidel. O resto do código serve para montar tabelas mostrando os valores das variáveis e um mostrando o erro.
- gauss_seidel.pdf consiste em um pdf contendo a resolução de alguns exercícios que envolvem o uso do Método de Gauss-Seidel

# Interpolação
- Interpolação.ipynb contém informações sobre a interpolação, extrapolação e a técnica de um ponto intermediário
- Erros_Interpolação contém os erros que podem ser gerados pelos dados interpolados
