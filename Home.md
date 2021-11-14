Neste projeto pretendo realizar uma API para dar suporte a um "Food Tracker", uma aplicação onde o utilizador tem uma base de dados com diversos alimentos, estes que têm uma cotação calórica. A ideia é o utilizador ter um diário alimentar, onde vai adicionando o que come ao longo do dia, até atingir a sua meta calórica estipulada para aquele dia. NodeJS e MongoDB, são as ferramentas que estou a utilizar.

Objectivos:
- Criação de uma base de dados com alimentos;
- Sistema de Login do Usuário;
- Possibilidade de requerer todos os usuário na base de dados, ou mesmo especificamente por um ID.
- Adicionar, eliminar e alterar usuários.
- Secção de adicionar um novo alimento com determinadas características, ou eliminar e alterar algum já existente.
- Registar um novo usuário
- Ao registar um novo usuário, um token é imitido juntamente com um cookie.
- As passwords estão todas encriptadas por questões de segurança.
- Login é feito através de email e password.
- Apos o login será emitido um token juntamente com um cookie.
- Quando são inseridos os dados do login (email e password) é feita a comparação com os dados do registo que estão guardados na base de dados, para ver se correspondem. 
- Se algum dos campos (email ou password) estiverem incorretos, será emitido um aviso de erro.
- Ao ser feito o logout será emitido um token = none.

