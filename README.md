# Laboratório de Auditoria com Kali Linux e Medusa

## Descrição

Este projeto foi desenvolvido como parte do desafio da Digital Innovation One (DIO) com o objetivo de estudar mecanismos de autenticação e compreender os riscos associados a credenciais fracas em ambientes controlados.

Foram utilizados o Kali Linux, a ferramenta Medusa e a máquina vulnerável Metasploitable 2 em uma rede virtual isolada no VirtualBox, com foco na análise de serviços e em medidas de prevenção.

> **Aviso:** Este laboratório foi executado exclusivamente em ambiente virtualizado e controlado para fins educacionais e de auditoria de segurança.

## Objetivos

- Compreender conceitos de força bruta e *password spraying* em serviços de autenticação.
- Utilizar o Kali Linux e o Medusa em cenários práticos de auditoria.
- Realizar reconhecimento e análise de serviços expostos no ambiente de laboratório.
- Documentar comandos, wordlists, validações e recomendações de mitigação.
- Publicar e versionar a documentação técnica no GitHub.

## Ambiente Utilizado

| Componente | Função |
|-----------|---------|
| Kali Linux | Máquina de auditoria |
| Metasploitable 2 | Máquina alvo vulnerável |
| VirtualBox | Plataforma de virtualização |
| Medusa | Ferramenta de teste de autenticação |

## Estrutura do Projeto

```text
dio-medusa-kali/
│
├── README.md
├── docs/
│   ├── ambiente.md
│   ├── reconhecimento.md
│   ├── testes.md
│   └── mitigacoes.md
├── images/
└── wordlists/
```

## Documentação

- [docs/ambiente.md](docs/ambiente.md): configuração das máquinas virtuais e da rede no VirtualBox.
- [docs/reconhecimento.md](docs/reconhecimento.md): identificação de hosts, conectividade e serviços ativos.
- [docs/testes.md](docs/testes.md): execução dos cenários de teste (FTP, DVWA e SMB), comandos e validação de acessos.
- [docs/mitigacoes.md](docs/mitigacoes.md): recomendações de defesa, hardening e boas práticas de autenticação.

## Evidências

As imagens e capturas de tela utilizadas durante o projeto estão armazenadas na pasta `images`.

## Conclusão

Este laboratório permitiu consolidar conhecimentos práticos sobre segurança da informação, falhas comuns de autenticação e medidas de mitigação, além de estruturar a documentação técnica no GitHub.