
# Persistência de Dados

## 1. Introdução

O PlanoBase utiliza um sistema de persistência de dados baseado em ficheiros JSON (JavaScript Object Notation).

Este sistema permite guardar as informações introduzidas pelo estudante, garantindo que os registos continuam disponíveis após o encerramento da aplicação.

A utilização de JSON foi escolhida pela simplicidade do formato e pela facilidade de integração com Python.

## 2. Organização da Persistência

A persistência de dados está centralizada no módulo `dados.py`.

Este módulo é responsável por:

- Carregar os dados existentes.
- Inicializar a estrutura de dados.
- Guardar as alterações.
- Tratar erros de leitura e escrita.

O ficheiro utilizado para o armazenamento é:

`planobase_dados.json`

Este ficheiro encontra-se na pasta principal da aplicação.

## 3. Estrutura dos Dados

Os dados são organizados através de um dicionário Python, posteriormente convertido para JSON.

A estrutura principal contém quatro elementos:

| Elemento | Descrição |
|---|---|
| `utilizador` | Informações do perfil do estudante |
| `disciplinas` | Lista das disciplinas e respetivos tópicos |
| `tarefas` | Lista das tarefas académicas |
| `sessoes` | Lista das sessões de estudo |

Quando a aplicação é executada pela primeira vez, a estrutura inicial é equivalente a:

    {
        "utilizador": null,
        "disciplinas": [],
        "tarefas": [],
        "sessoes": []
    }

O valor `null` representa a ausência de um perfil registado.

As listas vazias indicam que ainda não existem disciplinas, tarefas ou sessões guardadas.

## 4. Carregamento dos Dados

Quando o PlanoBase é iniciado, o programa utiliza a função `carregar_dados()`.

O processo funciona da seguinte forma:

1. O programa verifica se existe o ficheiro `planobase_dados.json`.
2. Se o ficheiro não existir, é criada uma estrutura inicial em memória.
3. Se o ficheiro existir, o seu conteúdo é lido.
4. Os dados JSON são convertidos para um dicionário Python.
5. O programa verifica se a estrutura principal é válida.
6. Os dados são disponibilizados aos restantes módulos.

Esta operação permite recuperar as informações registadas anteriormente.

## 5. Gravação dos Dados

A gravação é realizada através da função `guardar_dados()`.

O processo consiste em:

1. Receber a estrutura de dados atualizada.
2. Converter os dados Python para JSON.
3. Escrever as informações no ficheiro.
4. Confirmar a conclusão da operação ou apresentar uma mensagem de erro.

A gravação utiliza codificação UTF-8, permitindo armazenar corretamente caracteres acentuados.

O formato JSON é apresentado com indentação para facilitar a leitura.

## 6. Exemplo de Dados

O exemplo seguinte é ilustrativo e demonstra como as informações podem ser organizadas:

    {
        "utilizador": {
            "nome": "Ana",
            "curso": "Sistemas e Tecnologias de Informação"
        },
        "disciplinas": [
            {
                "id": 1,
                "nome": "Base de Dados",
                "docente": "Professor Exemplo",
                "ects": 6,
                "topicos": [
                    {
                        "id": 1,
                        "nome": "Modelo Relacional",
                        "concluido": false
                    }
                ]
            }
        ],
        "tarefas": [],
        "sessoes": []
    }

Neste exemplo, existe um estudante com uma disciplina e um tópico ainda não concluído.

Os campos `tarefas` e `sessoes` encontram-se vazios, mas podem receber registos durante a utilização.

## 7. Relações entre os Dados

As disciplinas podem estar associadas a diferentes tarefas e sessões de estudo.

Estas associações são realizadas através de identificadores.

Por exemplo, uma tarefa pode conter o identificador da disciplina à qual pertence.

Desta forma, o programa consegue relacionar os registos sem repetir todas as informações da disciplina.

A aplicação também inclui verificações para evitar a eliminação de disciplinas que ainda possuem registos dependentes.

## 8. Tratamento de Erros

O módulo de persistência inclui mecanismos para lidar com problemas durante a leitura e gravação.

Entre as situações consideradas encontram-se:

- Ficheiro JSON inexistente.
- Conteúdo JSON inválido.
- Estrutura de dados incorreta.
- Erros de acesso ao ficheiro.
- Falhas durante a gravação.

Quando é identificado um erro, o programa apresenta uma mensagem adequada.

## 9. Proteção dos Dados Locais

O ficheiro `planobase_dados.json` está incluído no `.gitignore`.

Isto permite que cada utilizador mantenha os seus próprios registos localmente, sem os enviar para o repositório GitHub.

Também são ignorados ficheiros temporários do Python, como os existentes na pasta `__pycache__`.

## 10. Vantagens e Limitações

### Vantagens

- Simplicidade de implementação.
- Facilidade de leitura.
- Compatibilidade com Python.
- Ausência de dependências externas.
- Adequado a uma aplicação académica de pequena dimensão.

### Limitações

- Não permite acesso simultâneo seguro por vários utilizadores.
- Não possui mecanismos avançados de pesquisa.
- Não substitui uma base de dados em aplicações de maior dimensão.
- Pode exigir mecanismos adicionais de cópia de segurança e recuperação.

## 11. Possíveis Melhorias

Em versões futuras, o sistema de persistência poderá ser melhorado através de:

- Utilização de uma base de dados SQLite.
- Criação de cópias de segurança automáticas.
- Exportação e importação de dados.
- Validação mais detalhada da estrutura JSON.

## 12. Conclusão

A persistência de dados é uma componente essencial do PlanoBase, permitindo que as informações do estudante sejam mantidas entre diferentes execuções.

A utilização de JSON oferece uma solução simples e adequada aos objetivos desta versão do projeto.
