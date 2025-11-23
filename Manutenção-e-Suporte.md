# Logs de Erros
Todos os logs de erros são encontrados no próprio console da aplicação ou via docker, tanto o BackEnd quanto o FrontEnd. Para interpreta-los basta analisar o problema.

Alguns deles podem ser:

* Erro na chamada das APIs protegidas. Se um usuário sem permissão tentar chamar uma API de admin, é retornado 401 Unauthorized para ele e um erro aparece no console.
* Erro no cadastro dos MicroServices no DiscoveryService, se o DiscoveryService não estiver ligado os outros MicroServices não conseguem se cadastrar.
* Erro no retorno de uma API. Quando o código se deparar com alguma API não mapeada, um erro no console estoura por não existir caminho para a pesquisa.
* Erro na incompatibilidade das portas, algumas portas podem conflitar se alguma configuração das portas for alterada no arquivo **application.properties**

A maioria deles é facil de interpretar pelo próprio console mesmo, a estrutura segue com algo parecido como: Serviço ou Biblioteca seguida do que ela não conseguiu fazer.

# Monitoramento

O monitoramento dos MicroServices pode ser feito de diversas formas:

* Usando o DiscoveryService(EurekaService), sempre que um MicroService iniciar, precisa se cadastrar nele. Assim podemos ver quais serviços estão ativos e operantes naquele momento.

* /actuator/health é um endpoint que pode ser usado para ver a "saúde da API", nele é possível ver quantidade de chamadas feitas, chamadas que deram erro e outros.

# Como Reportar Bugs

Envie qualquer bug ou erro estranho no nosso servidor do Discord na aba de [! - Bugs] ou de [? - Dúvidas]
### Link para o servidor: [InsertCoinBR](https://discord.gg/9tjk8NyuUk)