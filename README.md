# Laboratório de Auditoria com Kali Linux e Medusa

## Descrição

Este projeto foi desenvolvido como parte do desafio final da formação Santander | Cibersegurança do Zero à Prática (Digital Innovation One - DIO), com o objetivo de estudar mecanismos de autenticação, compreender os riscos associados a credenciais fracas e praticar medidas de mitigação em um ambiente controlado.

Foram utilizados Kali Linux, Medusa, Metasploitable 2 e DVWA em uma rede virtual isolada no VirtualBox, cobrindo reconhecimento, enumeração, testes de autenticação (FTP, formulário web e SMB), validação manual de acessos e recomendações de defesa.

Aviso: Este laboratório foi executado exclusivamente em ambiente virtualizado e controlado para fins educacionais e de auditoria de segurança.

## Objetivos

- Compreender conceitos de força bruta e password spraying em serviços de autenticação.
- Utilizar o Kali Linux e o Medusa em cenários práticos de auditoria.
- Realizar reconhecimento de portas/serviços (Nmap) e enumeração de rede/SMB (enum4linux).
- Validar manualmente os resultados obtidos e propor recomendações de mitigação e hardening.
- Documentar e versionar todo o processo técnico de forma estruturada no GitHub.

## Ambiente e Ferramentas

- Kali Linux (192.168.56.103): Máquina de auditoria e análise
- Metasploitable 2 (192.168.56.102): Máquina alvo vulnerável e hospedagem do DVWA
- VirtualBox: Plataforma de virtualização com rede Host-Only isolada
- Nmap e enum4linux: Descoberta de serviços e enumeração SMB
- Medusa: Ferramenta de auditoria de autenticação (FTP, HTTP/DVWA e SMB)
- Cliente FTP, navegador e smbclient: Validação manual de acessos e compartilhamentos

## Estrutura do Projeto

```text
dio-auditoria-medusa-kali/
│
├── README.md
├── docs/
│   ├── ambiente.md
│   ├── reconhecimento.md
│   ├── testes.md
│   └── mitigacoes.md
├── wordlists/
│   ├── users.txt
│   ├── smb_users.txt
│   ├── pass.txt
│   └── senhas_spray.txt
└── images/
```

## Documentação

- [Configuração do Ambiente](docs/ambiente.md): Configuração das máquinas virtuais e da rede Host-Only no VirtualBox.
- [Reconhecimento e Enumeração](docs/reconhecimento.md): Identificação de hosts, conectividade, varredura de serviços e enumeração SMB.
- [Testes Realizados](docs/testes.md): Execução dos cenários de teste (FTP, DVWA e SMB), comandos, wordlists e validação manual.
- [Recomendações de Mitigação](docs/mitigacoes.md): Recomendações de defesa, hardening, políticas de senha e monitoramento.

## Evidências e Wordlists

- As capturas de tela de cada etapa estão armazenadas na pasta images/.
- As listas de usuários e senhas utilizadas nos testes estão na pasta wordlists/.

## Conclusão

Este laboratório permitiu consolidar conhecimentos práticos sobre segurança da informação, falhas comuns de autenticação e medidas de mitigação, além de estruturar uma documentação técnica clara e rastreável no GitHub.