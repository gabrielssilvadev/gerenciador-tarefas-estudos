# Gerenciador de Tarefas de Estudos

Aplicativo desktop para organizar tarefas de estudo por disciplina, prazo e prioridade.

## Por que este projeto

Estudantes lidam com prazos de várias disciplinas ao mesmo tempo. Este projeto centraliza as tarefas em um só lugar, com filtros e visão da semana, usando apenas a biblioteca padrão do Python.

## Funcionalidades planejadas (MVP)

- Cadastro de disciplinas
- Cadastro de tarefas com prazo, prioridade e status
- Filtros por status e por disciplina
- Visão das tarefas dos próximos 7 dias
- Destaque para tarefas vencidas

## Tecnologias

- Python 3
- SQLite (banco local)
- Tkinter (interface desktop)

## Estrutura atual

```text
gerenciador-tarefas-estudos/
├── README.md
├── .gitignore
├── schema.sql
├── src/
└── dados/
```

## Status

Em desenvolvimento — primeiro projeto de portfólio.

O repositório foi criado com a estrutura inicial e o `schema.sql` do banco. As próximas etapas são criar as tabelas no SQLite, conectar o Python ao banco e construir a primeira tela com Tkinter.

## Roteiro de evolução

1. Criar as tabelas `disciplinas` e `tarefas` no SQLite
2. Implementar a camada de acesso ao banco em Python
3. Construir a interface desktop com Tkinter
4. Adicionar filtros, visão da semana e validações
5. Escrever testes básicos e registrar prints da evolução
