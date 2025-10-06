# Resumo

Os requisitos não funcionais do sistema Insert Coin estabelecem os padrões de qualidade, desempenho, segurança e usabilidade necessários para garantir uma experiência estável e confiável tanto para os usuários quanto para os administradores da plataforma.

***

# Performance

### Tempo de Resposta:
O sistema deve responder a todas as requisições do usuário em até 2 segundos, considerando operações comuns como login, busca de jogos e visualização do catálogo.

### Tempo Máximo de Transação:
Processos críticos, como a finalização de compras e geração de keys, devem ser concluídos em no máximo 3 segundos após a confirmação do pagamento.

### Benchmarks e Testes de Desempenho:

* O back-end será testado com JMeter e Postman para avaliar throughput e latência sob carga simulada.

* O sistema deverá manter estabilidade com até 500 requisições simultâneas sem degradação perceptível de performance.

### Indicadores de Desempenho Esperados:

| Métrica                               | Valor Esperado | Ferramenta de Medição       |
|---------------------------------------|----------------|----------------------------|
| Tempo médio de resposta (requisições REST) | ≤ 2s           | JMeter                     |
| Tempo de autenticação (login/cadastro) | ≤ 1.5s         | Postman                    |
| Taxa de erros (HTTP 5xx)              | ≤ 0.1%         | Logs de API                |
| Disponibilidade mensal                 | ≥ 99,5%        | Monitoramento de uptime    |


***

# Segurança

A segurança é tratada como requisito de alta prioridade em todos os módulos do Insert Coin, garantindo proteção de dados e confiabilidade das transações.

### Autenticação e Autorização:

* Implementação de autenticação via JWT (JSON Web Token) no back-end Java.

* Controle de permissões baseado em papéis (Usuário / Administrador).

* Sessões expiram automaticamente após período de inatividade configurável (por padrão, 30 minutos).

### Criptografia e Proteção de Dados:

* Senhas são armazenadas de forma criptografada (hash + salt) utilizando o algoritmo BCrypt.

* Comunicação entre front-end e back-end é protegida via HTTPS (TLS 1.3).

* Chaves de jogos e dados sensíveis de pagamento são mascarados antes de qualquer exibição ou transmissão.

### Prevenção de Ameaças:

* Proteção contra ataques SQL Injection e Cross-Site Scripting (XSS).

* Validação de entrada em todas as APIs REST.

* Logs de auditoria para atividades administrativas críticas (como exclusão de jogos ou alteração de keys).

### Backup e Recuperação:

Backup automático diário do banco de dados PostgreSQL.

Políticas de retenção de backup de 30 dias com restauração rápida em caso de falha.

***

# Escalabilidade

Arquitetura Baseada em Microserviços:
O back-end em Java é dividido em microserviços independentes (ex: autenticação, catálogo, pagamentos, fidelidade), facilitando a escalabilidade horizontal.

### Containerização e Deploy:
Cada microserviço pode ser empacotado via Docker, permitindo implantação e orquestração com ferramentas como Kubernetes ou Docker Compose.

### Escalabilidade Horizontal:
Novas instâncias de serviços podem ser adicionadas para atender picos de tráfego sem afetar a disponibilidade.

### Banco de Dados Escalável:
O PostgreSQL está configurado para suportar replicação e cache de leitura, reduzindo a carga nas consultas mais frequentes.

### Capacidade Projetada:

Suporte inicial para 10.000 usuários registrados e 1.000 acessos simultâneos.

Infraestrutura configurável para expansão progressiva conforme crescimento da base de usuários.

***

# Usabilidade

### Design e Estilo Visual:

* Interface totalmente baseada em estética 8-bit retrô, inspirada em consoles clássicos.

* Paleta de cores vibrante, ícones pixelados e animações suaves.

* Tipografia legível em telas de diferentes resoluções.

* Experiência do Usuário (UX):

* Navegação simples e intuitiva com menus bem definidos.

* Feedback visual e sonoro (efeitos 8-bit) para ações importantes, como login, compra e recebimento de key.

* Mensagens de erro e sucesso claras e contextuais.

### Acessibilidade:

* Compatibilidade com dispositivos móveis (via Expo).

* Layout responsivo e adaptável a diferentes tamanhos de tela.

* Contraste e legibilidade otimizados para usuários com deficiência visual leve.

* Compatibilidade e Navegadores Suportados:

* Testes de compatibilidade garantem funcionamento nos principais navegadores: Google Chrome, Mozilla Firefox, Microsoft Edge e Safari.

* Versão mobile funcional e testada em Android e iOS (em ambiente de desenvolvimento Expo).

***

# Confiabilidade e Disponibilidade

Disponibilidade do Sistema:
O sistema deve estar disponível 99,5% do tempo mensal, com manutenção planejada fora dos horários de pico.

### Monitoramento e Logs:

Logs de erro e acesso armazenados em serviço centralizado.

Monitoramento contínuo do uptime e alertas automáticos em caso de falha.

### Recuperação de Falhas:

Implementação de mecanismos de retry e fallback entre microserviços.

Restauração automática de serviços em caso de interrupção via scripts de reinicialização.