## Termos Técnicos  

### API REST / RESTful API  
Interface de comunicação baseada em HTTP, utilizando verbos como GET, POST, PUT e DELETE. No InsertCoin, permite integração entre frontend e microsserviços por meio de JSON.

### API Gateway  
Componente responsável por receber requisições do frontend e direcioná-las ao microsserviço correto, aplicando regras de segurança e roteamento.

### Microserviço (Microservice)  
Unidade independente de software que implementa uma função específica do negócio. Facilita escalabilidade e manutenção. Ex.: Auth Service, Product Service, Order Service.

### JWT (JSON Web Token)  
Token assinado usado para autenticar e autorizar usuários sem necessidade de sessão no servidor. Contém informações criptograficamente verificáveis.

### OAuth / Autenticação OAuth  
Protocolo de autorização baseado em tokens, permitindo acesso delegado a recursos. É utilizado quando há login por serviços externos.

### Autenticação e Autorização  
Autenticação confirma a identidade do usuário.  
Autorização determina o que o usuário autenticado pode acessar.

### CI/CD (Integração Contínua / Entrega Contínua)  
Processo automatizado de build, testes e deploy, garantindo maior confiabilidade e velocidade no desenvolvimento.

### RabbitMQ  
Message broker usado para comunicação assíncrona. No projeto, viabiliza o envio de e-mails pelo Email Service.

### PostgreSQL  
Banco de dados relacional utilizado como armazenamento principal do sistema.

### JPA / Hibernate  
Ferramentas de mapeamento objeto-relacional, responsáveis por transformar entidades Java em tabelas no banco.

### UUID  
Identificador único universal utilizado como chave primária nas entidades do projeto.

### Docker / Container  
Tecnologia que empacota aplicações e dependências em ambientes isolados, facilitando deploy e reprodução do ambiente de desenvolvimento.

### Maven  
Gerenciador de build e dependências usado nos microsserviços Java.

### Spring Boot / Spring Cloud  
Frameworks utilizados para criação dos microsserviços e seus recursos distribuídos (gateway, discovery, configs, etc.).

### Spring Security  
Módulo responsável pela autenticação, autorização e integração com JWT.

### Spring Boot Actuator  
Ferramenta de monitoramento que expõe métricas e informações sobre a saúde do sistema.

### Discovery Service / Service Registry  
Componente que permite que os serviços se registrem e descubram outros serviços dinamicamente.

### Cache Local  
Armazenamento temporário realizado pelo frontend para otimizar requisições repetidas.

### Game Key (Chave de Jogo)  
Código digital que permite ativar um jogo em plataformas como Steam, Origin, Epic Games, etc.

### Sistema de Pontos de Fidelidade  
Mecanismo onde o usuário acumula pontos a cada compra, podendo trocá-los por descontos ou recompensas.

### Expo / Expo Go  
Plataforma para desenvolvimento e testes de aplicações React Native, permitindo visualizar alterações em tempo real via QR Code.

### Estética 8-bit / UI Retro  
Identidade visual pixelada inspirada em jogos clássicos, utilizada em toda a interface do InsertCoin.

### Observabilidade  
Conjunto de práticas que envolvem métricas, logs e monitoramento ativo para análise do comportamento do sistema.

---

## Acrônimos  

| Acrônimo | Significado |
|---------|-------------|
| API     | Application Programming Interface |
| CD      | Continuous Delivery / Deployment |
| CI      | Continuous Integration |
| DB      | Database |
| DTO     | Data Transfer Object |
| GUI     | Graphical User Interface |
| HTTP    | HyperText Transfer Protocol |
| ID      | Identifier |
| JPA     | Java Persistence API |
| JWT     | JSON Web Token |
| ORM     | Object-Relational Mapping |
| PG / PSQL | PostgreSQL |
| QA      | Quality Assurance |
| REST    | Representational State Transfer |
| RPC     | Remote Procedure Call |
| SLA     | Service-Level Agreement |
| SQL     | Structured Query Language |
| UI      | User Interface |
| UX      | User Experience |
| UUID    | Universally Unique Identifier |

---

## Exemplos de Uso  

### REST API  
Exemplo no InsertCoin:  
O Product Service expõe endpoints como:  
- `GET /products`  
- `POST /products`  
Esses endpoints retornam e recebem dados em JSON via API Gateway.

### CI/CD  
Exemplo no repositório backend:  
Um pipeline no GitHub Actions executa automaticamente:  
- build com Maven  
- testes unitários  
- geração de imagem Docker  
- deploy em ambiente de teste  

### Autenticação OAuth  
Se o usuário optar por login externo, o fluxo OAuth autoriza o acesso e o InsertCoin converte essas permissões em um JWT interno para uso nos microsserviços.
