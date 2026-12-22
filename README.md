# Sistema de Cadastro em Python

Sistema completo de cadastro de clientes em Python, desenvolvido durante o 2º semestre de ADS no Senac, com salvamento automático em arquivo JSON.

## Funcionalidades

- Cadastrar clientes com nome, idade e cidade
- Listar todos os clientes cadastrados
- Buscar cliente pelo nome
- Excluir cliente pelo número da lista
- Salvamento automático em `clientes.json`, os dados não se perdem ao fechar o programa
- Validação de erros: idade inválida e nome vazio não quebram o sistema

## Tecnologias

- Python 3
- JSON para persistência de dados
- Dicionários e listas
- Funções para organizar o código

## Como executar

1. Abra o arquivo `dia-11-funcoes.ipynb` no Google Colab ou no Jupyter
2. Execute a célula do código
3. Use o menu digitando o número da opção desejada

## Evolução do projeto

Este repositório guarda a construção do sistema dia a dia:

- Dia 2: lista de clientes
- Dia 3: cadastro completo com dicionário
- Dia 4: usuário escolhe a quantidade de clientes
- Dia 5: menu com cadastrar, listar e sair
- Dia 6: buscar cliente corrigido
- Dia 8: salvando em arquivo JSON
- Dia 9: sistema completo em arquivo .py
- Dia 10: validação de erros
- Dia 11: código organizado em funções

## O que aprendi neste projeto

- Dicionários para representar cada cliente
- Listas para guardar vários clientes
- Estruturas de repetição e decisão para o menu
- Leitura e escrita de arquivo JSON com `json.load` e `json.dump`
- Tratamento de erros com `try` e `except`
- Organização do código em funções: cadastrar, listar, buscar e excluir
