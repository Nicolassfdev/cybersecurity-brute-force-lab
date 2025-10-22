 cybersecurity - Brute Force Lab (Kali + Metasploitable 2)

## 📌 Resumo
Laboratório prático para execução e documentação de ataques de **password-spraying / brute-force** em ambiente controlado. Ambiente: **Kali Linux** (atacante) e **Metasploitable 2** (alvo) em VirtualBox. Ferramentas principais: **Medusa** e **smbclient**.  
**Atenção:** todos os testes foram realizados apenas em ambiente isolado/host-only.

---

## 🧰 Ferramentas usadas
- Kali Linux (atacante)  
- Metasploitable 2 (alvo)  
- Medusa v2.3  
- smbclient (Samba client)  
- Wordlists: `smb_users.txt`, `senhas_spray.txt`  
- VirtualBox (NAT + Host-only recomendado)

---

## 🔧 Topologia / IPs
- Kali (host-only): `192.168.56.102`  
- Metasploitable 2 (host-only usado nos testes): `192.168.56.101`

---

## 🧪 Cenários executados
- **SMB — password spraying** com `medusa` usando `smb_users.txt` e `senhas_spray.txt`.  
- **Confirmação de acesso e listagem de shares** com `smbclient`.

---

## 📄 Comandos executados (exatos)

### 1) Password-spraying SMB (Medusa)
```bash
medusa -h 192.168.56.101 -U smb_users.txt -P senhas_spra



🔒 Recomendações de mitigação

Limitar tentativas de login / lockout após X tentativas.

Forçar políticas de senha fortes (complexidade e expiração).

Habilitar MFA para contas sensíveis.

Monitoramento e alertas para tentativas repetidas.

Segregar serviços SMB e reduzir exposição de shares desnecessárias.