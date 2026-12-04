# Recomendações de Mitigação

## Objetivo

Apresentar recomendações práticas de segurança relacionadas aos serviços e mecanismos de autenticação analisados no laboratório, com foco na redução de riscos associados a credenciais fracas, tentativas automatizadas de acesso, exposição excessiva de serviços e divulgação indevida de informações.

---

## Mitigações para Serviços FTP

### Riscos Observados

Durante o laboratório, foi observada a disponibilidade do serviço FTP (vsftpd 2.3.4), a exigência de autenticação e a vulnerabilidade a testes com credenciais previsíveis ou fracas, além do risco inerente ao tráfego de credenciais sem criptografia no FTP tradicional.

### Recomendações

- Utilizar senhas fortes, longas e exclusivas para cada conta.
- Desabilitar ou remover contas não utilizadas e credenciais padrão.
- Restringir o acesso ao serviço apenas a IPs e usuários autorizados (firewall e controle de acesso).
- Substituir o FTP tradicional por protocolos criptografados, como SFTP ou FTPS.
- Monitorar continuamente tentativas de autenticação malsucedidas.
- Implementar bloqueio temporário ou limitação de tentativas (ex.: rate limiting ou fail2ban) após falhas sucessivas de login.

### Benefícios

Essas medidas reduzem o risco de comprometimento via tentativas repetidas de autenticação e protegem as credenciais e dados transferidos na rede.

---

## Mitigações para Aplicações Web

### Riscos Observados

A análise de formulário de autenticação web (DVWA) evidenciou como requisições de login processam credenciais e como tentativas automatizadas podem explorar formulários sem controles anti-automação ou políticas de acesso adequadas.

### Recomendações

- Exigir políticas de senha robustas e bloquear senhas comuns ou previsíveis.
- Adotar autenticação multifator (MFA) sempre que possível.
- Implementar limitação de tentativas de login, bloqueio progressivo, CAPTCHA ou atraso exponencial contra automação.
- Utilizar HTTPS em toda a aplicação para proteger credenciais e sessões em trânsito.
- Registrar, centralizar e monitorar eventos de autenticação (sucessos e falhas).
- Aplicar validação rigorosa de entradas e controles de segurança no lado do servidor.

### Benefícios

Aumentam a resistência contra acessos não autorizados, reduzem o impacto de tentativas automatizadas e elevam a proteção geral da aplicação web.

---

## Mitigações para Serviços SMB

### Riscos Observados

A enumeração com enum4linux e a verificação de compartilhamentos com smbclient demonstraram que serviços SMB mal configurados podem expor informações do ambiente (como nome de host, grupo de trabalho, usuários e compartilhamentos) e permitir acesso quando há credenciais fracas ou permissões amplas.

### Recomendações

- Restringir o acesso aos compartilhamentos apenas a usuários e grupos estritamente necessários (princípio do privilégio mínimo).
- Revisar periodicamente permissões de leitura/escrita e remover compartilhamentos desnecessários.
- Desabilitar ou restringir enumeração anônima/excessiva de informações de rede quando não for necessária.
- Limitar a exposição do serviço SMB à rede interna autorizada, evitando exposição indevida.
- Manter sistemas operacionais e pacotes SMB/Samba atualizados.
- Monitorar acessos a compartilhamentos e falhas de autenticação SMB.

### Benefícios

Reduzem a coleta indevida de informações sobre o ambiente e limitam o alcance de eventuais acessos a recursos de rede.

---

## Políticas de Senha

### Boas Práticas

- Utilizar senhas longas e difíceis de prever, combinando variedade de caracteres.
- Evitar senhas baseadas em palavras comuns, sequências óbvias ou informações pessoais/organizacionais.
- Não reutilizar a mesma senha entre diferentes serviços ou sistemas.
- Alterar imediatamente credenciais padrão após implantação.
- Adotar gerenciadores de senhas para criação e armazenamento seguro.

### Exemplo de Senha Forte

A7!mR9#kP2@tL8

### Benefícios

Senhas fortes reduzem drasticamente a eficácia de ataques baseados em listas comuns, força bruta e password spraying.

---

## Monitoramento e Auditoria

### Recomendações

- Registrar eventos de autenticação (bem-sucedidos e malsucedidos) com data, hora, origem e usuário.
- Monitorar picos de falhas de login e tentativas de acesso a serviços sensíveis.
- Revisar logs periodicamente e correlacionar eventos de rede e aplicação.
- Configurar alertas para comportamentos anômalos ou fora do horário/padrão esperado.

### Benefícios

Permitem detecção mais rápida de atividades suspeitas, apoio à investigação de incidentes e melhoria contínua das defesas.

---

## Conclusão

O laboratório reforçou que a segurança de autenticação depende de um conjunto de camadas: credenciais fortes, proteção de canais e formulários, controle rigoroso de acessos e compartilhamentos, limitação de tentativas automatizadas e monitoramento contínuo.

A aplicação dessas medidas em ambientes reais ajuda a fechar as brechas exploradas nos cenários simulados e consolida uma postura defensiva mais madura.