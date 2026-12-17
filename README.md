# 🔐 Simulação de Ataques de Força Bruta com Medusa (Kali Linux)

Projeto prático desenvolvido para o desafio de código da DIO, com o objetivo de simular ataques de força bruta em serviços vulneráveis (FTP, aplicação web DVWA e SMB), em ambiente totalmente isolado e controlado, exercitando técnicas ofensivas básicas e, principalmente, medidas de prevenção e mitigação.

> ⚠️ **Aviso legal e ético:** todos os testes aqui descritos foram realizados **exclusivamente em ambiente de laboratório isolado** (rede host-only, sem acesso à internet ou a redes de produção), utilizando máquinas virtuais intencionalmente vulneráveis (Metasploitable 2 e DVWA) criadas para fins educacionais. **Nunca** execute essas técnicas contra sistemas sem autorização explícita — isso é crime previsto na Lei 12.737/2012 (Lei Carolina Dieckmann) e em legislações equivalentes em outros países.

---

## 📌 Objetivo

- Compreender na prática como funcionam ataques de força bruta e password spraying contra diferentes serviços (FTP, formulário web, SMB).
- Utilizar o **Kali Linux** e a ferramenta **Medusa** para auditoria de segurança em ambiente controlado.
- Documentar todo o processo de forma clara, reprodutível e didática.
- Propor recomendações de mitigação para cada vetor testado.

---

## 🧱 Ambiente de Laboratório

| Componente | Função | Observações |
|---|---|---|
| **Kali Linux** | Máquina atacante | Ferramentas: Medusa, Nmap |
| **Metasploitable 2** | Alvo vulnerável | Serviços FTP, SMB, Web (DVWA) expostos intencionalmente |
| **VirtualBox** | Hipervisor | Ambas as VMs em **rede interna / host-only** |

### Configuração de rede

1. Criar uma rede **Host-Only** no VirtualBox (`VirtualBox Host Network Manager`).
2. Configurar as placas de rede das duas VMs (Kali e Metasploitable2) para usar essa rede host-only.
3. Confirmar que **não há rota para a internet** nem para a rede do host nessa configuração (isolamento total).
4. Identificar os IPs atribuídos:
   ```bash
   ip a            # na VM Kali
   ifconfig        # na VM Metasploitable2 (pode não ter 'ip')
   ```

---

## 🛠️ Ferramentas Utilizadas

- **Kali Linux** — distribuição voltada para testes de segurança e pentest.
- **Medusa** — ferramenta de força bruta paralela, suporta múltiplos protocolos (FTP, SSH, SMB, formulários web, entre outros).
- **Nmap** — varredura de portas e identificação de serviços ativos no alvo.
- **Metasploitable 2** — VM deliberadamente vulnerável, usada como alvo.
- **DVWA (Damn Vulnerable Web Application)** — aplicação web vulnerável, hospedada na própria Metasploitable 2.

---

## 🔍 Etapa 1 — Reconhecimento (Nmap)

Antes de qualquer ataque, é feita a varredura de portas para identificar os serviços ativos no alvo:

```bash
nmap -sV -p 21,22,139,445,80 <IP_DO_ALVO>
```

Isso confirma quais portas estão abertas (FTP - 21, SSH - 22, SMB - 139/445, HTTP - 80) antes de direcionar os ataques.

---

## 🎯 Etapa 2 — Força Bruta em FTP

Comando utilizado:

```bash
medusa -h <IP_DO_ALVO> -U wordlists/usuarios.txt -P wordlists/senhas.txt -M ftp -t 4 -f
```

**Parâmetros:**
- `-h` → host alvo
- `-U` → wordlist de usuários
- `-P` → wordlist de senhas
- `-M ftp` → módulo do serviço (FTP)
- `-t 4` → número de threads paralelas
- `-f` → interrompe a varredura assim que encontra a primeira credencial válida para aquele usuário

**Validação de acesso:** após o Medusa reportar uma combinação válida, a credencial é testada manualmente:

```bash
ftp <IP_DO_ALVO>
# inserir usuário e senha encontrados
```

---

## 🌐 Etapa 3 — Automação de Tentativas em Formulário Web (DVWA)

Para atacar o formulário de login do DVWA, o Medusa usa o módulo `web-form`, que exige o mapeamento exato dos campos do formulário HTML e da mensagem de falha de login:

```bash
medusa -h <IP_DO_ALVO> -U wordlists/usuarios.txt -P wordlists/senhas.txt -M web-form \
  -m "FORM:/dvwa/login.php" \
  -m "DENY-SIGNAL:login.php" \
  -m "FORM-DATA:post?username=&password=&Login=Login" \
  -t 4 -f
```

**Observações importantes:**
- O nível de segurança do DVWA (Security Level) deve estar ajustado em **Low** para fins didáticos iniciais; em níveis mais altos há proteções como CAPTCHA e tokens CSRF que exigem tratamento adicional.
- O `DENY-SIGNAL` identifica um trecho de texto/URL que só aparece quando o login falha — é isso que permite ao Medusa diferenciar tentativa certa de errada.
- É necessário manter a sessão/cookie do DVWA válida durante o ataque (alguns ambientes exigem passar o cookie da sessão PHPSESSID via parâmetro adicional).

---

## 🗂️ Etapa 4 — Password Spraying em SMB com Enumeração de Usuários

Primeiro, enumeração de usuários via SMB (usando ferramentas como `enum4linux` ou `smbclient`, complementares ao Nmap):

```bash
enum4linux -U <IP_DO_ALVO>
```

Em seguida, o ataque de password spraying (testar poucas senhas comuns contra muitos usuários, reduzindo o risco de bloqueio por tentativas excessivas):

```bash
medusa -h <IP_DO_ALVO> -U wordlists/usuarios.txt -P wordlists/senhas.txt -M smbnt -t 4 -f
```

---

## 📁 Wordlists Utilizadas

- [`wordlists/usuarios.txt`](./wordlists/usuarios.txt) — lista simples de nomes de usuário comuns e específicos do Metasploitable2/DVWA.
- [`wordlists/senhas.txt`](./wordlists/senhas.txt) — lista de senhas fracas/comuns, incluindo as credenciais padrão conhecidas do Metasploitable2 (`msfadmin:msfadmin`).

> As wordlists aqui são propositalmente pequenas e didáticas. Em auditorias reais (autorizadas), listas como **rockyou.txt** (já incluída no Kali em `/usr/share/wordlists/`) costumam ser usadas.

---

## 🛡️ Recomendações de Mitigação

| Vetor | Risco identificado | Mitigação recomendada |
|---|---|---|
| **FTP** | Credenciais fracas, sem bloqueio de tentativas | Desativar FTP anônimo/texto plano, usar SFTP/FTPS, bloqueio de conta após N tentativas, MFA onde possível |
| **DVWA / Web** | Formulário sem limite de tentativas nem CAPTCHA | Implementar *rate limiting*, CAPTCHA, bloqueio progressivo (ex: Fail2Ban), autenticação multifator |
| **SMB** | Enumeração de usuários e senhas fracas/padrão | Desativar enumeração anônima (RestrictAnonymous), política de senha forte, bloqueio de conta, segmentação de rede, desativar SMBv1 |
| **Geral** | Falta de monitoramento | Centralizar logs (SIEM), alertas para múltiplas tentativas falhas, política de senha forte e troca periódica |

---

## 🧠 Aprendizados

- Ataques de força bruta são simples de executar, mas **extremamente eficazes** contra ambientes sem políticas básicas de segurança (senhas fracas, ausência de bloqueio de tentativas).
- Ferramentas como o Medusa permitem automatizar e paralelizar testes em diversos protocolos com um único utilitário.
- A defesa mais eficaz não é uma única medida, mas a **combinação de camadas**: senhas fortes, MFA, rate limiting, monitoramento e segmentação de rede.
- Testar em ambiente isolado (host-only) é essencial para praticar com segurança, sem risco de impactar sistemas reais.

---

## 📚 Referências

- [Kali Linux — Site Oficial](https://www.kali.org/)
- [DVWA — Damn Vulnerable Web Application](http://www.dvwa.co.uk/)
- [Medusa — Documentação Oficial](http://www.foofus.net/jmk/medusa/medusa.html)
- [Nmap — Manual Oficial](https://nmap.org/book/)
- Desafio de código — Digital Innovation One (DIO)

---

## 📂 Estrutura do Repositório

```
.
├── README.md
├── wordlists/
│   ├── usuarios.txt
│   └── senhas.txt
└── scripts/
    └── ataques.sh
```