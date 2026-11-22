
# Desenvolvimento Colaborativo

## 1. Introdução

O desenvolvimento do PlanoBase foi realizado no âmbito da unidade curricular de Ambientes de Desenvolvimento Colaborativo, da Universidade do Algarve.

Para organizar o projeto, foram utilizadas ferramentas de controlo de versões e colaboração, nomeadamente Git e GitHub.

Estas ferramentas permitiram acompanhar a evolução da aplicação, separar o desenvolvimento das diferentes funcionalidades e manter um histórico das alterações realizadas.

## 2. Ferramentas Utilizadas

### Git

O Git foi utilizado como sistema de controlo de versões.

Permitiu:

- Registar alterações ao código.
- Criar branches de desenvolvimento.
- Consultar o histórico de commits.
- Integrar alterações entre branches.
- Sincronizar o repositório local com o remoto.

### GitHub

O GitHub foi utilizado para alojar o repositório remoto e apoiar a organização do desenvolvimento.

As principais funcionalidades utilizadas foram:

- Repositório remoto.
- Branches.
- Commits.
- Pull Requests.
- Issues.
- Wiki.

### Visual Studio Code

O Visual Studio Code foi utilizado como ambiente de desenvolvimento.

O terminal integrado permitiu executar os comandos Git e testar a aplicação Python.

## 3. Organização do Repositório

O repositório principal encontra-se disponível em:

https://github.com/Melissa-cotrim/PlanoBase

A branch `main` corresponde à versão principal da aplicação.

As funcionalidades foram desenvolvidas em branches separadas, permitindo organizar as alterações antes da sua integração.

## 4. Estratégia de Branches

Durante o desenvolvimento foram utilizadas as seguintes branches:

| Branch | Finalidade |
|---|---|
| `main` | Versão principal do projeto |
| `feature/utilizadores` | Gestão de perfis e menu principal |
| `feature/disciplinas` | Gestão de disciplinas e tópicos |
| `feature/planeamento` | Gestão de tarefas e sessões de estudo |
| `docs/readme` | Documentação principal do projeto |
| `backup/planobase-etapa5` | Cópia de segurança criada durante a integração |

A utilização de branches permitiu desenvolver diferentes partes da aplicação sem alterar diretamente a versão principal.

## 5. Commits

Os commits foram utilizados para registar etapas do desenvolvimento.

As mensagens procuraram identificar claramente o objetivo das alterações realizadas.

Exemplos de mensagens utilizadas:

    feat: implementar CRUD de tarefas e prioridades

    feat: implementar agendamento e gestao de sessoes

    feat: integrar planeamento e proteger associacoes

    fix: adicionar modulos de persistencia e utilizadores

    docs: adicionar documentacao completa do PlanoBase

A utilização de mensagens descritivas facilita a consulta do histórico do projeto.

## 6. Pull Requests

Os Pull Requests foram utilizados para apresentar alterações desenvolvidas em branches específicas.

O processo de trabalho incluiu:

1. Criar uma branch para uma funcionalidade.
2. Desenvolver e testar as alterações.
3. Registar as alterações através de commits.
4. Enviar a branch para o GitHub.
5. Criar um Pull Request.
6. Verificar as alterações e eventuais conflitos.
7. Integrar as alterações na branch principal quando apropriado.

Durante o desenvolvimento, surgiram conflitos entre algumas branches.

A resolução destes problemas envolveu a consulta do histórico Git, a comparação de branches e a integração das alterações necessárias.

## 7. Integração de Alterações

A integração das funcionalidades foi realizada através de operações de merge.

O processo permitiu reunir na branch `main` os módulos desenvolvidos ao longo do projeto.

Foram utilizados comandos como:

    git switch main

    git fetch origin

    git merge feature/planeamento

    git merge origin/main

    git push origin main

Estas operações permitiram sincronizar o desenvolvimento local com o repositório remoto.

## 8. Issues

As Issues do GitHub foram utilizadas como ferramenta de organização de tarefas.

Permitem registar atividades a realizar, acompanhar o seu estado e documentar problemas identificados durante o desenvolvimento.

A utilização de Issues contribui para uma melhor organização do trabalho e para a rastreabilidade das tarefas.

## 9. Documentação

A documentação do PlanoBase foi organizada em dois componentes principais:

### README.md

O README apresenta:

- Descrição e objetivos do projeto.
- Funcionalidades implementadas.
- Tecnologias utilizadas.
- Estrutura dos ficheiros.
- Instruções de instalação e execução.

### Wiki

A Wiki contém documentação mais detalhada, distribuída pelas páginas:

- Home.
- Arquitetura da Aplicação.
- Funcionalidades.
- Persistência de Dados.
- Desenvolvimento Colaborativo.

Esta organização permite consultar informações técnicas e funcionais sem necessidade de analisar diretamente todo o código.

## 10. Vantagens do Desenvolvimento Colaborativo

A utilização de Git e GitHub apresentou várias vantagens:

- Organização das diferentes fases de desenvolvimento.
- Registo do histórico de alterações.
- Possibilidade de recuperar versões anteriores.
- Separação das funcionalidades em branches.
- Maior controlo sobre a integração do código.
- Centralização da documentação.
- Apoio à comunicação entre os elementos do grupo.

## 11. Conclusão

O desenvolvimento do PlanoBase permitiu aplicar conceitos de controlo de versões, gestão de branches, integração de código e documentação colaborativa.

A utilização de Git e GitHub contribuiu para a organização do projeto e para o acompanhamento das alterações realizadas ao longo do trabalho prático.
