# Reconhecimento e Enumeração do Ambiente

## Objetivo

Identificar os dispositivos ativos na rede isolada do laboratório, validar a conectividade entre as máquinas e mapear portas, serviços, versões e informações SMB expostas para subsidiar os testes de autenticação.

---

## Máquinas Identificadas

| Host | Função | Sistema Operacional | Endereço IP (Host-Only) |
| :--- | :--- | :--- | :--- |
| **Auditor / Atacante** | Análise do ambiente e execução das ferramentas de auditoria | Kali Linux | 192.168.56.103 |
| **Alvo (Laboratório)** | Máquina vulnerável utilizada nos testes | Metasploitable 2 | 192.168.56.102 |

### Evidências

- 02-ip-kali.png
- 03-ip-metasploitable.png

---

## Verificação de Conectividade

Foi realizada a validação da comunicação entre as máquinas utilizando testes básicos de rede na rede Host-Only.

**Resultado:** A máquina Kali Linux conseguiu se comunicar com a máquina Metasploitable 2 através da rede Host-Only, confirmando o correto funcionamento da infraestrutura de laboratório.

### Evidência

- 04-conectividade.png

---

## Serviços Identificados

Foi realizada uma análise dos serviços expostos pela máquina Metasploitable 2 utilizando o Nmap.

### Comando Utilizado

nmap -sV -p 20,21,22,23,25,53,67,68,69,80,110,139,161,443,445 192.168.56.102

### Objetivos da Análise

- Identificar portas abertas.
- Verificar quais serviços estavam ativos.
- Identificar versões dos serviços encontrados.

### Resultados Obtidos

| Porta | Serviço | Versão Identificada |
| :--- | :--- | :--- |
| 21 | FTP | vsftpd 2.3.4 |
| 22 | SSH | OpenSSH 4.7p1 |
| 23 | Telnet | Linux telnetd |
| 25 | SMTP | Postfix smtpd |
| 53 | DNS | ISC BIND 9.4.2 |
| 80 | HTTP | Apache httpd 2.2.8 |
| 139 | SMB | Samba smbd 3.X - 4.X |
| 445 | SMB | Samba smbd 3.X - 4.X |

### Observações

Durante a varredura foram identificados diversos serviços ativos na máquina Metasploitable 2. Entre eles destacam-se FTP, SSH, Telnet, HTTP e SMB, frequentemente utilizados em laboratórios de segurança para demonstração de vulnerabilidades e estudo de mecanismos de autenticação.

### Evidência

- 05-servicos-encontrados.png

---

## Enumeração SMB

Para compreender quais informações podem ser obtidas a partir de serviços SMB expostos no ambiente de laboratório, foi realizada uma análise do serviço SMB disponível na máquina Metasploitable 2 utilizando a ferramenta enum4linux.

### Comando Utilizado

enum4linux -a 192.168.56.102 | tee enum4_output.txt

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

A enumeração demonstrou que determinados serviços de rede podem disponibilizar informações úteis durante atividades de inventário, diagnóstico e auditoria em ambientes controlados, além de reforçar a importância da configuração adequada dos serviços SMB para reduzir a exposição indevida de informações.

---

## Evidências

As capturas de tela desta etapa estão armazenadas na pasta:

images/

### Arquivos Utilizados

- 02-ip-kali.png
- 03-ip-metasploitable.png
- 04-conectividade.png
- 05-servicos-encontrados.png
- 15-enumeracao-smb.png

---

## Conclusão

A etapa de reconhecimento e enumeração permitiu identificar os hosts ativos, validar a comunicação pela rede Host-Only, mapear os serviços expostos no Metasploitable 2 e coletar informações do ambiente SMB, fornecendo a base necessária para a condução dos testes de autenticação documentados em testes.md.