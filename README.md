# 🔐 Simulando Ataques de Força Bruta com Medusa — Kali Linux + Metasploitable 2 + DVWA

> Projeto desenvolvido como desafio do curso **"Cibersegurança do Zero: a Prática"** da [DIO](https://www.dio.me/).
> Objetivo: montar um laboratório isolado, executar ataques de força bruta controlados (FTP, formulário web no DVWA e password spraying em SMB) e documentar vulnerabilidades e mitigações.

⚠️ **Aviso legal:** todos os testes aqui descritos foram executados **exclusivamente em um ambiente de laboratório isolado (rede host-only, sem acesso à internet ou a redes de terceiros)**, usando máquinas virtuais propositalmente vulneráveis (*Metasploitable 2* e *DVWA*) criadas para fins educacionais. Realizar ataques de força bruta contra sistemas que não sejam seus ou sem autorização expressa é **crime** (no Brasil, Lei nº 12.737/2012 — "Lei Carolina Dieckmann" — e Lei nº 14.155/2021). Este material tem fins exclusivamente didáticos.

---

## 📑 Sumário

- [Objetivos de aprendizagem](#-objetivos-de-aprendizagem)
- [Arquitetura do laboratório](#-arquitetura-do-laboratório)
- [Ferramentas utilizadas](#-ferramentas-utilizadas)
- [1. Preparação do ambiente](#1-preparação-do-ambiente)
- [2. Reconhecimento (Nmap)](#2-reconhecimento-nmap)
- [3. Cenário 1 — Força bruta em FTP](#3-cenário-1--força-bruta-em-ftp)
- [4. Cenário 2 — Força bruta em formulário web (DVWA)](#4-cenário-2--força-bruta-em-formulário-web-dvwa)
- [5. Cenário 3 — Password Spraying em SMB](#5-cenário-3--password-spraying-em-smb)
- [6. Wordlists utilizadas](#6-wordlists-utilizadas)
- [7. Recomendações de mitigação](#7-recomendações-de-mitigação)
- [8. Lições aprendidas](#8-lições-aprendidas)
- [9. Referências](#9-referências)

---

## 🎯 Objetivos de aprendizagem

- Compreender na prática como funcionam ataques de força bruta e password spraying;
- Utilizar o **Kali Linux** e o **Medusa** para auditoria de senhas em ambiente controlado;
- Executar reconhecimento de serviços com **Nmap** antes de qualquer ataque;
- Identificar vulnerabilidades comuns de autenticação (FTP, aplicações web, SMB);
- Propor e documentar medidas de mitigação realistas para cada cenário;
- Construir um portfólio técnico público no GitHub.

---

## 🧱 Arquitetura do laboratório

```
                    ┌─────────────────────────────┐
                    │   VirtualBox Host-Only Net   │
                    │        192.168.56.0/24       │
                    └──────────────┬──────────────┘
                                   │
          ┌────────────────────────┼────────────────────────┐
          │                        │                         │
 ┌──────────────────┐    ┌───────────────────────┐  ┌───────────────────┐
 │   Kali Linux      │    │   Metasploitable 2     │  │   DVWA (opcional   │
 │ 192.168.56.10     │    │   192.168.56.101       │  │   na própria       │
 │ (atacante)        │    │ (FTP, SMB, serviços    │  │   Metasploitable2  │
 │                   │    │  vulneráveis)          │  │   ou outra VM)     │
 └──────────────────┘    └───────────────────────┘  └───────────────────┘
```

**Por que rede host-only?** Ela garante que o tráfego de ataque fique **isolado da internet e da rede física**, evitando qualquer impacto fora do laboratório.

> **Observação sobre o DVWA:** no diagrama, o DVWA aparece como um componente que pode estar na própria Metasploitable 2 ou em outra VM, dependendo de como o laboratório foi configurado. O endereço utilizado nos comandos deve apontar para a máquina onde a aplicação está hospedada.

### Passo a passo no VirtualBox

1. Criar uma rede host-only: `Arquivo > Ferramentas de Rede do Host > Criar` (ex: `vboxnet0`, rede `192.168.56.0/24`, DHCP desabilitado ou limitado ao laboratório).
2. Em cada VM (Kali e Metasploitable 2): `Configurações > Rede > Adaptador 1 > Conectado a: Rede exclusiva do hospedeiro (Host-only Adapter) > vboxnet0`.
3. Definir IP fixo (ou validar o obtido via DHCP) em cada máquina:
   - Kali Linux: `192.168.56.10`
   - Metasploitable 2: `192.168.56.101`
4. Testar conectividade: `ping 192.168.56.101` a partir do Kali.

---

## 🛠️ Ferramentas utilizadas

| Ferramenta | Função |
|---|---|
| **Kali Linux** | Distribuição com as ferramentas de ataque/auditoria |
| **Metasploitable 2** | VM intencionalmente vulnerável (FTP, SMB, SSH, etc.) |
| **DVWA** | Aplicação web vulnerável para testes de formulário de login |
| **Nmap** | Reconhecimento de portas e serviços |
| **Medusa** | Ferramenta de força bruta multi-protocolo |
| **enum4linux** | Enumeração de usuários/compartilhamentos SMB |

---

## 1. Preparação do ambiente

### Ambiente de execução

O laboratório foi desenvolvido utilizando o **Oracle VirtualBox**, com o **Kali Linux** e o **Metasploitable 2** em uma rede isolada do tipo **Host-Only**. Os comandos e scripts foram executados diretamente no terminal do Kali Linux. O Metasploitable 2 foi utilizado como máquina vulnerável para os testes de autenticação, e o DVWA foi utilizado no cenário de testes de formulário web.

> A localização do DVWA pode variar conforme a configuração do laboratório: ele pode estar instalado na própria máquina Metasploitable 2 ou em outra máquina virtual. Ajuste o endereço IP e o caminho da aplicação conforme o ambiente realmente utilizado.

```bash
# Atualizar o Kali Linux
sudo apt update && sudo apt full-upgrade -y

# Confirmar que o Medusa está instalado
medusa -h

# Instalar ferramentas complementares de enumeração SMB
sudo apt install enum4linux smbclient -y
```

### Execução do script

O arquivo `comandos.sh`, localizado na pasta `scripts/`, reúne os comandos utilizados durante o laboratório. Para executá-lo no Kali Linux, abra o terminal na pasta raiz do projeto (a pasta que contém `README.md`, `scripts/` e `wordlists/`) e utilize:

```bash
chmod +x scripts/comandos.sh
./scripts/comandos.sh
```

> **Antes de executar:** verifique se as ferramentas necessárias estão instaladas, se o endereço IP definido no script corresponde à máquina de laboratório e se as pastas `wordlists/` e `scripts/` estão no local esperado. O script utiliza caminhos relativos para acessar as wordlists, por isso deve ser iniciado a partir da pasta raiz do projeto. Execute-o somente no laboratório isolado e autorizado descrito neste documento.

No Metasploitable 2, basta iniciar a VM (usuário/senha padrão: `msfadmin` / `msfadmin`) e confirmar os serviços vulneráveis ativos com `netstat -tulnp` (dentro da própria VM) ou via Nmap, a partir do Kali.

Se for usar o **DVWA**: ele já vem incluso em algumas builds do Metasploitable2/outras VMs vulneráveis, ou pode ser instalado via Docker (`docker run --rm -it -p 80:80 vulnerables/web-dvwa`). Após o login (`admin` / `password`), ajuste o nível de segurança em **DVWA Security** para `low`, para fins didáticos.

---

## 2. Reconhecimento (Nmap)

Antes de qualquer tentativa de força bruta, é fundamental mapear os serviços ativos:

```bash
nmap -sV -p- 192.168.56.101
```

Saída esperada (resumida), destacando os serviços que serão alvo dos testes:

```
PORT     STATE SERVICE     VERSION
21/tcp   open  ftp         vsftpd 2.3.4
80/tcp   open  http        Apache httpd 2.2.8 ((Ubuntu) DAV/2)
139/tcp  open  netbios-ssn Samba smbd 3.X
445/tcp  open  netbios-ssn Samba smbd 3.X
```

**Teste de conectividade entre as VMs:**

![Ping entre Kali e Metasploitable 2](images/01-ping-conectividade.png)

**Varredura Nmap confirmando os serviços alvo (FTP, SSH, HTTP, SMB):**

![Resultado do nmap -sV](images/02-nmap-scan.png)

---

## 3. Cenário 1 — Força bruta em FTP

**Serviço:** vsftpd (porta 21) no Metasploitable 2.

### Comando Medusa

```bash
medusa -h 192.168.56.101 \
       -U wordlists/usuarios.txt \
       -P wordlists/senhas.txt \
       -M ftp \
       -t 4 -f
```

**Parâmetros:**
- `-h` → host alvo
- `-U` / `-P` → wordlists de usuários e senhas
- `-M ftp` → módulo do protocolo
- `-t 4` → 4 threads paralelas (evita flood desnecessário)
- `-f` → interrompe assim que encontrar a primeira combinação válida

### Validação do acesso obtido

```bash
ftp 192.168.56.101
# usuário/senha encontrados pelo Medusa
ftp> ls
```

**Medusa encontrando a credencial válida (`msfadmin`/`msfadmin`):**

![Medusa encontrou a credencial do FTP](images/03-medusa-ftp-found.png)

**Login manual validando o acesso encontrado:**

![Login FTP bem-sucedido](images/04-ftp-login-ok.png)

**Listagem do diretório após o login, confirmando o acesso completo à conta:**

![Comando ls no FTP mostrando flag.txt](images/05-ftp-ls-flag.png)

---

## 4. Cenário 2 — Força bruta em formulário web (DVWA)

**Serviço:** formulário de login do DVWA (porta 80, `/login.php`).

### Passo 1 — Capturar a requisição do formulário

Faça um login (mesmo incorreto) no DVWA e capture a requisição via **Burp Suite**, DevTools do navegador ou `curl -v`, para identificar:
- O endpoint (`login.php`);
- Os nomes dos campos (`username`, `password`, `Login`);
- O cookie de sessão (`PHPSESSID`) e o token CSRF (`user_token`), se presentes — no nível `low` do DVWA normalmente não há validação de token.

### Passo 2 — Comando Medusa (módulo `web-form`)

```bash
medusa -h 192.168.56.101 \
       -U wordlists/usuarios.txt \
       -P wordlists/senhas.txt \
       -M web-form \
       -m FORM:"/dvwa/login.php:username=^USER^&password=^PASS^&Login=Login:F=Login failed" \
       -T 4
```

> Alternativa equivalente, usada com frequência pela comunidade para esse cenário, é o **Hydra** com o módulo `http-post-form`:
> ```bash
> hydra -L wordlists/usuarios.txt -P wordlists/senhas.txt \
>       192.168.56.101 http-post-form \
>       "/dvwa/login.php:username=^USER^&password=^PASS^&Login=Login:F=Login failed"
> ```

### Validação

Após encontrar a combinação válida, logar manualmente no DVWA pelo navegador e confirmar o acesso ao painel autenticado.

**Formulário de login do DVWA, alvo do ataque:**

![Tela de login do DVWA](images/06-dvwa-login-page.png)

**Medusa testando o formulário e encontrando várias credenciais válidas (`user`, `msfadmin`, `admin`, `root` com senhas fracas):**

![Medusa encontrou credenciais no formulário do DVWA](images/08-medusa-dvwa-webform-found.png)

**Acesso autenticado ao painel do DVWA, confirmando uma das credenciais encontradas:**

![Painel autenticado do DVWA](images/07-dvwa-home-autenticado.png)

---

## 5. Cenário 3 — Password Spraying em SMB

Diferente do força bruta tradicional (muitas senhas para 1 usuário), o **password spraying** testa **1 ou poucas senhas contra muitos usuários**, reduzindo o risco de bloqueio de conta por tentativas excessivas.

### Passo 1 — Enumerar usuários do SMB

```bash
enum4linux -U 192.168.56.101
```

ou, via script do Nmap:

```bash
nmap --script smb-enum-users -p 445 192.168.56.101
```

O `enum4linux` retornou uma lista extensa de contas do sistema (incluindo contas de serviço do Linux, não só de usuários "humanos"). Os nomes mais relevantes para o teste de spraying foram salvos em `wordlists/usuarios_smb.txt`.

![Enumeração de usuários via enum4linux](images/09-enum4linux-usuarios-smb.png)

### Passo 2 — Spraying com Medusa

```bash
medusa -h 192.168.56.101 \
       -U wordlists/usuarios_smb.txt \
       -p "msfadmin" \
       -M smbnt \
       -t 2
```

> Note o `-p` (minúsculo, uma única senha) em vez de `-P` (wordlist de senhas) — essa é a diferença técnica entre um ataque de força bruta tradicional e um password spraying: aqui testamos **uma senha contra vários usuários**, em vez de várias senhas contra um único usuário.

A senha `msfadmin` (mesma credencial padrão encontrada no cenário de FTP) se mostrou válida também para a conta `msfadmin` via SMB, com acesso administrativo confirmado:

![Medusa encontrando a credencial via password spraying](images/10-medusa-smb-spray-success.png)

### Validação

```bash
smbclient -L //192.168.56.101/ -U msfadmin%msfadmin
```

O comando listou os compartilhamentos disponíveis no servidor (`print$`, `tmp`, `opt`, `IPC$`, `ADMIN$`, `msfadmin`), confirmando o acesso obtido:

![Validação do acesso SMB com smbclient](images/11-smbclient-validacao.png)

---

## 6. Wordlists utilizadas

Disponíveis na pasta [`/wordlists`](./wordlists):

| Arquivo | Conteúdo |
|---|---|
| `usuarios.txt` | Usuários comuns testados (ex: `msfadmin`, `admin`, `root`, `user`) |
| `senhas.txt` | Senhas fracas/comuns (ex: `123456`, `password`, `msfadmin`) |
| `usuarios_smb.txt` | Usuários obtidos via enumeração SMB |

> Essas wordlists são propositalmente pequenas e simples, criadas para fins didáticos neste laboratório. Em um cenário profissional de pentest autorizado, costuma-se usar listas maiores e validadas, como as do projeto **SecLists**.

---

## 7. Recomendações de mitigação

### FTP
- Desabilitar contas e usuários padrão/anônimos;
- Trocar `vsftpd` por versão atualizada (a 2.3.4 usada no Metasploitable 2 possui backdoor conhecido);
- Preferir SFTP/FTPS em vez de FTP puro (sem criptografia);
- Implementar bloqueio de IP após N tentativas falhas (fail2ban).

### Aplicações web (login)
- Implementar **rate limiting** e **CAPTCHA** após tentativas falhas;
- Usar **MFA (autenticação multifator)**;
- Política de senha forte e bloqueio progressivo de conta;
- Monitorar e alertar sobre múltiplas tentativas de login em curto intervalo (SIEM/WAF).

### SMB
- Desabilitar SMBv1 e protocolos legados;
- Impedir enumeração anônima de usuários (`restrict anonymous`);
- Política de bloqueio de conta (account lockout) após tentativas falhas — atenção ao risco de DoS por lockout em password spraying, por isso combine com monitoramento de login;
- Segmentar a rede e restringir acesso SMB apenas a hosts necessários.

### Geral
- Nunca usar credenciais padrão em produção;
- Centralizar logs de autenticação e monitorar anomalias;
- Treinar usuários sobre senhas fortes e reutilização de credenciais.

---

## 8. Lições aprendidas

- A importância do reconhecimento (Nmap) **antes** de qualquer tentativa de força bruta, para não "atirar no escuro";
- A diferença prática entre força bruta tradicional e password spraying, e por que o segundo é mais furtivo;
- Como pequenas más configurações (senhas padrão, ausência de rate limiting, SMB exposto) tornam um ambiente extremamente vulnerável;
- A relevância de medidas simples (lockout, MFA, rate limiting) para mitigar praticamente todos os cenários testados.

---

## 9. Referências

- [Medusa — Documentação oficial](http://www.foofus.net/jmk/medusa/medusa.html)
- [Nmap — Manual oficial](https://nmap.org/book/)
- [Kali Linux — Site oficial](https://www.kali.org/)
- [DVWA — Damn Vulnerable Web Application](http://www.dvwa.co.uk/)
- Curso **Cibersegurança do Zero: a Prática** — [DIO](https://www.dio.me/)

---

📂 Estrutura do repositório:

```
.
├── README.md
├── wordlists/
│   ├── usuarios.txt
│   ├── senhas.txt
│   └── usuarios_smb.txt
├── scripts/
│   └── comandos.sh
└── images/
    └── (capturas de tela do laboratório)
```
