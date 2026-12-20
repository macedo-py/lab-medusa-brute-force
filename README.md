# Simulação de Ataques de Força Bruta com Kali Linux e Medusa

Projeto prático desenvolvido para o desafio da DIO com o objetivo de configurar um ambiente controlado de laboratório, simular ataques de força bruta e *password spraying* utilizando a ferramenta **Medusa** no **Kali Linux**, e documentar medidas de prevenção e mitigação.

**Aviso Legal e Ético:** Todos os testes e exemplos deste repositório foram realizados exclusivamente em um ambiente virtual isolado e autorizado (VirtualBox — Rede Interna / Host-Only). Nunca execute testes de intrusão ou força bruta contra sistemas sem autorização explícita.

## Objetivos
- Configurar duas máquinas virtuais em rede isolada no VirtualBox (**Kali Linux** e **Metasploitable 2**).
- Validar conectividade e descobrir serviços ativos com **Nmap**.
- Executar testes controlados de autenticação utilizando **Medusa** em serviços como **FTP**, **SMB** e **Web (DVWA)**.
- Propor medidas práticas de mitigação e *hardening*.

## Ambiente de Laboratório

- **Virtualizador:** Oracle VirtualBox
- **Rede:** Rede isolada sem exposição externa (`Host-Only` / `Rede Interna`)
- **Máquina Atacante:** Kali Linux (`192.168.56.4`)
- **Máquina Alvo:** Metasploitable 2 (`192.168.56.10`)

### Configuração e validação de conectividade

**No Kali Linux:**
```bash
ip addr show eth0
ping -c 3 192.168.56.10
```

## Evidências de Execução

- **Conectividade com o alvo:**
  ![Teste de conectividade com ping](images/01-ping-metasploitable.png)

- **Enumeração de portas e versões:**
  ![Scan Nmap no Metasploitable 2](images/02-nmap-scan.png)

## Wordlists Utilizadas

Os arquivos de teste ficam na pasta `wordlists/` do repositório:

- `wordlists/users.txt`: lista de usuários para testes controlados de autenticação.
- `wordlists/passwords.txt`: lista de senhas comuns/fracas para validação em laboratório.

- **Lista de usuários:**
  ![Wordlist de usuários](images/01-wordlist-users.png)

- **Lista de senhas:**
  ![Wordlist de senhas](images/02-wordlist-password.png)
