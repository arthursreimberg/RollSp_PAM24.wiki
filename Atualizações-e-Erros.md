## Atualizações
<br>

<h3> Adicionando as classes: Questao, Respostas, Score ...<h3>


<p> Classe Questao: <P>

![image](https://github.com/user-attachments/assets/cc3b2065-1928-4461-865b-90f7472d148b)
<br>

<p> Classe Respostas: <p>

![image](https://github.com/user-attachments/assets/358b042b-27c9-4ed8-adbf-8affd9b2cdc4)
<br>

<p> Classe Score <p>

![image](https://github.com/user-attachments/assets/cf736d13-f8ae-4107-af7d-725bfe2016a8)
<br>


***

## Erros

<h3> Métodos dentro das classes <h3>

<p> Ao tentar implementar os métodos dentro da classe, acontece um erro pois os métodos antigos foram feitos com funções/classes que não podem ser utilizadas dentro de uma classe. <p>

**<p> Item 1 <p>**

![image](https://github.com/user-attachments/assets/d001272b-0b0b-416e-88d5-74ab30338b32)

<p> tal elemento possui ligação com uma classe chamada "Quiz", que por sua vez é construída da seguinte forma: <p>

![image](https://github.com/user-attachments/assets/9715670a-4fbc-43f3-b06a-b726ae246d14)


**<p> Item 2 <p>**

![image](https://github.com/user-attachments/assets/1de1b41e-9369-4f42-9319-1e77d3a1482d)

<p> função responsável por recarregar a página, interligada com o estado do arquivo "quiz.dart" <p>


**<p> Item 3 <p>**

![image](https://github.com/user-attachments/assets/65583059-9ca7-46fc-8645-dc0f14d63f71)

<p> Este método foi feito para validar a resposta de cada pergunta. Porém, ela também está responsabilizada por trazer a pergunta e as alternativas das próximas questões, que estão guardadas na lista "Pergunta", tal elemento relacionado com outra classe e consequentemente com o estado do arquivo quiz.dart <p>
<br>

**<p> Qual o problema? <p>**
<p> Com os atritos criados por tais itens, tivemos problemas para implementar estes métodos dentro de suas respectivas classes. <p>