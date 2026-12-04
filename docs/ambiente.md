# Configuração do Ambiente

## Objetivo

Preparar um ambiente de laboratório virtualizado e isolado para estudo de mecanismos de autenticação, avaliação de riscos associados a credenciais fracas e prática de medidas de mitigação utilizando Kali Linux, Medusa, Metasploitable 2 e DVWA.

---

## Máquinas Virtuais

### Kali Linux

- **Função:** Máquina de auditoria e análise utilizada para reconhecimento de rede, enumeração e execução das ferramentas de teste (Nmap, enum4linux e Medusa).
- **Endereço IP (Host-Only):** 192.168.56.103

### Metasploitable 2

- **Função:** Máquina virtual vulnerável utilizada para fins educacionais e simulação de cenários de teste, incluindo serviços de rede e a aplicação web DVWA (Damn Vulnerable Web Application).
- **Endereço IP (Host-Only):** 192.168.56.102

---

## Ambiente de Virtualização

- **Software utilizado:** Oracle VirtualBox
- **Escopo:** Duas máquinas virtuais configuradas em rede isolada para execução controlada das atividades de laboratório.

---

## Configuração de Rede

- **Tipo de rede:** Host-Only Adapter (rede interna do host)
- **Finalidade:** Permitir a comunicação direta entre o Kali Linux e o Metasploitable 2 em ambiente controlado, evitando exposição direta à Internet durante os testes.

---

## Estrutura do Laboratório

Kali Linux (192.168.56.103)
      │
      │
      ▼
Host-Only Network (VirtualBox)
      ▲
      │
      │
Metasploitable 2 (192.168.56.102)

---

## Evidências

As capturas de tela desta etapa estão armazenadas na pasta images/:

- 01-virtualbox.png
- 02-ip-kali.png
- 03-ip-metasploitable.png

---

## Resultado Esperado

Com o ambiente configurado corretamente e a rede Host-Only ativa, o Kali Linux e o Metasploitable 2 conseguem se comunicar entre si, fornecendo a base isolada e segura necessária para as etapas de reconhecimento (reconhecimento.md) e testes de autenticação (testes.md).