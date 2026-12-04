# Recomendações de Mitigação

## Objetivo

Apresentar recomendações de segurança relacionadas aos serviços analisados durante o laboratório, com foco na redução de riscos associados a autenticação fraca, exposição excessiva de serviços e divulgação indevida de informações.

---

## Mitigações para Serviços FTP

### Riscos Observados

Durante o laboratório foi possível identificar a disponibilidade do serviço FTP e validar o funcionamento do mecanismo de autenticação.

### Recomendações

- Utilizar senhas fortes e exclusivas para cada conta.
- Desabilitar contas não utilizadas.
- Restringir o acesso ao serviço apenas aos usuários autorizados.
- Substituir FTP por protocolos mais seguros, como SFTP ou FTPS.
- Monitorar continuamente tentativas de autenticação malsucedidas.
- Implementar políticas de bloqueio temporário após múltiplas tentativas de acesso sem sucesso.

### Benefícios

Essas medidas reduzem significativamente os riscos relacionados ao uso de credenciais fracas e ao tráfego de informações sem proteção adequada.

---

## Mitigações para Aplicações Web

### Riscos Observados

Foi realizada a análise de um formulário de autenticação web, demonstrando a importância da proteção adequada dos mecanismos de login.

### Recomendações

- Implementar políticas de senha robustas.
- Utilizar autenticação multifator sempre que possível.
- Limitar tentativas consecutivas de autenticação.
- Registrar e monitorar eventos de login.
- Utilizar HTTPS para proteger a transmissão de dados.
- Realizar validação adequada das entradas fornecidas pelos usuários.

### Benefícios

Essas medidas ajudam a proteger as credenciais dos usuários e reduzem o risco de acessos não autorizados.

---

## Mitigações para Serviços SMB

### Riscos Observados

O laboratório demonstrou que serviços SMB podem disponibilizar informações relevantes sobre o ambiente quando configurados sem as restrições adequadas.

### Recomendações

- Restringir o compartilhamento apenas aos usuários necessários.
- Revisar permissões de acesso regularmente.
- Desabilitar compartilhamentos não utilizados.
- Limitar a divulgação de informações do ambiente.
- Monitorar acessos aos recursos compartilhados.
- Manter sistemas e serviços atualizados.

### Benefícios

A aplicação dessas medidas reduz a exposição de informações sensíveis e fortalece a proteção dos recursos compartilhados.

---

## Políticas de Senha

### Boas Práticas

- Utilizar senhas longas e difíceis de prever.
- Evitar o uso de informações pessoais.
- Não reutilizar senhas entre diferentes sistemas.
- Alterar credenciais padrão sempre que possível.
- Incentivar o uso de gerenciadores de senhas.

### Exemplo de Senha Forte

```text
A7!mR9#kP2@tL8
```

### Benefícios

Senhas robustas reduzem significativamente os riscos relacionados ao comprometimento de contas e acessos indevidos.

---

## Monitoramento e Auditoria

### Recomendações

- Registrar eventos de autenticação.
- Monitorar tentativas de acesso malsucedidas.
- Revisar logs periodicamente.
- Investigar comportamentos fora do padrão esperado.
- Implementar alertas para atividades suspeitas.

### Benefícios

O monitoramento contínuo permite identificar rapidamente possíveis incidentes de segurança e responder de forma adequada.

---

## Conclusão

Os testes realizados durante o laboratório demonstraram a importância da utilização de mecanismos adequados de autenticação, controle de acesso, monitoramento contínuo e boas práticas de configuração.

A adoção das recomendações apresentadas contribui para a redução dos riscos observados e para o fortalecimento da segurança dos serviços e aplicações analisados.