
# Arquitetura da Aplicação

## 1. Visão Geral

O PlanoBase foi desenvolvido em Python, utilizando uma arquitetura modular para organizar as diferentes funcionalidades da aplicação.

O programa funciona através de uma interface de consola, permitindo ao utilizador interagir com menus e introduzir informações através do teclado.

A aplicação está dividida em módulos, cada um responsável por uma área específica do sistema.

Esta organização facilita a leitura do código, a manutenção e o desenvolvimento de novas funcionalidades.

## 2. Estrutura do Projeto

A estrutura principal do projeto é a seguinte:

    PlanoBase/
    |
    |-- main.py
    |-- dados.py
    |-- utilizadores.py
    |-- disciplinas.py
    |-- tarefas.py
    |-- sessoes.py
    |-- README.md
    |-- .gitignore

Durante a execução, a aplicação utiliza também o ficheiro `planobase_dados.json`, responsável pelo armazenamento local das informações.

## 3. Organização dos Módulos

### 3.1. main.py

É o ponto de entrada da aplicação.

Responsabilidades:

- Apresentar o menu principal.
- Receber as opções selecionadas pelo utilizador.
- Encaminhar a execução para os módulos correspondentes.
- Carregar os dados no início da aplicação.
- Guardar os dados ao terminar.

### 3.2. dados.py

É responsável pela persistência dos dados.

Responsabilidades:

- Carregar as informações do ficheiro JSON.
- Criar uma estrutura inicial quando ainda não existem dados guardados.
- Guardar alterações realizadas durante a utilização.
- Tratar erros relacionados com a leitura e escrita do ficheiro.

### 3.3. utilizadores.py

Contém as funcionalidades relacionadas com o perfil do estudante.

Responsabilidades:

- Criar um perfil.
- Consultar os dados registados.
- Editar as informações do utilizador.
- Validar os campos obrigatórios.

### 3.4. disciplinas.py

É responsável pela organização das disciplinas e dos tópicos de estudo.

Responsabilidades:

- Adicionar disciplinas.
- Consultar disciplinas existentes.
- Editar informações.
- Eliminar disciplinas quando permitido.
- Adicionar e gerir tópicos associados.
- Acompanhar o estado de conclusão dos tópicos.

### 3.5. tarefas.py

Contém as funcionalidades de gestão de tarefas académicas.

Responsabilidades:

- Criar tarefas.
- Associar tarefas a disciplinas.
- Definir prioridades.
- Registar prazos.
- Consultar e editar tarefas.
- Marcar tarefas como concluídas.
- Eliminar tarefas.

### 3.6. sessoes.py

É responsável pelo planeamento das sessões de estudo.

Responsabilidades:

- Agendar sessões.
- Associar sessões a disciplinas.
- Definir datas, horas e duração.
- Consultar e editar sessões.
- Marcar sessões como concluídas.
- Cancelar ou eliminar sessões.

## 4. Funcionamento Geral

O funcionamento da aplicação segue uma sequência simples:

1. O utilizador executa `main.py`.
2. O programa chama o módulo `dados.py` para carregar os dados existentes.
3. O menu principal é apresentado.
4. O utilizador escolhe uma funcionalidade.
5. O programa encaminha a operação para o módulo correspondente.
6. As informações são consultadas ou alteradas.
7. As alterações são guardadas em formato JSON.
8. O utilizador pode regressar ao menu ou terminar a aplicação.

## 5. Comunicação entre Módulos

Os módulos partilham uma estrutura de dados em memória, representada por um dicionário Python.

Esta estrutura contém as informações necessárias ao funcionamento do sistema.

As funcionalidades recebem os dados, realizam as operações solicitadas e utilizam o módulo de persistência para guardar as alterações.

O módulo principal coordena a navegação entre as diferentes áreas da aplicação.

## 6. Organização dos Dados

A estrutura geral dos dados é composta por:

- `utilizador`: informações do perfil.
- `disciplinas`: lista das disciplinas e respetivos tópicos.
- `tarefas`: lista das tarefas académicas.
- `sessoes`: lista das sessões de estudo.

Os registos podem utilizar identificadores para estabelecer associações entre disciplinas, tarefas e sessões.

Esta organização permite manter as informações relacionadas e facilita a sua consulta.

## 7. Vantagens da Arquitetura Modular

A divisão do projeto em módulos apresenta várias vantagens:

- Separação das responsabilidades.
- Maior facilidade de manutenção.
- Código mais organizado e legível.
- Possibilidade de testar funcionalidades individualmente.
- Menor necessidade de alterar o programa completo.
- Melhor organização do desenvolvimento colaborativo.

## 8. Tecnologias e Dependências

O PlanoBase foi desenvolvido utilizando:

- Python 3.
- Biblioteca `json` para armazenamento de dados.
- Biblioteca `pathlib` para localização do ficheiro de dados.
- Git para controlo de versões.
- GitHub para colaboração e documentação.

Não são necessárias bibliotecas externas para executar a aplicação.

## 9. Possíveis Melhorias

A arquitetura modular permite adicionar novas funcionalidades futuramente, como:

- Temporizador Pomodoro.
- Estatísticas de estudo.
- Exportação de relatórios.
- Interface gráfica.

Estas funcionalidades não fazem parte da versão atual do projeto.
