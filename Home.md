
# CAMAAR

Este projeto tem como objetivo desenvolver um site para os professores e alunos do CIC possam criar e responder formulários acadêmicos.

Para o desenvolvimento desse projeto será seguida a abordagem Ágil de desenvolvimento.

## Integrantes

Arthur Diehl Barroso - 221029991 - Scrum Master:
- Gerar relatório do administrador #101;
- Sistema de Login #104;
- Sistema de definição de senha #105;
- Visualização de resultados dos formulários #110.

Guilherme da Rocha Cunha- 221030007:
- Sistema de gerenciamento por departamento #106;
- Redefinição de senha #107;
- Criação de formulários para docentes ou dicentes #113.

Guilherme Nonato da Silva - 221002020:
- Responder formulário #99;
- Cadastrar usuários do sistema #100;
- Edição e deleção de templates #112.

Hiago Sousa Rocha - 221002049
- Visualização dos templates criados #111
- Atualizar base de dados com os dados do SIGAA #108
- Importar dados do SIGAA #98

Lucas Teixeira de Souza - 221017041 - Product Owner: 
-  Criar template de formulário #102 ;
-  Criar formulário de avaliação #103;
-  Visualização de formularios para responder #109.

## Política de branching

Foi definida a seguinte política de branching para o desenvolvimento dessa sprint:
Cada feature teria sua própria branch. O responsável por essa feature iria atuar nessa branch e após terminar iria pedir pros outros integrantes revisarem o código e então ela poderia ser aceita para a branch final da sprint.

## Regras de Negócios

Foram definidas as seguintes regras de negócio para o bom funcionamento da aplicação:

- O cadastro de um aluno deve ser importado do SIGAA e o aluno deve mudar sua senha após seu primeiro login
- Alunos não podem se cadastrar
- Apenas administradores podem criar e editar templates e formulários
- Cada formulário deve possuir uma turma de destino, de forma que somente os alunos das turmas selecionadas tenham acesso ao formulário
- Alunos podem ver apenas sua própria nota
- Apenas administradores podem ver a nota de todos os alunos
- A atualização do banco de dados com mudanças locais pendentes deve ser automática

## Pontuação para cálculo de velocity

- Importar dados do SIGAA #98: 3
- Responder formulário #99: 2
- Cadastrar usuários do sistema #100: 3
- Gerar relatório do administrador #101: 2
- Criar template de formulário #102: 3
- Criar formulário de avaliação #103: 2
- Sistema de Login #104: 2
- Sistema de definição de senha #105: 3
- Sistema de gerenciamento por departamento #106: 2 
- Redefinição de senha #107: 3
- Atualizar base de dados com os dados do SIGAA #108: 5 
- Visualização de formularios para responder #109: 1
- Visualização de resultados dos formulários #110: 1
- Visualização dos templates criados #111: 1
- Edição e deleção de templates #112: 1
- Criação de formulários para docentes ou dicentes #113: 2
