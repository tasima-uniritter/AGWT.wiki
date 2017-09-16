> Welcome to the AGWT wiki!

-> http://dontpad.com/john-eventos-user-stories

John Eventos
===========

##  **US #1 - Criar evento**
##
#### Como gestor de eventos
#### Quero ter a possibilidade de criar eventos
#### Para que meus clientes tenham conhecimento de eventos e suas datas
##
**# **Critério 1****
* Dado que quero criar um evento
* Quando  carregar o formulário
* Então deve apresentar os seguintes campos: Nome e Data do evento

**# **Critério 2****
* Dado que quero criar um evento
* Quando salvar o evento
* Então os campos abaixo devem ser obrigatórios: Nome e Data do evento

**# **Critério 3****
* Dado que quero criar um evento
* Quando informar um nome maior que 150 caracteres e salvar
* Então não deve permitir salvar e informar a mensagem: "O nome permite no máximo 150 caracteres"

**# **Critério 4****
* Dado que quero criar um evento
* Quando informar uma data inferior ao do dia atual e salvar
* Então não deve permitir salvar e informar a mensagem:  "A data do evento deve ser igual ou maior que a de hoje"

## US #2 - Ingressos
##
#### Como gestor de eventos
#### Quero ter inúmeros tipos de ingresso
#### Para que eu possa atingir vários níveis de público
##
**# **Critério 1****
* Dado que quero disponibilizar um ingresso VIP
* Quando informar o valor
* Então o mesmo deve ser 1000

**# **Critério 2****
* Dado que quero disponibilizar um ingresso BACKSTAGE
* Quando informar o valor
* Então o mesmo deve ser 800

**# **Critério 3****
* Dado que quero disponibilizar um ingresso PLATEIA VIP
* Quando informar o valor
* Então o mesmo deve ser 500

**# **Critério 4****
* Dado que quero disponibilizar um ingresso PLATEIA
* Quando informar o valor
* Então o mesmo deve ser 300

## US #3 - Disponibilizar Ingressos
##
#### Como gestor de eventos 
#### Quero para cada evento disponibilizar variados tipos de ingressos com período de vendas 
#### Para que eu possa atingir vários níveis de público
##
**# **Critério 1****
* Dado que pretendo disponibilizar venda online
* Quando cadastrar o evento
* Então quero definir um período de venda

**# **Critério 2****
* Dado que quero criar um evento
* Quando informar data de início de venda posterior a data fim de venda do evento
* Então sistema não deve permitir salvar e informa a mensagem:  "A data de início de venda deve ser inferior a data de fim"

**# **Critério 3****
* Dado que quero vincular os tipos de ingressos existentes ao evento
* Quando cadastrar o evento
* Então quero definir quais tipos de ingressos estarão disponíveis

**# **Critério 4****
* Dado que quero criar um evento com ingressos
* Quando salvar e ocorrer ingressos duplicados
* Então sistema não deve permitir salvar

## US #4 - Disponibilizar Descontos
##
#### Como gestor de eventos 
#### Quero disponibilizar descontos em ingressos conforme a lei e também para o meu programa de associados 
#### Para que eu possa atender a lei e dar vantagens para meus associados
##

**# **Critério 1****
* Dado que sou estudante
* Quando for calcular valor do ingresso
* Então deverá dar 50% de desconto

**# **Critério 2****
* Dado que sou idoso
* Quando for calcular valor do ingresso
* Então deverá dar 50% de desconto

**# **Critério 3****
* Dado que sou membro gold
* Quando for calcular valor do ingresso
* Então deverá dar 75% de desconto

**# **Critério 4****
* Dado que sou membro silver
* Quando for calcular valor do ingresso
* Então deverá dar 60% de desconto

**# **Critério 5****
* Dado que sou público geral
* Quando for calcular valor do ingresso
* Então não deverá dar nenhum tipo de desconto

