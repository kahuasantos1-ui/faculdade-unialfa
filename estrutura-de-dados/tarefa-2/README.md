# Tarefa-2-de-Estrutura-de-dados

## 1- O que representa o problema da Torre de Hanói?

R: **A Torre de Hanói representa um problema matemático e lógico de movimentação de discos entre hastes, seguindo regras específicas.**

---

## 2- Quem foi o criador da Torre de Hanói e em que ano ela foi proposta?

R: **Foi criada pelo matemático francês Édouard Lucas, em 1883.**

---

## 3- Quais são as três regras fundamentais do jogo da Torre de Hanói?

R: **As 3 regras fundamentais são:**

**Só pode mover um disco por vez.
Um disco maior nunca pode ficar sobre um menor.
Cada movimento deve ser feito de uma haste para outra**

---

## 4- Qual é o objetivo principal do algoritmo da Torre de Hanói?

R: **O objetivo principal é mover todos os discos da haste de origem para a haste de destino, usando a haste auxiliar, sem quebrar as regras.**

---

## 5- Qual é a fórmula que calcula o número mínimo de movimentos necessários para resolver o problema com n discos?

R: **A fórmula do número mínimo de movimentos é:
2ⁿ - 1**

---

## 6- Quantos movimentos são necessários para resolver o problema com 3 discos?

**R: Com 3 discos, são necessários:
2³ - 1 = 7 movimentos**

---

## 7- Qual o tempo de complexidade do algoritmo da Torre de Hanói?

R: **O tempo de complexidade do algoritmo é:
O(2ⁿ)**

---

## 8- Por que o problema da Torre de Hanói é considerado um exemplo clássico de **recursão**?

R: **Porque o problema é resolvido dividindo-o em subproblemas menores iguais ao original, até chegar a um caso simples. Isso é a base da recursão.**

---

## 9- O que significa “caso base” em um algoritmo recursivo, e qual é o caso base na Torre de Hanói?

R: **Caso base é a condição que encerra a recursão, evitando chamadas infinitas.
Na Torre de Hanói, o caso base é:
quando n == 1**

---

## 10- O que acontece com o número de movimentos totais quando se adiciona mais um disco ao problema?

R: **Ao adicionar mais um disco, o número total de movimentos dobra e soma 1.**

---

## 11- Qual é o papel dos parâmetros origem, destino e auxiliar no método moverDiscos()?

R: **Esses parâmetros indicam:
origem: haste de onde os discos saem
destino: haste para onde os discos vão
auxiliar: haste usada temporariamente no processo**

---

## 12- O que acontece se o caso base if (n == 1) for removido do código?

R: **Se o caso base for removido, o método entrará em recursão infinita, causando erro de execução, como stack overflow.**

---

## 13- No trecho abaixo, o que significa a linha moverDiscos(n - 1, origem, auxiliar, destino);?

#### moverDiscos(n - 1, origem, auxiliar, destino);
System.out.println("Mover disco " + n + " de " + origem + " para " + destino);
moverDiscos(n - 1, auxiliar, destino, origem);

R: **A linha
moverDiscos(n - 1, origem, auxiliar, destino);
significa: mover os n-1 discos do topo da haste de origem para a haste auxiliar, usando a haste destino como apoio.**

---

## 14- Por que o algoritmo chama o próprio método dentro dele (recursão)?

R: **Porque esse é o jeito de quebrar o problema em partes menores. O algoritmo chama ele mesmo para resolver a mesma tarefa com menos discos.**

---

## 15- O que a função System.out.println() exibe em cada iteração da função recursiva?

R: **O System.out.println() exibe cada movimento realizado, mostrando qual disco foi movido e de qual haste para qual haste.**

---

## 16- Como o número de chamadas recursivas está relacionado ao número de discos (n)?

R: **O número de chamadas recursivas cresce exponencialmente com a quantidade de discos. Quanto maior o n, muito maior será o número de chamadas.**

---

## 17- O que aconteceria se os parâmetros destino e auxiliar fossem trocados na primeira chamada recursiva?

R: **Se destino e auxiliar forem trocados na primeira chamada recursiva, a lógica da solução será alterada e o algoritmo pode não resolver corretamente o problema.**

---

## 18- Qual é o tipo de dado utilizado para representar as hastes (A, B, C) no código?

R: **O tipo de dado usado para representar as hastes (A, B, C) normalmente é:
char ou String
dependendo de como o código foi escrito.**

---

## 19- No programa com contador de movimentos, qual é a finalidade da variável contador?

R: **A variável contador serve para contar a quantidade de movimentos realizados pelo programa.**

---

## **20- Se n = 4, quantos movimentos o programa imprimirá no total?**

R: **Se n = 4, o total de movimentos será:
2⁴ - 1 = 15 movimentos**
