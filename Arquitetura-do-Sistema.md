# Visão Geral da Arquitetura

O sistema InsertCoin foi projetado com uma arquitetura modular e escalável, baseada em microsserviços para o backend e uma interface moderna desenvolvida em Node.js com Expo para o frontend.
A comunicação entre os componentes é realizada através de APIs RESTful, garantindo integração fluida, independência entre módulos e fácil manutenção.

<img width="566" height="931" alt="diagramaFinal" src="https://github.com/user-attachments/assets/235d7c40-8e2b-44a2-a291-1ef4bd2d2952" />

# Componentes do Sistema

## Frontend (Node.js + Expo)

* Responsável pela interface do usuário com estética 8/16 bits, remetendo aos jogos clássicos como Final Fantasy VII.

* Desenvolvido em JavaScript utilizando Expo para facilitar testes em tempo real em dispositivos móveis e navegadores.

* Comunicação com o backend via HTTP/HTTPS utilizando APIs RESTful.

* Realiza cache local de produtos e informações básicas para melhorar desempenho.

## Backend (Java – Microsserviços)

O backend é o núcleo do sistema, desenvolvido em Java, estruturado em múltiplos microsserviços independentes, o que facilita escalabilidade e manutenção.

### Principais Services:

* Greeting Service: Serviço teste, usado de inicio para testar o funcionamento dos Services

* Auth Service: Gerencia autenticação, registro e controle de acesso dos usuários.

* Product Service: Controla o catálogo de produtos (games, chaves digitais, consoles colecionáveis).

* Currency Service: Gerencia a conversão das moedas, valor dos produtos e das moedas que a plataforma suporta.

### Services de Apoio:

Config Service: Service que puxa as configurações de linguagem dentro do repositório.

Eureka Service: É um dos principais meios de monitorar como estão funcionando os Services, todos os Services quando são iniciados precisam se registrar nele para monitoramento.
> Além disso, ainda existe outro host para monitoramento: http://localhost:8888/actuator

Cada serviço se comunica por REST API e compartilha dados via PostgreSQL.
A segurança é feita com JWT (JSON Web Token).

## Banco de Dados (PostgreSQL)

Banco relacional centralizado.

Utiliza JPA/Hibernate para mapeamento objeto-relacional.

Todas as entidades possuem chaves primárias UUID para garantir unicidade.

Implementa migrations automáticas em ambiente de desenvolvimento.

## 2.3. Tecnologias Utilizadas

| Camada / Componente     | Tecnologia / Framework                             | Função Principal                                      |
|--------------------------|----------------------------------------------------|-------------------------------------------------------|
| **Frontend**             | Node.js / Expo                                     | Interface de usuário (web e mobile)                   |
| **Frontend - Estilo**    | CSS retro (8/16 bits)                              | Identidade visual inspirada em jogos clássicos        |
| **Backend (Core)**       | Java 17+                                           | Lógica de negócio e APIs REST                         |
| **Framework Java**       | Spring Boot / Spring Cloud                         | Criação dos microsserviços                            |
| **Banco de Dados**       | PostgreSQL                                         | Armazenamento de dados relacionais                    |
| **ORM**                  | Hibernate / JPA                                    | Mapeamento objeto-relacional                          |
| **Segurança**            | JWT + Spring Security                              | Autenticação e controle de acesso                     |
| **Monitoramento**        | Spring Boot Actuator / Prometheus / Grafana        | Observabilidade e métricas                            |
| **Controle de Versão**   | Git / GitHub                                       | Versionamento e colaboração                           |
| **Gerenciador de Build** | Maven                                              | Compilação e gerenciamento de dependências            |
| **Ferramentas de Teste** | JUnit / Postman / Jest (Frontend)                  | Testes unitários e de integração                      |

## Comunicação entre Componentes

1. O usuário interage com o frontend (via Expo Go).

2. O frontend envia requisições REST ao API Gateway, que direciona para o microsserviço correto.

3. O microsserviço (ex: Currency Service) processa a requisição, acessa o PostgreSQL se necessário, e retorna a resposta JSON.

4. O frontend exibe as informações de forma estilizada, mantendo a experiência 8 bits.

