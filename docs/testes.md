# Testes Realizados

## Objetivo

Realizar a análise dos serviços disponíveis na máquina Metasploitable para compreender os recursos expostos no ambiente de laboratório e estudar a utilização da ferramenta Medusa em cenários de auditoria de autenticação.

---

## Descoberta de Serviços

Foi realizada uma análise dos serviços expostos pela máquina Metasploitable utilizando o Nmap.

### Comando utilizado

```bash
nmap -sV -p 20,21,22,23,25,53,67,68,69,80,110,139,161,443,445 192.168.56.102
```

### Objetivos da análise

- Identificar portas abertas.
- Verificar quais serviços estavam ativos.
- Identificar versões dos serviços encontrados.

### Resultados Obtidos

| Porta | Serviço | Versão Identificada |
|---------|----------|----------|
| 21 | FTP | vsftpd 2.3.4 |
| 22 | SSH | OpenSSH 4.7p1 |
| 23 | Telnet | Linux telnetd |
| 25 | SMTP | Postfix smtpd |
| 53 | DNS | ISC BIND 9.4.2 |
| 80 | HTTP | Apache httpd 2.2.8 |
| 139 | SMB | Samba smbd 3.X - 4.X |
| 445 | SMB | Samba smbd 3.X - 4.X |

### Observações

Durante a varredura foram identificados diversos serviços ativos na máquina Metasploitable. Entre eles destacam-se FTP, SSH, Telnet, HTTP e SMB, frequentemente utilizados em laboratórios de segurança para demonstração de vulnerabilidades e estudo de mecanismos de autenticação.

### Evidência

- 05-servicos-encontrados.png

---

## Estudo da Ferramenta Medusa

### Descrição

O Medusa é uma ferramenta utilizada para auditoria de mecanismos de autenticação em ambientes controlados. Seu principal objetivo é auxiliar na avaliação de credenciais e demonstrar os riscos associados ao uso de senhas fracas.

### Protocolos Suportados

Entre os protocolos suportados pela ferramenta estão:

- FTP
- HTTP
- SMB
- SSH
- Telnet
- POP3
- IMAP
- MySQL

### Aplicação no Laboratório

Neste projeto, a ferramenta foi estudada como recurso de auditoria para análise dos mecanismos de autenticação presentes nos serviços identificados durante a fase de reconhecimento.

### Comandos Utilizados

```bash
medusa -h
```

### Objetivos

- Compreender o funcionamento de ferramentas de auditoria de autenticação.
- Identificar riscos relacionados ao uso de credenciais fracas.
- Demonstrar a importância de políticas de senha robustas.
- Estudar mecanismos de mitigação contra tentativas automatizadas de autenticação.

### Evidência

- 06-medusa-ajuda.png

### Observações

A análise da ferramenta permitiu compreender seu papel em avaliações de segurança realizadas em ambientes controlados de laboratório.

---

## Teste de Conectividade FTP

### Objetivo

Validar a disponibilidade do serviço FTP identificado durante a etapa de reconhecimento.

### Procedimento

Foi realizada uma conexão ao servidor FTP da máquina Metasploitable para verificar seu funcionamento e observar seu comportamento de autenticação.

### Comandos Utilizados

```bash
ftp 192.168.56.102
```

### Resultado

A conexão foi estabelecida com sucesso com o servidor FTP.

Informações observadas:

- Serviço FTP ativo.
- Servidor identificado como vsftpd 2.3.4.
- Solicitação de autenticação ao conectar.
- Tentativa de acesso utilizando credenciais de teste não autorizada.

### Evidência

- 07-teste-ftp.png

### Observações

O comportamento observado demonstra que o serviço exige credenciais válidas para permitir acesso aos recursos disponibilizados pelo servidor.

### Conclusão do Teste

O teste confirmou a disponibilidade do serviço FTP e permitiu observar o mecanismo de autenticação implementado na máquina Metasploitable.

---

## Criação de Wordlist de Usuários

### Objetivo

Criar uma lista simples de usuários para utilização em atividades educacionais relacionadas ao estudo de mecanismos de autenticação em ambiente controlado.

### Procedimento

Foram criados dois arquivos, um chamado 'users.txt' e outro chamado
'smb_users.txt', contendo exemplos de nomes de usuários comuns em laboratórios de segurança e ambientes de demonstração.

### Comandos Utilizados

```bash
echo -e "user\nmsfadmin\nadmin\nroot\nwelcome123\npasswd" > users.txt

echo -e "user\nmsfadmin\nadmin\nroot\nwelcome123\npasswd" > smb_users.txt
```

### Arquivos criados

```text
users.txt
smb_users.txt
```

Conteúdo utilizado:

```text
user
msfadmin
admin
root
welcome123
passwd
```

### Evidência

- 08-wordlist-usuarios.png

### Observações

A criação de listas personalizadas permitiu compreender como informações relacionadas a usuários podem ser organizadas para fins de estudo dos mecanismos de autenticação presentes em diferentes serviços.

### Conclusão

A atividade possibilitou compreender a estrutura básica de uma wordlist de usuários e sua utilização em cenários controlados de laboratório.

---

## Criação de Wordlist de Senhas

### Objetivo

Criar uma lista simples de senhas para utilização em atividades educacionais relacionadas à avaliação de mecanismos de autenticação.

### Procedimento

Foram criados dois arquivos, um chamado 'pass.txt' e outro chamado
'senhas_spray.txt', contendo exemplos de senhas frequentemente utilizadas em demonstrações e laboratórios de segurança.

### Comandos Utilizados

```bash
echo -e "123456\npassword\nqwerty\nmsfadmin\nwelcome123\nadmin" > pass.txt

echo -e "123456\npassword\nqwerty\nmsfadmin\nwelcome123\nadmin" > senhas_spray.txt
```

### Arquivos criados

```text
pass.txt
senhas_spray.txt
```

Conteúdo utilizado:

```text
123456
password
qwerty
msfadmin
welcome123
admin
```

### Evidência

- 09-wordlist-senhas.png

### Observações

A atividade demonstrou como listas de senhas podem ser organizadas e utilizadas em estudos relacionados à autenticação e à conscientização sobre o uso de credenciais seguras.

### Conclusão

A criação da wordlist reforçou a importância da adoção de senhas fortes e da implementação de políticas de segurança capazes de reduzir riscos associados ao uso de credenciais previsíveis.

---

## Avaliação de Autenticação do Serviço FTP

### Objetivo

Avaliar o comportamento do mecanismo de autenticação do serviço FTP da máquina Metasploitable utilizando as listas de usuários e senhas criadas durante o laboratório.

### Ambiente

- Kali Linux
- Metasploitable 2
- Serviço FTP (vsftpd 2.3.4)
- Ferramenta Medusa

### Recursos Utilizados

Arquivos utilizados durante o teste:

```text
wordlists/users.txt
wordlists/pass.txt
```

### Comandos Utilizados

```bash
medusa -h 192.168.56.102 -U users.txt -P pass.txt -M ftp -t 6 
```

### Resultado Obtido

Durante o processo de avaliação foi identificado um conjunto de credenciais válidas para autenticação no serviço FTP.

O resultado demonstrou que credenciais previsíveis ou fracas podem representar riscos significativos para a segurança de serviços expostos na rede.

### Evidência

- 10-avaliacao-ftp.png

### Validação da Autenticação

Após a identificação das credenciais válidas, foi realizada uma autenticação manual diretamente no serviço FTP para confirmação do resultado obtido.

### Comandos Utilizados

```bash
ftp 192.168.56.102
Connected to 192.168.56.102.
220 (vsFTPd 2.3.4)
Name (192.168.56.102:claudio): msfadmin
331 Please specify the password.
Password: 
230 Login successful.
Remote system type is UNIX.
Using binary mode to transfer files.
ftp> 
```

### Resultado da Validação

A autenticação foi concluída com sucesso, confirmando que as credenciais identificadas durante a avaliação eram válidas para acesso ao serviço FTP.

Informações observadas:

- Conexão estabelecida com sucesso.
- Autenticação concluída com êxito.
- Acesso autorizado ao serviço FTP.
- Funcionamento normal do servidor após o login.

### Evidência

- 11-validacao-login-ftp.png

### Observações

O resultado reforça a importância da adoção de políticas de senha robustas e do monitoramento contínuo dos serviços de autenticação expostos na rede.

### Conclusão

A atividade permitiu compreender os riscos associados à utilização de credenciais fracas e demonstrou a importância da implementação de mecanismos de proteção contra acessos indevidos.

---

## Análise do Formulário de Autenticação Web (DVWA)

### Objetivo

Compreender o funcionamento do mecanismo de autenticação da aplicação DVWA e observar como os dados são transmitidos durante uma tentativa de login.

### Ambiente

- Kali Linux
- DVWA (Damn Vulnerable Web Application)
- Navegador Firefox
- Ferramenta Medusa
- Ferramentas de inspeção de rede do navegador

### Procedimento

Foi realizada uma análise do formulário de autenticação da aplicação DVWA utilizando as ferramentas de desenvolvedor do navegador para identificar os parâmetros enviados durante o processo de login.

Posteriormente, foi realizado um estudo controlado dos mecanismos de autenticação da aplicação utilizando listas de usuários e senhas criadas para o laboratório.

### Comandos Utilizados

Foi realizado o acesso via navegador utilizando o endereço:

```text
http://192.168.56.102/dvwa/login.php
```

No primeiro teste não foi possível realizar o acesso por não ter os dados de login. Já no segundo teste, após a utilização do comando:

```bash
medusa -h 192.168.56.102 -U users.txt -P pass.txt -M http \                   
-m PAGE:'/dvwa/login.php' \
-m FORM:'username=^USER^&password=^PASS^&Login=Login' \
-m 'FAIL=Login failed' -t 6
```

Foi possível realizar o acesso com os dados de login.


### Resultado

Foi possível identificar os parâmetros utilizados pelo formulário de autenticação e compreender como as informações são transmitidas entre cliente e servidor.

Parâmetros observados:

```text
username
password
Login
```

A análise permitiu compreender a estrutura básica utilizada por aplicações web para processar credenciais fornecidas pelos usuários.

### Evidência

- 12-dvwa-login-form.png
- 13-dvwa-estudo-autenticacao.png

### Observações

A atividade demonstrou a importância de mecanismos de proteção para formulários de autenticação web, incluindo validação adequada das credenciais, monitoramento de tentativas de acesso e utilização de controles de segurança adicionais.

### Validação da Autenticação

Após a análise do formulário e a identificação das combinações avaliadas no laboratório, foi realizada uma validação manual diretamente na aplicação DVWA.

### Resultado da Validação

Foi possível validar manualmente uma das combinações identificadas durante o estudo da autenticação da aplicação.

A autenticação foi processada com sucesso e o acesso à página principal do DVWA foi concedido.

Informações observadas:

- A aplicação processou corretamente as credenciais fornecidas.
- O acesso à área principal da aplicação foi concedido.
- Nem todas as combinações avaliadas produziram o mesmo resultado.
- A validação manual permitiu confirmar o comportamento real do mecanismo de autenticação.

### Evidência

- 14-dvwa-validacao-login.png

### Observações

A atividade demonstrou a importância de validar manualmente os resultados obtidos durante análises de autenticação, permitindo confirmar o comportamento efetivo da aplicação em ambiente controlado.

### Conclusão da Validação

O teste permitiu compreender melhor o funcionamento do processo de autenticação da aplicação DVWA e reforçou a importância da utilização de credenciais adequadas e de mecanismos de proteção para aplicações web.

### Conclusão

O estudo permitiu compreender o funcionamento básico de mecanismos de autenticação web e reforçou a importância da adoção de boas práticas de segurança para proteção de aplicações expostas à rede.

---

## Enumeração e Avaliação de Autenticação SMB

### Objetivo

Compreender quais informações podem ser obtidas a partir de serviços SMB expostos em um ambiente de laboratório controlado.

### Ambiente

- Kali Linux
- Metasploitable 2
- Serviço SMB
- Ferramenta enum4linux
- Medusa

### Procedimento

Foi realizada uma análise do serviço SMB disponível na máquina Metasploitable utilizando a ferramenta enum4linux.

### Comandos Utilizados

```bash
enum4linux -a 192.168.56.102 | tee enum4_output.txt  
```

### Resultado

Durante a análise foi possível identificar informações relacionadas ao ambiente SMB, incluindo:

- Nome do host.
- Grupo de trabalho (WORKGROUP).
- Serviços de rede disponíveis.
- Informações de compartilhamento.
- Estrutura básica do ambiente SMB.

### Evidência

- 15-enumeracao-smb.png

### Observações

A enumeração demonstrou que determinados serviços de rede podem disponibilizar informações úteis para administradores e profissionais de segurança durante atividades de inventário, diagnóstico e auditoria de ambientes controlados.

Também foi possível compreender a importância da configuração adequada dos serviços SMB para reduzir a exposição indevida de informações.


### Conclusão

A atividade permitiu compreender como informações relacionadas a serviços SMB podem ser identificadas e analisadas em ambientes de laboratório, reforçando a importância da aplicação de boas práticas de configuração e monitoramento.

---

### Avaliação de Autenticação

Após a etapa de enumeração foi realizado um estudo controlado dos mecanismos de autenticação do serviço SMB utilizando listas de usuários e senhas criadas especificamente para o laboratório.

### Comandos Utilizados

```bash
medusa -h 192.168.56.102 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50 
```

### Resultado

Foi possível validar a existência de credenciais funcionais no ambiente SMB.

A atividade permitiu compreender os riscos associados à utilização de credenciais previsíveis e demonstrou a importância da adoção de mecanismos adequados de proteção.

### Evidência

- 16-avaliacao-smb.png

### Validação de Acesso SMB

Após a validação da autenticação no serviço SMB, foi realizada uma verificação dos compartilhamentos disponibilizados pelo servidor.

### Comandos Utilizados

```bash
smbclient -L //192.168.56.102 -U msfadmin
```

### Resultado da Validação

Foi possível autenticar com sucesso e listar os recursos compartilhados disponibilizados pelo ambiente SMB.

Informações observadas:

- Compartilhamentos de disco identificados.
- Compartilhamentos administrativos identificados.
- Informações do grupo de trabalho disponíveis.
- Serviço respondeu corretamente às requisições realizadas após a autenticação.

### Evidência

- 17-validacao-smb-shares.png

### Observações

A atividade demonstrou como a validação de autenticação pode ser complementada pela verificação dos recursos disponibilizados por um serviço de compartilhamento de arquivos.

A análise permitiu compreender a importância da configuração adequada dos compartilhamentos e do controle de acesso aos recursos disponibilizados na rede.

### Conclusão

A atividade permitiu compreender o funcionamento básico dos mecanismos de autenticação SMB e a importância da implementação de controles de segurança para proteção dos serviços de rede.


## Ferramentas Utilizadas

- Kali Linux
- Nmap
- Cliente FTP
- Medusa
- VirtualBox
- enum4linux
- DVWA
- smbclient

---

## Evidências

Todas as capturas de tela desta etapa foram armazenadas na pasta:

```text
images/
```

### Arquivos Utilizados

- 05-servicos-encontrados.png
- 06-medusa-ajuda.png
- 07-teste-ftp.png
- 08-wordlist-usuarios.png
- 09-wordlist-senhas.png
- 10-avaliacao-ftp.png
- 11-validacao-login-ftp.png
- 12-dvwa-login-form.png
- 13-dvwa-estudo-autenticacao.png
- 14-dvwa-validacao-login.png
- 15-enumeracao-smb.png
- 16-avaliacao-smb.png
- 17-validacao-smb-shares.png

---

## Conclusão Geral

O laboratório permitiu compreender diferentes aspectos relacionados à autenticação em serviços de rede e aplicações web utilizando um ambiente controlado composto por Kali Linux, Metasploitable 2 e DVWA.

Durante as atividades foram identificados serviços expostos, estudado o funcionamento da ferramenta Medusa, criadas wordlists personalizadas e analisados mecanismos de autenticação em serviços FTP, SMB e na aplicação DVWA, além da validação prática dos resultados observados.

Os testes realizados reforçaram a importância da utilização de credenciais robustas, do monitoramento contínuo dos serviços, da adoção de políticas de segurança adequadas e da implementação de mecanismos de proteção contra tentativas automatizadas de autenticação.
