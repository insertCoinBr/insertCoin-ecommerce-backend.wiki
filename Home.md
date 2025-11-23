# Visão Geral do Projeto

## Resumo do Projeto

O Insert Coin é uma plataforma de e-commerce de jogos digitais inspirada em lojas como a Steam, oferecendo a compra de game keys de forma prática, segura e envolvente.
O projeto visa proporcionar uma experiência nostálgica e diferenciada por meio de uma estética visual em 8 bits, remetendo aos jogos clássicos, enquanto utiliza tecnologias modernas em sua arquitetura e desenvolvimento.
A aplicação é composta por dois módulos principais — Front-end e Back-end — desenvolvidos separadamente para garantir escalabilidade e flexibilidade de manutenção.

# Problema que Soluciona

Atualmente, há uma carência de plataformas nacionais que unam a compra de jogos digitais com mecânicas de fidelização e uma interface temática diferenciada.
O Insert Coin foi projetado para solucionar esse problema ao oferecer:

Um ambiente centralizado para compra e gestão de jogos digitais (game keys);

Um sistema de pontos de fidelidade, que recompensa os usuários a cada compra realizada;

Uma interface retrô, imersiva e intuitiva, que diferencia o produto no mercado;

Um painel administrativo completo para controle de usuários, funcionários e catálogo de jogos.

# Público-Alvo

O sistema é voltado para dois principais perfis de usuários:

### Usuário Final (Cliente):

Jogadores que desejam comprar jogos digitais de maneira prática e segura;

Interessados em acumular pontos e trocar por benefícios.

### Administrador do Sistema:

Funcionários responsáveis por gerenciar o catálogo de jogos, cadastrar novos produtos e usuários;

Gestores que precisam visualizar relatórios e manter o controle do sistema.

# Escopo do Projeto
### Funcionalidades Principais

Catálogo de Jogos: Listagem, pesquisa e exibição detalhada de jogos disponíveis para compra.

Sistema de Compra de Keys: Aquisição de chaves digitais de jogos.

Sistema de Pontos de Fidelidade: Pontos acumulados conforme o valor das compras, podendo ser utilizados em futuras transações.

Cadastro e Login de Usuários: Autenticação segura e gerenciamento de perfis.

### Painel Administrativo:

Cadastro, edição e exclusão de jogos;

Gestão de usuários e funcionários;

Controle de estoque e relatórios de vendas.

Integração com Banco de Dados PostgreSQL.

Comunicação entre Front e Back via microservices REST.

### Fora do Escopo

Implementação de um sistema de pagamento real (será simulado nesta versão);

Integrações externas com plataformas de terceiros (ex: Steam API, Epic Games);

Versão mobile publicada em loja (apenas uso interno via Expo).

# Resumo Técnico

Front-end: Node.js com integração via Expo para simulação e testes em dispositivos móveis;

Back-end: Java, estruturado em microserviços, responsável pela lógica de negócios, autenticação e persistência de dados;

Banco de Dados: PostgreSQL;

Tema Visual: Estilo 8-bit retrô, com elementos gráficos pixelados e paleta de cores vibrante.