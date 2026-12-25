# 🔐 Simulando um Ataque de Força Bruta com Medusa e Kali Linux

> Projeto prático do desafio da **DIO** — auditoria de autenticação em ambiente controlado, usando **Kali Linux**, a ferramenta **Medusa** e máquinas vulneráveis isoladas (**Metasploitable 2** e **DVWA**).

![Kali Linux](https://img.shields.io/badge/Kali%20Linux-557C94?logo=kalilinux&logoColor=white)
![Medusa](https://img.shields.io/badge/Medusa-brute--force-red)
![VirtualBox](https://img.shields.io/badge/VirtualBox-183A61?logo=virtualbox&logoColor=white)
![Status](https://img.shields.io/badge/status-concluído-brightgreen)

---

## ⚠️ Aviso ético e legal

Todos os testes deste repositório foram executados **exclusivamente em um laboratório próprio e isolado**, em máquinas virtuais que **eu mesmo** instalei, em rede **host-only** sem acesso à internet, e com **autorização total** por serem meus próprios sistemas.

Realizar ataques de força bruta, enumeração ou qualquer teste de intrusão contra sistemas de terceiros **sem autorização formal por escrito é crime** (no Brasil, Lei 12.737/2012 — "Lei Carolina Dieckmann", e Lei 14.155/2021). O objetivo aqui é **educacional e defensivo**: entender como o ataque funciona para saber como se proteger dele.

---

## 📑 Sumário

1. [Conceitos](#-1-conceitos)
2. [Ferramentas](#-2-ferramentas)
3. [Arquitetura do laboratório](#-3-arquitetura-do-laboratório)
4. [Configuração do ambiente](#-4-configuração-do-ambiente)
5. [Reconhecimento](#-5-reconhecimento-nmap--enum4linux)
6. [Ataques simulados](#-6-ataques-simulados)
7. [Wordlists](#-7-wordlists)
8. [Medidas de mitigação](#-8-medidas-de-mitigação)
9. [Aprendizados](#-9-aprendizados)
10. [Referências](#-10-referências)

---

## 🧠 1. Conceitos

**Ataque de força bruta** é a tentativa de descobrir uma senha testando muitas combinações até acertar. Existem variações importantes:

| Técnica | Como funciona | Observação |
|---|---|---|
| **Força bruta pura** | Testa todas as combinações possíveis de caracteres | Lento; inviável contra senhas longas |
| **Ataque de dicionário** | Testa senhas de uma lista (wordlist) | O mais usado na prática |
| **Password spraying** | Poucas senhas comuns contra **muitas** contas | Evita o bloqueio por tentativas |
| **Credential stuffing** | Reutiliza credenciais já vazadas em outros serviços | Explora reuso de senha |

Outra distinção central do módulo:

- **Ataque online** — tenta autenticar direto no serviço em execução (FTP, SMB, formulário web). É mais lento e pode ser barrado por bloqueio de tentativas. É o que o **Medusa, Hydra, Ncrack e Patator** fazem.
- **Ataque offline** — trabalha sobre **hashes** já obtidos, sem falar com o serviço, e por isso é muito mais rápido. É o que o **John the Ripper** e o **Hashcat** fazem.

---

## 🛠️ 2. Ferramentas

Todas já vêm pré-instaladas no Kali Linux.

| Ferramenta | Função |
|---|---|
| **Medusa** | Auditoria de login paralela em vários serviços de rede (foco deste projeto) |
| **Hydra** | Alternativa ao Medusa para brute force em serviços de rede |
| **Ncrack** | Auditoria de credenciais em serviços de rede |
| **Patator** | Ferramenta modular de teste de autenticação |
| **John the Ripper** | Quebra de senhas a partir de hashes (ataque offline) |
| **WPScan** | Busca de vulnerabilidades em sites WordPress |
| **Nmap** | Varredura de portas e serviços |
| **enum4linux** | Enumeração de usuários e compartilhamentos SMB |

### Por que Medusa?

O Medusa é **modular, estável e paralelo** (testa vários alvos/logins ao mesmo tempo). Sintaxe geral:

```bash
medusa -h <alvo> -u <usuário> -P <wordlist> -M <módulo>
```

| Flag | Significado |
|---|---|
| `-h` | Host alvo (ou `-H` para lista de hosts) |
| `-u` | Usuário único (ou `-U` para lista de usuários) |
| `-p` | Senha única (ou `-P` para wordlist de senhas) |
| `-M` | Módulo do serviço (`ftp`, `smbnt`, `http`, `ssh`...) |
| `-t` | Número de threads paralelas |
| `-n` | Porta (se for diferente da padrão) |
| `-f` | Para no primeiro login válido encontrado |

---

## 🧩 3. Arquitetura do laboratório

```
┌─────────────────────────┐        Rede Host-Only        ┌─────────────────────────┐
│      KALI LINUX         │   (VirtualBox - sem internet) │     METASPLOITABLE 2    │
│      (Atacante)         │◄────────────────────────────►│     (Alvo vulnerável)   │
│                         │                               │                         │
│  Medusa / Nmap /        │                               │  FTP (21) · SMB (139/   │
│  enum4linux             │                               │  445) · DVWA (HTTP 80)  │
│  IP: 192.168.56.10      │                               │  IP: 192.168.56.20      │
└─────────────────────────┘                               └─────────────────────────┘
```

> Os IPs acima são exemplos — ajuste para os que aparecerem no seu `ip a`.
> O **DVWA já vem incluído** no Metasploitable 2 (acesse `http://<ip-do-alvo>/dvwa`).

---

## ⚙️ 4. Configuração do ambiente

**Softwares usados:**
- Oracle VirtualBox
- Kali Linux (imagem pré-configurada para VirtualBox — login padrão `kali` / `kali`)
- Metasploitable 2 (login padrão `msfadmin` / `msfadmin`)

**Passos:**

1. Importar/criar as duas VMs no VirtualBox.
2. Em cada VM: **Configurações → Rede → Placa 1 → "Rede somente hospedeiro" (Host-Only)**, usando o mesmo adaptador (ex.: `vboxnet0`).
3. Ligar as duas VMs e descobrir os IPs:

```bash
# No Kali
ip a

# No Metasploitable (login msfadmin/msfadmin)
ifconfig
```

4. Testar a conectividade entre elas:

```bash
ping <ip-do-metasploitable>
```

> 📸 *Print sugerido:* `images/01-rede-ping.png` — as duas VMs se enxergando.

```markdown
![Teste de rede](images/01-rede-ping.png)
```

---

## 🔍 5. Reconhecimento (Nmap + enum4linux)

Antes de atacar, identifico quais serviços estão abertos no alvo:

```bash
nmap -sV <ip-do-alvo>
```

Para o cenário de SMB, enumero os usuários existentes (essencial para o password spraying):

```bash
enum4linux -U <ip-do-alvo>
```

> 📸 *Print sugerido:* `images/02-nmap.png` e `images/03-enum4linux.png`

---

## 💥 6. Ataques simulados

> 💡 O desafio é flexível. Se o tempo apertar, **o cenário FTP bem documentado já conclui a entrega**. DVWA e SMB entram como bônus.

### 6.1 — Força bruta em FTP

```bash
medusa -h <ip-do-alvo> -u msfadmin -P /caminho/wordlist.txt -M ftp -t 4 -f
```

- `-u msfadmin` → usuário alvo
- `-P wordlist.txt` → lista de senhas
- `-f` → para ao encontrar a senha válida

**Resultado do ataque — o Medusa encontrou a senha (`ACCOUNT FOUND` / `SUCCESS`):**

![Medusa encontrou a senha do FTP no Metasploitable 2](04-ftp-medusa.png)

### 6.2 — Automação de tentativas em formulário web (DVWA)

O DVWA usa um formulário HTTP, então o módulo é o `http` com o parâmetro do form. É o cenário **mais trabalhoso**, porque exige:

1. Fazer login no DVWA (`admin` / `password`) e colocar a segurança em **Low**.
2. Capturar o **cookie de sessão** (`PHPSESSID`) e o caminho do formulário (DevTools → aba Network, ou Burp Suite).
3. Montar o comando com o módulo HTTP:

```bash
medusa -h <ip-do-alvo> -u admin -P /caminho/wordlist.txt \
  -M http -m DIR:/dvwa/vulnerabilities/brute/ \
  -m FORM:"username=^USER^&password=^PASS^&Login=Login" \
  -m DENY-SIGNAL:"Username and/or password incorrect"
```

> ⚠️ A sintaxe do módulo `http` varia conforme a versão do Medusa. Se travar aqui, documente a tentativa e priorize o FTP — vale como "exploração de serviço diferente", que o desafio aceita.
>
> 📸 *Print sugerido:* `images/05-dvwa.png`

### 6.3 — Password spraying em SMB

Poucas senhas comuns contra a lista de usuários enumerada no passo 5:

```bash
medusa -h <ip-do-alvo> -U /caminho/usuarios.txt -p "msfadmin" -M smbnt
```

- `-U usuarios.txt` → lista de usuários (vinda do `enum4linux`)
- `-p "msfadmin"` → **uma** senha testada em todos (isso é o spraying)

> 📸 *Print sugerido:* `images/06-smb-spraying.png`

---

## 📄 7. Wordlists

As wordlists usadas estão na pasta [`/wordlists`](./wordlists).

```bash
# Exemplo de wordlist simples (senhas.txt)
msfadmin
admin
123456
password
root
service
user
```

O Kali também traz listas prontas, como a clássica `rockyou`:

```bash
# Descompactar a rockyou que já vem no Kali
gunzip /usr/share/wordlists/rockyou.txt.gz
```

---

## 🛡️ 8. Medidas de mitigação

Como **defender** cada um dos cenários testados:

| Defesa | O que resolve |
|---|---|
| **Senhas fortes e únicas** | Inviabiliza dicionário e força bruta |
| **MFA (autenticação multifator)** | Senha vazada sozinha não basta |
| **Bloqueio de conta após N tentativas** | Interrompe o ataque online |
| **Rate limiting** | Reduz a velocidade das tentativas |
| **Fail2ban** | Bloqueia o IP atacante automaticamente (lendo os logs) |
| **Monitoramento de logs / alertas** | Detecta a tentativa em andamento |
| **Desativar serviços não usados** (ex.: FTP) | Reduz a superfície de ataque |
| **Hash forte + salt** (bcrypt, Argon2) | Defesa contra o ataque **offline** |

---

## 🎓 9. Aprendizados

- Diferenciei força bruta, dicionário, password spraying e credential stuffing, e entendi quando cada um é usado.
- Compreendi a diferença entre ataque **online** (contra o serviço) e **offline** (contra o hash).
- Montei um laboratório isolado seguro com VirtualBox e rede host-only.
- Usei o Medusa para auditar FTP, formulário web e SMB.
- Conclui que **a defesa mais eficaz combina várias camadas**: senha forte + MFA + bloqueio de tentativas + monitoramento.

---

## 📚 10. Referências

- [Kali Linux — Site Oficial](https://www.kali.org/)
- [Medusa — Documentação](http://www.foofus.net/jmk/medusa/medusa.html)
- [DVWA — Damn Vulnerable Web Application](https://github.com/digininja/DVWA)
- [Metasploitable 2](https://sourceforge.net/projects/metasploitable/)
- [Nmap — Manual Oficial](https://nmap.org/book/)

---

## 📁 Estrutura do repositório

```
.
├── README.md
├── wordlists/
│   ├── senhas.txt
│   └── usuarios.txt
└── images/
    ├── 01-rede-ping.png
    ├── 02-nmap.png
    ├── 03-enum4linux.png
    ├── 04-ftp-medusa.png
    ├── 05-dvwa.png
    └── 06-smb-spraying.png
```

---

> Projeto desenvolvido para o desafio **"Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux"** da [DIO](https://www.dio.me/).
