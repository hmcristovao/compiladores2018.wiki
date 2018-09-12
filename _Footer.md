**TOKENS DE COMANDOS**    
       
    TOKEN [IGNORE_CASE] : {
             <EXIBE: "exibe" > |
             <LEITURA: "le" > | 
             <SE: "se" > |
             <FIMSE: "fim-se" > |
             <ENQUANTO: "enquanto" >   |
             <FIMENQUANTO: "fim-enquanto" >
    }

**TOKENS DE TIPOS**

     TOKEN [IGNORE_CASE] : {
  		<NUMERO: "numero" >  |
  		<PALAVRA: "palavra" >  
     }

**CARACTERES**

     TOKEN : {
   		< #CHAR: ["a"-"z"] | ["A" - "Z"] > | 
   		< AP: "(" > |
   		< FP: ")" > |
		< PV: ";" > |
   		< VIRGULA: "," > |
    	        < STRING: "\"" (~["\""])* "\"" > |
   		< VAR: (< CHAR >)+ (["a" - "z", "A" - "Z" ,"0" - "9", "_"])* > 
     }

**NÚMEROS**

     TOKEN : {
   		< #DIGIT: ["0"-"9"] > |  
   		< NUM: (< DIGIT >)* (".")? (< DIGIT >)+ > 
     }

**OPERADORES**

     TOKEN : {
   		< SOMA: "+" > |
   		< SUB: "-" > |
   		< MUL: "*" > |
   		< DIV: "/" > |
   		< OU: "OR" > |
   		< ATRIB: "<-"  > |
   		< IGUAL: "=" > |
   		< CONCAT: "&" > 
     }