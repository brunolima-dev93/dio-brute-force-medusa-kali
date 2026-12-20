# Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux

Projeto prático desenvolvido durante o bootcamp de Cibersegurança da **DIO** (Digital Innovation One), com foco na simulação controlada de ataques de força bruta (*Brute Force*) e *Password Spraying* em ambiente isolado de laboratório.

> ⚠️ **Aviso Ético:** Todas as técnicas e comandos documentados neste repositório foram estudados e aplicados exclusivamente em ambiente controlado (máquinas virtuais isoladas) para fins educacionais e de segurança defensiva.

---

## 🛠️ Ambiente e Ferramentas
* **Máquina atacante:** Kali Linux
* **Máquina alvo:** Metasploitable 2
* **Ferramenta principal:** Medusa
* **Ferramentas estudadas/comparadas:** Hydra, Ncrack, John the Ripper, WPScan e Patator
* **Protocolo/Serviço analisado:** Formulários Web (HTTP) e SMB (`smbclient`)

---

## 📋 Etapas do Projeto
1. **Preparação do Ambiente:** Configuração e verificação de conectividade entre o Kali Linux e o Metasploitable 2.
2. **Criação de Wordlists:** Elaboração de listas de usuários e senhas comuns para testes controlados.
3. **Ataques de Força Bruta:**
   * Simulação em formulários de login web.
   * Uso do **Medusa** para automatizar combinações de usuário e senha.
4. **Enumeração SMB e Password Spraying:**
   * Criação de lista de usuários e simulação de cenário corporativo mal configurado.
   * Teste de acesso utilizando `smbclient`.

---

## 💻 Exemplos de Comandos Utilizados

### Verificar conectividade com o alvo
```bash
ping <IP_DO_ALVO>
