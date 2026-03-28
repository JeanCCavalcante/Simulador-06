# Simulador-06

POO - Simulador - Nível 06 

Modelagem de Objetos e Design Orientado a Objetos 

1. Identificação de atributos e métodos:
 Pergunta: Quais são os atributos e quais são os métodos da classe?

R: Atributos são: health, velocity, direction
     Métodos são: move() e jump()  


2. Múltipla escolha – conceito de classe:
 Pergunta: O que é uma classe em programação orientada a objetos?  

R: B) Um modelo que define atributos e comportamentos 


3. Análise de acesso:
Pergunta: Qual será o valor de e2.health?   

R: O valor de e2.health será 100. 

Explicação: O valor do atributo e2.health permanecerá igual a 100, pois e1 e e2 representam instâncias distintas da classe Enemy. Portanto, a modificação de estado restringe-se àquele objeto específico, não impactando as demais instâncias do sistema.


4. Análise de acesso: 
Pergunta: Qual será o valor de e._health? 

R: O valor de e_health será 50.

Explicação: A propriedade e. health assumirá o valor 50 em virtude da manipulação direta de sua referência. Apesar de ser configurado como um membro privado, a alteração de seu valor permanece possível, o que caracteriza uma quebra no encapsulamento da classe.


5. Associação de conceito: 
Pergunta: Por que boss consegue chamar display()? 

R: O acesso ao método display ( ) pela instância boss ocorre por meio da herança. Uma vez que BossEnemy estende Enemy, estabelece-se uma relação em que a subclasse herda automaticamente os membros (atributos e métodos) da classe pai. Assim, o método display ( ) fica disponível para uso imediato, promovendo o reúso de código. 


6. Associação de conceito:
Pergunta: O que será exibido ao executare.move()?  

R: Será exibido o Pulando


7. Verdadeiro ou Falso:

(V) Métodos podem alterar atributos 
(F) Métodos não podem receber parâmetros 
(V) Métodos representam comportamentos


8. Diferença entre objetos:
Pergunta: e1 e e2 são o mesmo objeto?    

R: e1 e e2 não são o mesmo objeto. 

Explicação: Não, e1 e e2 representam instâncias independentes. Apesar de serem originários da mesma classe (Enemy), a operação .new( ) realiza alocações de memória separadas para cada chamada. Consequentemente, cada variável atua como uma referência para um endereço de memória exclusivo, assegurando o princípio da identidade do objeto e garantindo que a mutação de estado de uma instância não interfira na outra.



