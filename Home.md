Este é o exemplo de código em python para exibir uma mensagem na tela:

print("Olá Mundo")

No sistema operacional Windows o interpretador Python deverá ser instalado para que possa ser utilizado, nos sistemas operacionais derivados de Linux na sua maioria já vem com o interpretador Python instalado por padrão, no macOS também. Para saber se o interpretador Python está instalado e qual sua versão utilize o comando a seguir:

python --version 

Caso não tenha o interpretador Python instalado, faça a instalação, é um pré-requisito para poder construir programas e scripts em Python.

Para entrar no prompt de comando do windows devo digitar cmd na barra de pesquisa do windows:

cmd

Para entrar no prompt do python digitar python:

python

Para sair do prompt do python digitar:

exit()

Identação no python(TAB) significa um bloco de código, em outras linguagens de programação usa-se {} em python usa-se a identação(TAB)

Para entrar no prompt de comando do windows devo digitar cmd na barra de pesquisa do windows:

cmd

Para entrar no prompt do python digite python:

python

Para sair do prompt do python digite:

exit()

Para mostrar um bloco de codigo o python utliza a identaçao em outas linguagens eles utilizam {} ja no python utilizasse o TAB ex: if 5>2: print("cinco é maior que cinco")

EXERCICIOS

2.1 - Faça um programa que receba a como entrada dois números inteiros e faça a multiplicação entre esses dois números 
Resposta:https://github.com/xxBrunisxx/cadernodabrubs/blob/main/madona/multiplicacao.py

2.2 - Faça um programa que pergunte ao usuario sua idade, o programa responde se ele é de maior ou menor de idade
Resposta:https://github.com/xxBrunisxx/cadernodabrubs/blob/main/madona/multiplicacao.py

3 - Game RENPY
Questões:

3.1 - O que é RENPY?

R:Resumindo, Ren'Py é um engine (motor de ferramentas para a criação de jogos) para a criação de Visual Novels baseado em Python. Ele permite que você use imagens, músicas e palavras para contar sua história. Contando com um dos melhores e mais personalizáveis sistemas de criação existentes, ele é a ferramenta perfeita para dar asas à sua imaginação.

3.2 - Como Fazemos para instalar e criar um novo jogo no RENPY?

R:É necessário baixar o site do RENPY (https://www.renpy.org/latest.html), escolher a versão na qual você quer, extrair em uma pasta do seu computador, de preferência no seu disco principal. Porém podem instalar ele em qualquer disco no seu computador.
Logo apos, abra o seu app. 

**Já no renpy:**
 
Projects: Aqui se encontra os projetos existentes. Para criar um novo, clique em "Create New Project".
Launch Project - Executar o projeto (jogar)
Edit File- Aqui se encontra os arquivos da sua VN: Script.rpy, Options.rpy e Screens.rpy. Clicando em qualquer um deles, uma interface de edição de texto irá se abrir.
Open Directory - Contém as pastas do seu jogo. Em "game" é onde você colocará todas as imagens e sons.
Check Script (Lint) - Checar o código-fonte do jogo em busca de erros, validar.
Change Theme - Altera a interface da Visual Novel.
Delete Persistent - Tarefa de manutenção - remoção de arquivos persistentes do projeto.
Build Distributions - Cria um arquivo compactado com tudo o que se encontra dentro da pasta de projeto.
Preferences - Abre a tela de opções do Ren'Py, aqui você pode mudar o idioma, a pasta onde se encontra o projeto e o mais importante, decidir o editor de textos.
Além disso baixamos o vs.code para executar as name tags.

3.3 - Qual o comando para criar um novo personagem?

R:utilizamos a name tag "define e = Character("Eileen")"

3.4 - Como exibir a fala do personagem?

R: É preciso anunciar qual personagem vai falar usando a letra definida

 label start:

     f "olá eu sou o Fulano. Qual seu nome?"

     c "Meu nome é Ciclano, prazer em conhece-lo Fulano"

     "Eu sou o narrador, a fala é dita diretamente sem especificar o personagem"

4 - Menu interativo RENPY

4.1 - Descreva como Criar um menu interativo na Engine RENPY, mostre um exemplo de código:

R:Para se criar um menu é necessário copiar um codigo que fica disponivel dentro do proprio site do REN'PY.
Logo em seguida inserimos o codigo dentro do vs.code logo abaixo da ultima fala dos personagens com "#aqui começa o menu" no inicio
(Esse exemplo de codigo é utilizado e modificado de acordo com sua historia)

s "Sure, but what's a \"visual novel?\""

menu:

    "It's a videogame.":
        jump game

    "It's an interactive book.":
        jump book

label game:

    m "It's a kind of videogame you can play on your computer or a console."

    jump marry

label book:

    m "It's like an interactive book that you can read on a computer or a console."

    jump marry

label marry:

    "And so, we become a visual novel creating duo."

JOGO REN'PY
LINK:https://xxbrunisxx.github.io/gamexuxapy/

FLUXOGRAMA
LINK:https://drive.google.com/file/d/1LwE2Rl7C9FoV58QL7Bb2YlMy7_Na7zWI/view?usp=sharing


5 - Exercícios Python

5.1 - Faça um programa que pergunte o nome do usuário e responda o usuário com: Seja bem vindo[nome do usuário]. R:nome=input ("Qual seu nome?") print ('Seja bem vindo/a, ' + nome)

5.2 - Faça um Programa que peça a temperatura em graus Fahrenheit, transforme e mostre a temperatura em graus Celsius.

C = 5 * ((F-32) / 9). f=input ("Qual a temperatura em °F?") x=float(f) print(x) c= 5 * ((f-32) / 9) print (c)

5.3 - Faça um programa que peça para o usuário digite uma letra e verifique se a letra é vogal ou consoante

letrinha= input ("digite uma letra:\n")
print ("voce digitou", letrinha)
if letrinha== "a":
        print("voce digitou uma vogal")
elif letrinha== "e" :
        print("voce digitou uma vogal")
elif letrinha== "i" :
        print("voce digitou uma vogal")
else:
        print ("voce digitou uma consoante")
  