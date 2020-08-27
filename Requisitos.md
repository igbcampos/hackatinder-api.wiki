# 1. Tecnologias
* Node.js
* Express.js
* MongoDB

# 2. Casos de Uso
<table>
<thead>
<tr>
<th>ID</th>
<th>Nome</th>
<th>Descrição</th>
<th>Atributos</th>
</tr>
</thead>
<tbody>
<tr>
<td>UC1</td>
<td>Cadastro de Usuário</td>
<td>O usuário pode se registrar no sistema informando seus dados pessoais.</td>
<td>
<ul>Nome, E-mail, Senha, Usuário, Foto, Descrição, Categorias, Grupos, Convites, Solicitações, Facebook, Twitter, Instagram, LinkedIn e Token Notificação</ul>
</td>
</tr>
<tr>
<td>UC2</td>
<td>Perfil de Usuário</td>
<td>O usuário pode visualizar e editar seus dados pessoais.</td>
<td>
<ul>Nome, E-mail, Senha, Usuário, Foto, Descrição, Categorias, Grupos, Convites, Solicitações, Facebook, Twitter, Instagram, LinkedIn e Token Notificação</ul>
</td>
</tr>
<tr>
<td>UC3</td>
<td>Criação de Grupo</td>
<td>O usuário pode criar grupos e especificar as informações do mesmo.</td>
<td>
<ul>Nome, Administrador, Descrição, Quantidade de Membros, Categorias, Categorias Pendentes, Membros, Convites e Solicitações</ul>
</td>
</tr>
<tr>
<td>UC4</td>
<td>Gerenciamento de Grupo</td>
<td>O usuário pode visualizar e editar as informações do grupo: excluir grupo e adicionar e remover usuários.</td>
<td>
<ul>Nome, Administrador, Descrição, Quantidade de Membros, Categorias, Categorias Pendentes, Membros, Convites e Solicitações</ul>
</td>
</tr>
<tr>
<td>UC5</td>
<td>Sugestão de Usuários</td>
<td>Sugestão de usuários que tenham categorias presentes na lista de categorias pendentes do grupo.</td>
<td>
<ul>Usuário, Grupo, Categorias Pendentes, Categorias</ul>
</td>
</tr>
<tr>
<td>UC6</td>
<td>Convidar Usuário</td>
<td>O usuário pode convidar outros usuários para fazer parte de um grupo. Só serão sugeridos usuários que tenham categorias presentes nas categorias pendentes de grupos daquele que deseja convidar.</td>
<td>
<ul>Usuário, Grupo, Mensagem</ul>
</td>
</tr>
<tr>
<td>UC7</td>
<td>Sugestão de Grupos</td>
<td>Sugestão de usuários sem grupo e com categorias as categorias ainda pendentes no grupo.</td>
<td>
<ul>Usuário, Grupo, Categorias Pendentes, Categorias</ul>
</td>
</tr>
<tr>
<td>UC8</td>
<td>Solicitar Participação em Grupo</td>
<td>O usuário pode solicitar a participação em um grupo. Só serão sugeridos grupos que tenham alguma das categorias do usuário presente nas categorias pendentes.</td>
<td>
<ul>Usuário, Grupo, Mensagem</ul>
</td>
</tr>
<tr>
<td>UC9</td>
<td>Aceitar Convite/Solicitação</td>
<td>Verificar se as categorias pendentes e a quantidade de usuários para aquele grupo ainda não foram atendidas.</td>
<td>
<ul>Usuário, Grupo</ul>
</td>
</tr>
<tr>
<td>UC10</td>
<td>Notificações</td>
<td>Informar usuários sobre alterações no sistema.</td>
<td>
<ul>Título, Mensagem, Token Notificação</ul>
</td>
</tr>
</tbody>
</table>