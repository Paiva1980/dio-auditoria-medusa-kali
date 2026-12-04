# Configuração do Ambiente

## Objetivo

Preparar um ambiente de laboratório isolado para estudo de mecanismos de autenticação utilizando Kali Linux, Medusa e Metasploitable 2.

---

## Máquinas Virtuais

### Kali Linux

Função:

Máquina de auditoria utilizada para execução das ferramentas de segurança e análise dos serviços disponíveis na rede.

### Metasploitable 2

Função:

Máquina vulnerável utilizada para fins educacionais e simulação de cenários de teste.

---

## Ambiente de Virtualização

Software utilizado:

- Oracle VirtualBox

---

## Configuração de Rede

Tipo de rede:

- Host-Only Adapter

Finalidade:

Permitir a comunicação entre as máquinas virtuais em ambiente isolado, sem exposição à Internet.

---

## Estrutura do Laboratório

```text
Kali Linux
      │
      │
      ▼
Host-Only Network
      ▲
      │
      │
Metasploitable 2
```

---

## Evidências

As imagens relacionadas à configuração do laboratório serão armazenadas na pasta:

```text
images/
```

Exemplos:

- 01-virtualbox.png
- 02-ip-kali.png
- 03-ip-metasploitable.png

---

## Resultado Esperado

Com o ambiente configurado corretamente, as duas máquinas devem conseguir se comunicar através da rede Host-Only, permitindo a realização dos testes previstos no laboratório.