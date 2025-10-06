# Resumo dos Testes

O sistema Insert Coin adota uma abordagem completa de testes para garantir confiabilidade, qualidade e desempenho em todos os módulos. Os testes abrangem tanto o front-end quanto o back-end, incluindo casos unitários, de integração e testes de carga.

# Testes Unitários

**Objetivo**: Validar funcionalidades isoladas de cada componente do sistema, garantindo que cada módulo funcione corretamente de forma independente.

## Front-end (Node.js / Expo):

Ferramenta: Jest + React Native Testing Library

Cobertura: Componentes de UI, validação de formulários, lógica de estado e navegação.

Execução:

`npm install` -> `npm test`

> Exemplo: Testar se o formulário de login valida corretamente e exibe mensagens de erro ao receber dados inválidos.

## Back-end (Java / Spring Boot):

Ferramenta: JUnit 5 + Mockito

Cobertura: Serviços, controllers e repositórios de cada microserviço.

Execução:

`mvn test`

> Exemplo: Testar se o serviço de autenticação gera token JWT válido ao receber credenciais corretas.

***

# Testes de Integração

Objetivo: Garantir que os componentes do sistema interajam corretamente, incluindo comunicação front-end ↔ back-end, microserviços entre si e integração com o banco PostgreSQL.

**Ferramentas:**

Postman / Newman para APIs REST

TestContainers para banco em containers nos testes de integração back-end

Expo + Jest para integração front-end com endpoints simulados

**Cenários típicos:**

Login e cadastro de usuário → valida que token JWT é retornado e armazenado no front.

Compra de game key → valida que o pedido gera key e atualiza pontos de fidelidade.

Painel administrativo → valida CRUD completo de jogos via API e persistência no PostgreSQL.

***

# Cobertura de Testes

Meta inicial: ≥ 80% de cobertura unitária nos microserviços críticos (auth, orders, catalog).

**Ferramentas:**

Jacoco (Java)

Coverage + Jest (Node/Expo)

Relatórios mostram cobertura por classe, método e linha.

> Exemplo: O serviço de autenticação (auth-service) possui cobertura de 95% dos métodos públicos.

***

# Testes de Stress / Desempenho

Objetivo: Avaliar o comportamento do sistema sob alta carga e detectar gargalos.

Ferramentas: JMeter, Gatling ou Locust

**Cenários típicos:**

500 requisições simultâneas de login.

1000 buscas simultâneas no catálogo de jogos.

100 compras de game keys simultâneas.

Métricas avaliadas: tempo médio de resposta, throughput, taxa de erros.

**Critério de sucesso: tempo médio ≤ 2s e taxa de erros ≤ 0,1%.**

***

# Casos de Teste

| ID   | Caso de Teste                  | Ação                                                                 | Resultado Esperado                                                                 |
|------|--------------------------------|----------------------------------------------------------------------|----------------------------------------------------------------------------------|
| CT01 | Cadastro de Usuário            | Inserir e-mail e senha válidos no formulário de cadastro.            | Usuário criado com sucesso, token JWT retornado, e-mail de confirmação enviado.   |
| CT02 | Validação de Cadastro           | Inserir e-mail já cadastrado ou senha inválida.                      | Sistema exibe mensagem de erro apropriada, cadastro não é realizado.             |
| CT03 | Login de Usuário                | Realizar login com credenciais válidas.                              | Usuário é autenticado, token JWT armazenado e direcionado para tela inicial.     |
| CT04 | Recuperação de Senha            | Solicitar recuperação de senha com e-mail válido.                    | Sistema envia link de redefinição para o e-mail informado.                        |
| CT05 | Compra de Produto               | Selecionar jogo, adicionar ao carrinho e finalizar pagamento via Pix.| Compra registrada, key gerada e enviada ao usuário, pontos de fidelidade atualizados. |
| CT06 | Consulta Histórico de Compras   | Usuário acessa tela de histórico após compras realizadas.            | Lista exibe todas as compras anteriores corretamente.                             |
| CT07 | Painel Administrativo — CRUD de Jogos | Admin cadastra, edita e exclui um jogo.                          | Operações são refletidas no banco e feedback visual correto exibido.             |

