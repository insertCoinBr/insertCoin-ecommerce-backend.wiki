# Logs de Erros
Todos os logs de erros são encontrados no próprio console da aplicação, tanto o BackEnd quanto o FrontEnd. Para interpreta-los basta analisar o problema.

Alguns deles podem ser:

* Erro na Query do Flyway no repositório de BackEnd, dependendo o nome do arquivo Query, o flyway não consegue achar o arquivo.
* Erro no cadastro dos MicroServices no DiscoveryService, se o DiscoveryService não estiver ligado os outros MicroServices não conseguem se cadastrar.
* Erro no retorno de uma API. Quando o código se deparar com alguma API não mapeada, um erro no console estoura por não existir caminho para a pesquisa.
* Erro na incompatibilidade das portas, algumas portas podem conflitar se alguma configuração das portas for alterada no arquivo **application.properties**

A maioria deles é facil de interpretar pelo próprio console mesmo, a estrutura segue com algo parecido como: Serviço ou Biblioteca seguida do que ela não conseguiu fazer.

# Monitoramento

Todo o monitoramento desses erros pode ser visto na API: http://localhost:8888/actuator

# Como Reportar Bugs

Envie qualquer bug ou erro estranho no nosso servidor do Discord na aba de [! - Bugs] ou de [? - Dúvidas]
### Link para o servidor: [InsertCoinBR](https://discord.gg/9tjk8NyuUk)