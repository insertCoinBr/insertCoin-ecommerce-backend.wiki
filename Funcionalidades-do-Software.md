# Descrição Detalhada das Funcionalidades

## RF01 — Login e Cadastro de Usuários

Descrição: O sistema deve permitir que usuários realizem login e cadastro utilizando e-mail e senha.

Fluxo Principal:

O usuário acessa a tela de login/cadastro.
Em caso de novo cadastro, insere e-mail e senha válidos.
O sistema valida os dados e cria uma nova conta.
Usuários registrados podem autenticar-se informando credenciais válidas.

Fluxo Alternativo: Caso o e-mail já esteja cadastrado ou as credenciais sejam inválidas, o sistema exibe mensagem de erro.

Atores: Usuário.

Critério de Aceitação: O usuário consegue criar uma conta e acessar o sistema com credenciais válidas.

Prioridade: Alta.

## RF02 — Navegação e Busca de Jogos

Descrição: O sistema deve permitir a navegação pelo catálogo de jogos e oferecer busca por nome, gênero ou plataforma.

Fluxo Principal:

O usuário acessa o catálogo.
Pode digitar o nome de um jogo ou aplicar filtros de gênero/plataforma.
O sistema retorna os jogos correspondentes.

Fluxo Alternativo: Se não houver resultados, o sistema exibe mensagem informativa.

Atores: Usuário.

Critério de Aceitação: O usuário encontra jogos utilizando barra de busca ou filtros.

Prioridade: Alta.

## RF03 — Carrinho de Compras

Descrição: O sistema deve permitir que o usuário adicione produtos (keys de jogos) ao carrinho.

Fluxo Principal:

O usuário seleciona um jogo no catálogo.
Clica em “Adicionar ao carrinho”.
O sistema confirma a adição e exibe os itens atuais no carrinho.

Atores: Usuário.

Critério de Aceitação: O usuário consegue adicionar e visualizar os itens no carrinho.

Prioridade: Alta.

## RF04 — Pagamento (Cartão de Crédito e Pix)

Descrição: O sistema deve permitir o pagamento via cartão de crédito e Pix, garantindo o registro correto da transação.

Fluxo Principal:

Usuário finaliza o carrinho e escolhe método de pagamento.
O sistema processa o pagamento e confirma a transação.
A confirmação é registrada no histórico de compras.

Fluxo Alternativo: Caso o pagamento falhe, o sistema exibe mensagem de erro e mantém o carrinho ativo.

Atores: Usuário, Sistema de Pagamento (Simulado).

Critério de Aceitação: Transação confirmada e registrada com sucesso.

Prioridade: Alta.

## RF05 — Entrega da Key Após Pagamento

Descrição: Após a confirmação do pagamento, o sistema deve disponibilizar imediatamente a key do jogo adquirido.

Fluxo Principal:

Pagamento é confirmado.
O sistema gera ou disponibiliza a key correspondente.
A key é associada à conta do usuário e enviada também por e-mail.

Atores: Usuário, Sistema.

Critério de Aceitação: O usuário recebe a key em sua conta e por e-mail logo após o pagamento.

Prioridade: Alta.

## RF06 — Histórico de Compras

Descrição: O sistema deve permitir que o usuário visualize todo o histórico de compras realizadas.

Fluxo Principal:

O usuário acessa o menu “Minhas Compras”.
O sistema exibe lista com jogos adquiridos, data e método de pagamento.

Atores: Usuário.

Critério de Aceitação: O usuário visualiza todas as compras realizadas anteriormente.

Prioridade: Média.

## RF07 — Gerenciamento de Keys (Administrador)

Descrição: O sistema deve permitir que administradores cadastrem, editem e removam keys de jogos.

Fluxo Principal:

O administrador acessa o painel de administração.
Pode cadastrar um novo jogo, editar informações ou remover do catálogo.
O sistema salva as alterações no banco de dados.

Atores: Administrador.

Critério de Aceitação: O administrador consegue gerenciar o catálogo de jogos com sucesso.

Prioridade: Alta.

---

# Diagrama de Caso de Uso (Descrição Textual)

### Atores Principais:

Usuário Simples: Cliente que acessa a loja e realiza compras.

Usuário Admin: Responsável por gerenciar o catálogo, jogos, promoções e as keys.

Sistema de Pagamento: Serviço externo (simulado) que processa transações.

<img width="960" height="451" alt="diagrama_casoUso" src="https://github.com/user-attachments/assets/4339b49c-cb23-409d-9281-714bb5978a15" />

