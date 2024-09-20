## Link de demonstração da aplicação
https://github.com/arthursreimberg/RollSp_PAM24/wiki/Demonstração-da-aplicação,-Descrição-das-Telas,-Funcionalidades-e-Recursos

## Main.Dart

Iniciando o código da tela inicial, primeiro importamos todas as dependências da página:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/282927d2-ce47-414f-afcb-e2d27c1570f5)

<br>

Definimos a build da nossa página como stateful:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/2adf3b06-dfdd-424b-bdbf-0b2df3ac6aec)

<br>

Definimos a estrutura básica da página, utilizando o Scaffold, e após isso, utilizamos o "Stack", para que os elementos da página se sobreponham - já definindo a cor do "fundo absoluto" da página:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/f52cbf3d-56d8-4f4f-babd-14f284b24a3b)

<br>

Definimos a cor/capa de fundo da página:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/f3a4ae52-d707-485c-b9b2-27540647ba26)


<br>

Centralizamos um container que encapsula, em um "Row", botões para o Quiz e Acervo:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/3dae6717-6d75-442d-a764-6b81eeae5f40)

<br>

Introduzimos um "TextButton" - dentro de um container - para iniciar um roll (levando à página de quiz:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/6f5edfd5-8bac-4b25-8ceb-03eb8c2b6bdd)

<br>

E, por fim, adicionamos o próximo botão de navegação, desta vez direcionando o usuário ao Acervo:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/3aae1588-88ec-44f3-a90f-9d585389c2c9)

## Quiz.Dart

Iniciamos a tela de quiz importando as dependências necessárias:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/3f574293-dd70-414c-9013-00ca2cb8e7ba)

<br>

Definimos como stateful o método "Quiz":
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/e5f65594-e325-4041-a9f2-a6e50a8698d2)

<br>

São declaradas as variáveis para as perguntas e para as alternativas, declarando a variável do número da questão e a variável da quantidade de acertos:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/def8b210-ff3d-4617-94ed-085965801ff0)

<br>

É declarada uma função que, quando chamada, recarrega a página, mudando de estado e subindo o número da questão atual:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/88c588d4-6b2b-4cac-8991-520883f75029)

<br>

É declarada uma função que atribui o valor das variáveis para o valor correspondente da questão:
Aqui, dependendo da alternativa marcada, a função verificará se a alternativa é uma das corretas, em caso afirmativo, ele soma "+1" ao número de acertos. 
Após isso, é somado o número da questão, para que assim, seja passada para a próxima questão. (frisando que é a função "Recarregar" é chamada antes da troca de questão)
<br>

![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/ecbd9a37-e2e5-4e84-a9c1-69619be62f60)

<br>

Definimos nossa página como stateful:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/890e738d-fda9-4d74-917e-bdc8efa7dd74)

<br>

Definimos a estrutura básica da página - já definindo sua cor de fundo - e utilizamos o "Stack", para que os elementos da página se sobreponham:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/c27ecf16-44ae-487c-82c0-14385c5a1f25)

<br>

Definimos a capa de fundo da página:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/48522810-d152-4387-a9ac-59d4e1447c5c)

<br>

Aqui, definimos o container principal da página, além de já atribuir um "título" à ele:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/b203b63a-fdb3-42bf-b925-ef2b40e2e368)

<br>

Nestas linhas de código, definimos a caixa de texto da qual o texto introdutório da questão é armazenado com uma função de rolagem vertical:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/5a5351fe-9324-4d47-8673-757e6bc7342a)

<br>

Aqui, definimos o container que armazenará as perguntas:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/cd2c5c07-6468-4feb-b2db-b337988b9b97)

<br>

Aqui, definimos um container que armazenará todas as respostas possíveis da questão:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/3b48b7f8-cfb0-45be-a35c-f2ca978cad95)

<br>

E então, as possíveis respostas em si:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/24d524c3-a645-4c31-a40c-ca7e3e7fcba9)
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/330bc140-0df0-4e21-89cc-15dd212afe94)
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/445d6e89-4572-46e8-975f-6c62e664a8b8)

<br>

Por fim, é incrementado um container que encapsula um botão que verifica se há mais questões, em caso positivo, ele passa para a próxima questão, em caso negativo, ele passa para a página de resultado:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/1086cd1a-be19-4bcc-bc58-f985d38743a2)

## Result.Dart

Inicialmente, importamos todas as dependências necessárias:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/dfe1f879-85e2-42bb-a5ad-4641338d01c4)

<br>

Após, definimos as variáveis necessárias para a página:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/9b2a45e8-0f44-49d0-93bf-5235092b6a97)

<br>

Definimos a página como Stateful:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/35ffafe9-e66e-4b7d-9c1c-cf2c6026c047)

<br>

Definimos a estrutura básica da página - já definindo sua cor de fundo - e utilizamos o "Stack", para que os elementos da página se sobreponham:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/1004fe0a-f2e6-4479-8f88-f9b5c60f2052)

<br>

Aplicamos um container com a capa de fundo da página:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/0e4bab84-7b5b-412f-b27a-821fad07febf)

<br>

Definimos o container principal da página que alinhará seus elementos por uma coluna:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/8af0cfb1-6bec-4033-b4be-50d3a4e7552d)

<br>

É definido então um elemento de texto centralizado para o container:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/eeceeab2-f376-4e47-be25-38101819edd5)

<br>

É inserido um container com o resultado de acertos comparado ao número total de questões do quiz:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/f2d64d3b-b601-4354-b461-88d7b6aad4f1)

<br>

É inserido três elementos a tela - Sendo roll, o nome do quiz feito; Acertos, a quantidade de acertos e Erros, a quantidade de erros realizados:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/d2077adb-48a7-49f3-b9c3-f749dc2c6cfe)

<br>

É implementado um botão para que seja iniciado um novo Roll:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/fc29f1ed-5f8d-4eeb-9fd6-93e6a77cc2ff)

<br>

É implementado um botão para que seja feito um redirecionamento para o Menu:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/66b742d7-a959-4ac6-bd6a-e84817e55460)

<br>

E por fim, é implementado um botão para que seja feito um redirecionamento para o Acervo:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/8f41c940-c49a-4830-86b4-15b9bd367c00)

## Acervo.Dart

Inicialmente, importamos todas as dependências necessárias:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/03c18953-8968-46af-bb14-5a930a2b5778)

<br>

Definimos nossa página como Stateful:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/12739d08-f58a-442d-bed0-0a3b9961dd93)

<br>

Definimos a estrutura básica da página - já definindo sua cor de fundo - e utilizamos o "Stack", para que os elementos do corpo da página se sobreponham:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/d079a067-4bd5-4631-834f-5e68af9d93bd)

<br>

Em seguida, é definido o fundo da página:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/ef356927-11d1-4b94-a7fe-a4209fe2696c)

<br>

É incrementado o container principal da página, que por sua vez, possui um elemento de coluna "rolável":
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/cc2b498a-b37d-4005-883f-bf1d250acc6d)

<br>

Então, é definido o "corpo" do container que guardará o primeiro item do acervo:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/25e0e963-4679-460e-b5e3-c9bde86ced10)

<br>

Após, é implementado os elementos do corpo do container - Com um botão para que seja feito o redirecionamento para o quiz, assim este, podendo ser refeito pelo usuário:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/ba74b6bc-4ba5-46e2-b3f5-6e53cfde8802)

<br>
<b>Como o mesmo processo é repetido em sequência por três vezes consecutivas - e seu código é extenso - se torna desnecessário a repetição das imagens e explicações, todavia, que fique de ressalva que os títulos e caminhos dos elementos são trocados! </b>

<br>
<br>

Após isso, por fim, é adicionado um botão de retorno ao menu:
<br>
![image](https://github.com/Gilson-Gomes-Da-Silva/RollSP/assets/131817001/7c4ff206-8b4e-4bc1-bf28-098bdfea2cc4)