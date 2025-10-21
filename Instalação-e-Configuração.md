# Pré-requisitos

### Pré-requisitos

Antes de iniciar a instalação do projeto InsertCoin, é necessário garantir que o ambiente de desenvolvimento contenha os seguintes softwares e dependências instaladas:

## Backend (Java – Microsserviços)

* Java JDK 21+

* Apache Maven 3.8+ (para gerenciamento de build e dependências)

* PostgreSQL 14+ (Banco de Dados relacional utilizado pelo sistema)

* Docker (Para o deploy dos conteiners)

* IDE recomendada: IntelliJ IDEA ou Eclipse para foco na estrutura Maven/MicroServices.

## Frontend (Node.js + Expo)

* Node.js 18+

* Expo CLI (para testar a interface em tempo real)

* Expo Go instalado em dispositivo físico.

* IDE recomendada: VScode é o recomendado.

# Passo a Passo de Instalação

### Clonandos o Repositórios
`git clone https://github.com/insertCoinBr/insertCoin-ecommerce-backend.git`

`git clone https://github.com/insertCoinBr/insertCoin-ecommerce-app.git`

### Configuração do Backend (Java)

1. Abra o repositório na IDE
2. Rode todos os MicroServices (Começe pelo DiscoveryService)

Os microsserviços estarão disponíveis nas portas configuradas em cada módulo (por padrão, 8080, 8081, etc.) Conforme mostrados na pagina [APIs e Integrações](https://github.com/insertCoinBr/insertCoin-ecommerce-backend/wiki/APIs-e-Integra%C3%A7%C3%B5es).

### Configuração do FrontEnd (JavaScript)

1. Abra o repositório na IDE
2. Inicie o Cliente Expo
3. Escaneie o QR Code no console
4. Teste o APP

As telas que não estam linkadas via navigate ainda estão em desenvolvimento, elas serão adicionadas em atualizações futuras.