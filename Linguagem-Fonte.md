# ESPECIFICAÇÃO DA LINGUAGEM FONTE

Para que o trabalho de construção da primeira versão do compilador consiga explorar uma boa variedade de situações interessantes e cumpra os objetivos da disciplina, a linguagem fonte deverá possuir os seguintes elementos:

1.  Tipos de variáveis: Serão dois tipos, um para armazenar strings (palavra) e outro para números reais (numero).
2.  Comando de atribuição de expressões para variáveis: Será utilizado o símbolo <- para atribuições (exemplo: a<-1).
3.  Comando de exibição de dados: Para a exibição será utilizado o comando EXIBE (exemplo: exibe a). 
4.  Comando de leitura de dados: Para a leitura será utilizado o comando LE (exemplo: le a).
5.  Expressões no formato infixo, com parênteses balanceados, e operadores: Serão aceitos multiplicativos (* e /), aditivos (+ e -), relacional (=), lógico (disjunção = ou), e concatenação de strings (&). Os operadores aritméticos, relacionais e lógicos podem ser misturados na mesma expressão usando o LIKE C (zero para falso e qualquer valor diferente de zero para verdadeiro).
6.  Haverá curto circuito na utilização da disjunção ou.
7.  Comando condicional: Será admitida a expressão SE, com seu fim sinalizado por FIM-SE (exemplo: se (a=5)     fim-se)
8.  Comando de repetição: Será admitida a expressão ENQUANTO, com seu fim sinalizado por FIM-ENQUANTO (exemplo: enquanto(a=5)     fim-enquanto)1
9.  Outras especificações da linguagem:
* A linguagem não é case-sensitive, sendo assim, aceita expressões em maiúsculo e minúsculo;
* Todas as variáveis deverão começar com letras (exemplo: nome);
* As strings serão delimitadas com aspas (exemplo: “compiladores”);
* As variáveis poderão ser declaradas em qualquer local do código;
* A linha/comando será sempre finalizada por ponto e vírgula (exemplo: a<-1;).

## EXEMPLOS

### Exemplo 1:
Código:  
**exibe** "Ola Mundo!";

Tela:  
Ola Mundo!

### Exemplo 2:
Código:  
**exibe** 2;

Tela:  
2

### Exemplo 3:
Código:  
**exibe** 2+3;

Tela:  
5

### Exemplo 4:
Código:  
**numero** a<-2;  
**exibe** a+3;

Tela:  
5

### Exemplo 5:
Código:  
**numero** a<- -1--2+-3++4-+5;  
**exibe** a;

Tela:  
-3

### Exemplo 6:
Código:  
**numero** a<- (2 + 3) * 4;  
**exibe** a;

Tela:  
20

### Exemplo 7:
Código:  
**numero** y <- 0;  
**numero** x <- 1;  
**numero** a <- x + y * 2;  
**exibe** a;  

Tela:  
1

### Exemplo 8:
Código:  
**numero** y <- 2;  
**numero** x <- 1;  
**numero** z <- 5;   
**numero** a <- (x + 0) * y * 1 + z/1;  
**exibe** a;  

Tela:  
7

### Exemplo 9:
Código:  
**numero** a;  
**le** a;
