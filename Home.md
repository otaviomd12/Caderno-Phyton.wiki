# Caderno Python

Este e o exemplo de codigo python:

print("vs")

Para entrar no front de comando do Windows "CMD" na barra de pesquisa de apps

"Python--version" para consultar a versão do python

"exit()" para sair do front comando

Identação no python(TAB) significa um bloco de código, em outras linguagens de programação usa-se {} em python usa-se a identação(TAB)
str() (palavra ou frase) int() (inteiro) float() (real)

# DIa 25/04

comando para somar numeros:
1. `num1=input("digite um numero:")
1. num2=input("digite outro numero:")
1. x=float(num1)
1. y=float(num2)
1. resultado=x+y
1. print(resultado)`


Comando para multiplicar numeros:
1. `num1=input("digite um numero:")
1. num2=input("digite outro numero:")
1. x=int(num1)
1. y=int(num2)
1. resultado=x*y
1. print(resultado)'

Comando para responde se e ou nao maior de idade:
`1. print("Qual a sua idade?")
1. idade=input()
1. x=int(idade)
1. if x>=18:
1.     print("Voce e maior de idade ")
1. if x<18:
1.     print("voce e menor de idade")`

# Dia 27/04

3 - Game RENPY
Questões:

3.1 - O que é RENPY?

R:Um software parta jogar e programar jogos novela visual

3.2 - Como Fazemos para instalar e criar um novo jogo no RENPY?

R: : Acessamos o site oficial do renpy, realizamos o download, em seguida, descompactamos a pasta zip do jogo, e instalamos, , descompactada e mandamos a pasta game para um pasta vazia em seguida, entramos na pasta renpy.exe e passamos pelas configurações iniciais, clicamos em criar novo projeto e seguimos os passos que é pedido um dos passos é selecionar uma pasta ( no caso a que criamos e jogamos a pasta game dentro), abrimos a pasta criada no vs code estúdio, lá é possível fazer as mudanças e os acréscimos no game.

3.3 - Qual o comando para criar um novo personagem?

R: usamos o comando "show" e o nome que esta intitulado sua imagem png salva. E para atribuir o nome usamos o comando "define" para definir uma nova caixa de fala e atribuimos uma letra "e" para indentificar o personagem e depois atribuimos "Character("Nome")"  para atribuir um nome ao personagem

3.4 - Como exibir a fala do personagem?

R: usamos a caracteristicas unica que atribuimos ao comando "define" no caso o "e"  abrimos aspas e escrevemos a fala em seguida fechamos aspas

# 4 - Menu interativo RENPY
4.1 - Descreva como Criar um menu interativo na Engine RENPY, mostre um exemplo de código:

R:` s "Sure, but what's a \"visual novel?\""`

`menu:`

    `"It's a videogame.":`
        `jump choco1`

    `"It's an interactive book.":`
        `jump choco2`

`label choco1:`

    `m "It's a kind of videogame you can play on your computer or a console."`

    `jump marry`

`label choco2:`

    `m "It's like an interactive book that you can read on a computer or a console."`

    `jump marry`

`label marry:`

    `"And so, we become a visual novel creating duo."`

# Dia 08/05
Codigo Python: Seja bem Vindo
`nome = input("Insira seu Nome:")
print("Seja Bem Vindo : " + nome)`

Codigo Fahrenheit em Celsius:
`1.f=input("Qual a temperatura em graus Fahrenheit? ")

x=float(f)

print(x)

c = 5 * ((x-32) / 9)

print(c) `

# DIA 09/06

Comando para indentificar consoantes e vogais:
`1. letrinha=input("Digite uma letra:\n")
1. if letrinha=="a":
1.     print("Voce digitou uma vogal")
1. elif letrinha=="e":
1.     print("Voce digitou uma vogal")
1. elif letrinha=="o":
1.     print("Voce digitou uma vogal")
1. elif letrinha=="u":
1.     print("Voce digitou uma vogal")
1. else:
1.     print("Voce digitou uma consoante")`

Codigo 2:
`1. letra=input("Digite uma letra: \n")
1. vogais=["a","e","i","o","u"]
1. if letra in vogais:
1.     print("A letra ",letra,"E uma vogal")
1. else:
1.     print("A letra", letra,"E uma consoante")`
R:https://github.com/otaviomd12/Caderno-Phyton

