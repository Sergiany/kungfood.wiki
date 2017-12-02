## US01 - Implementar a funcionalidade de cadastro de clientes.
	TA1 - O administrador faz o login com a senha de suporte, se os dados estiverem corretos, o administrador terá acesso ao sistema, caso contrário, se o usuário deixa algum campo em branco, o sistema pede para que o mesmo insira os dados.
	TA2 - O administrador tenta cadastrar o cliente no campo de cadastro e insere os dados nos campos de Nome, Sexo, data do cadastro, Email, Endereço. Logo após, clica em salvar, se os dados estiverem de acordo com o pedido, o cliente será cadastrado com sucesso, se houver algum espaço em branco, não será possível cadastrar até que seja inserido.
	TA3 - O usuário, ao clicar para consultar, o sistema irá gerar uma tela com todas as informações cadastradas de cada cliente em forma de tabela.
	TA4 - O usuário poderá excluir o cliente a partir na tela de consulta.
	TA5 - O usuário poderá editar as informações do cliente a partir da tela de consulta.

## US02 - Implementar a funcionalidade de cadastro de pedido
	TA1 - O administrador loga no sistema e clica para cadastro de pedido, em seguida, o sistema gera uma tela com os campos id do cliente, status do pedido, id do prato e a quantidade, após inserir todos esses dados, o administrador clica em salvar e o sistema gera uma mensagem “Pedido cadastrado com sucesso”.
	TA2 - Se tentar cadastrar o pedido com algum campo em branco, o sistema notifica qual dado é preciso inserir.
	TA3 - Se tentar cadastrar os campos com o tipo de dado incorreto, o sistema notifica para que o usuário troque o tipo de dado.
	TA4 - Ao clicar em consultar pedidos, o sistema irá gerar uma tela com todos os campos de todos os pedidos atuais.
	TA5 - O operador poderá excluir um pedido a partir da tela de consulta, porém esse pedido só poderá ser excluído até o status de “separando os ingredientes”, após isso, o sistema não deverá permitir  que o pedido seja excluído.
	TA6 - O operador poderá editar o pedido a partir da tela de consulta, mas ele só poderá editar o Status e a quantidade.

## US03 - Implementar a funcionalidade de cadastro do cardápio
	TA1 - O administrador loga no sistema e clica para cadastrar o cardápio, logo em seguida, o sistema gera uma página que contém os campos Nome do prato, descrição do prato e o valor do prato, após inserir todos os dados, o administrador clica em salvar e o sistema gera uma mensagem “Cardápio atualizado com sucesso”.
	TA2 - O sistema deverá ter um botão para atualizar o cardápio.
	TA3 - Assim que o usuário clique em “Consultar cardápio”, o sistema irá gerar uma tela contendo todas as informações de todos os pratos cadastrados no sistema.
	TA4 - Somente o administrador poderá excluir um prato do cardápio a partir na tela de consulta.
	TA5 - O sistema deverá permitir que o valor do prato seja alterado a partir da tela de consulta, porém, somente o administrador terá essa opção.

## US04 - Implementar a emissão de relatórios
	TA1 - O sistema deve ter um campo específico para emissão de relatório, esse botão deve ficar na tela inicial com o nome de emisso de relatório.
	TA2 - A emissão de relatório deve ser exportada em formato xml.
	TA3 - O relatório deve conter os dados de todos os pedidos executados nas últimas 24hrs.
