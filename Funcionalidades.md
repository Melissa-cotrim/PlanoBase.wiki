
# Funcionalidades do PlanoBase

## 1. Introdução

O PlanoBase foi desenvolvido para facilitar a organização das atividades académicas dos estudantes.

Nesta versão, foram implementadas as funcionalidades essenciais de gestão de perfis, disciplinas, tópicos, tarefas e sessões de estudo.

Estas funcionalidades foram selecionadas a partir das user stories definidas na primeira parte do trabalho prático (TP1).

O desenvolvimento concentrou-se nas operações fundamentais de criação, consulta, edição e eliminação de registos (CRUD), bem como na persistência dos dados.

## 2. Gestão de Perfil

A gestão de perfil permite identificar o estudante que utiliza a aplicação.

### Funcionalidades

- Criar um perfil com nome e curso.
- Consultar os dados do perfil.
- Editar as informações registadas.
- Validar os campos obrigatórios.
- Impedir a criação de um segundo perfil quando já existe um registado.

### Exemplo de utilização

1. O estudante seleciona a opção "Gerir perfil".
2. Escolhe "Criar perfil".
3. Introduz o nome e o curso.
4. O programa valida os dados.
5. O perfil é guardado.

### User Story

**Como estudante, quero criar e editar o meu perfil para manter as minhas informações académicas organizadas.**

## 3. Gestão de Disciplinas

Esta funcionalidade permite organizar as unidades curriculares do estudante.

### Funcionalidades

- Adicionar disciplinas.
- Consultar as disciplinas existentes.
- Editar informações.
- Eliminar disciplinas, quando permitido.
- Associar tópicos de estudo a cada disciplina.

### Exemplo de utilização

1. O estudante acede à gestão de disciplinas.
2. Seleciona a opção de adicionar uma disciplina.
3. Introduz os dados solicitados.
4. A disciplina fica disponível para consulta.
5. Posteriormente, pode editar ou eliminar o registo.

### User Story

**Como estudante, quero gerir as minhas disciplinas para organizar as unidades curriculares que frequento.**

## 4. Gestão de Tópicos

Os tópicos permitem dividir uma disciplina em conteúdos de estudo.

### Funcionalidades

- Criar tópicos associados a disciplinas.
- Consultar os tópicos registados.
- Editar tópicos.
- Marcar tópicos como concluídos ou pendentes.
- Eliminar tópicos.

### Exemplo de utilização

1. O estudante seleciona uma disciplina.
2. Acede à gestão de tópicos.
3. Adiciona um tópico.
4. Após estudar o conteúdo, marca o tópico como concluído.

### User Story

**Como estudante, quero organizar tópicos por disciplina para acompanhar os conteúdos que preciso de estudar.**

## 5. Gestão de Tarefas

A gestão de tarefas permite acompanhar atividades académicas e os respetivos prazos.

### Funcionalidades

- Criar tarefas.
- Associar tarefas a disciplinas.
- Consultar tarefas registadas.
- Editar tarefas.
- Definir prioridades.
- Estabelecer prazos.
- Marcar tarefas como concluídas.
- Eliminar tarefas.

### Prioridades

As tarefas podem ser organizadas segundo três níveis:

| Prioridade | Significado |
|---|---|
| Alta | Tarefa que exige maior atenção |
| Média | Tarefa de importância intermédia |
| Baixa | Tarefa com menor urgência |

### Exemplo de utilização

1. O estudante cria uma tarefa.
2. Associa-a a uma disciplina.
3. Define o prazo de conclusão.
4. Seleciona a prioridade.
5. Quando termina a atividade, marca a tarefa como concluída.

### User Story

**Como estudante, quero criar tarefas com prazos e prioridades para organizar as minhas responsabilidades académicas.**

## 6. Gestão de Sessões de Estudo

Esta funcionalidade permite planear períodos dedicados ao estudo.

### Funcionalidades

- Agendar sessões de estudo.
- Associar sessões a disciplinas.
- Definir data, hora e duração.
- Consultar sessões agendadas.
- Editar sessões existentes.
- Marcar sessões como concluídas.
- Cancelar sessões.
- Eliminar sessões.

### Exemplo de utilização

1. O estudante acede à gestão de sessões.
2. Seleciona a opção de agendar uma sessão.
3. Escolhe a disciplina.
4. Define a data, a hora e a duração.
5. A sessão fica registada.
6. Posteriormente, pode atualizar o seu estado.

### User Story

**Como estudante, quero agendar sessões de estudo para distribuir melhor o meu tempo pelas diferentes disciplinas.**

## 7. Persistência de Dados

O PlanoBase permite guardar os dados registados durante a utilização.

As informações são armazenadas num ficheiro JSON, permitindo recuperá-las posteriormente.

### Funcionalidades

- Carregar os dados existentes.
- Inicializar a estrutura de dados quando necessário.
- Guardar alterações.
- Recuperar os registos após reiniciar a aplicação.

### User Story

**Como estudante, quero que as minhas informações sejam guardadas para poder continuar a organizar os meus estudos em diferentes sessões de utilização.**

## 8. Resumo das Funcionalidades

| Área | Operações |
|---|---|
| Perfil | Criar, consultar e editar |
| Disciplinas | Criar, consultar, editar e eliminar |
| Tópicos | Criar, consultar, editar, concluir e eliminar |
| Tarefas | Criar, consultar, editar, concluir e eliminar |
| Prioridades | Definir e alterar |
| Sessões | Agendar, consultar, editar, concluir, cancelar e eliminar |
| Persistência | Guardar e carregar dados JSON |

## 9. Funcionalidades Não Implementadas

Algumas funcionalidades previstas inicialmente não foram desenvolvidas nesta versão:

- Temporizador Pomodoro.
- Registo de horas de estudo.
- Estatísticas de produtividade.
- Exportação de relatórios.

Estas funcionalidades poderão ser consideradas em futuras versões.

A versão atual concentra-se na gestão e organização das atividades académicas.

## 10. Conclusão

O PlanoBase disponibiliza um conjunto de funcionalidades que permite ao estudante organizar disciplinas, acompanhar tarefas e planear sessões de estudo.

A implementação das operações CRUD, das associações entre registos e da persistência de dados constitui a base funcional da aplicação.
