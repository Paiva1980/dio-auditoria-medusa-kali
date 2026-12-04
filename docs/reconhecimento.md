# Reconhecimento do Ambiente

## Objetivo

Identificar os dispositivos ativos na rede de laboratório e compreender quais serviços estão disponíveis para estudo.

---

## Máquinas Identificadas

### Kali Linux

Função:

Máquina responsável pela análise do ambiente e execução das ferramentas de auditoria.

IP: 

192.168.56.103

### Metasploitable 2

Função:

Máquina vulnerável utilizada nos testes.

IP: 

192.168.56.102

### Evidências

- 02-ip-kali.png
- 03-ip-metasploitable.png

---

## Verificação de Conectividade

Foi realizada a validação da comunicação entre as máquinas utilizando testes básicos de rede.

Resultado:

A máquina Kali Linux conseguiu se comunicar com a máquina Metasploitable através da rede Host-Only, confirmando o correto funcionamento da infraestrutura de laboratório.

### Evidência

- 04-conectividade.png

---

## Serviços Identificados

| Serviço | Porta | Observação |
|----------|----------|----------|
| FTP | 21 | A preencher |
| SSH | 22 | A preencher |
| HTTP | 80 | A preencher |
| SMB | 139 | A preencher |
| SMB | 445 | A preencher |

---

## Evidências

As imagens desta etapa serão armazenadas na pasta:

```text
images/
```

Exemplos:

- 02-ip-kali.png
- 03-ip-metasploitable.png
- 04-servicos-encontrados.png

---

## Conclusão

A etapa de reconhecimento permitiu identificar os hosts disponíveis na rede e os serviços expostos pela máquina de laboratório, fornecendo uma visão geral do ambiente para os testes posteriores.