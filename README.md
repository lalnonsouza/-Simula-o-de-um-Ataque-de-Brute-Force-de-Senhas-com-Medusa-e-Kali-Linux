# Desafio DIO: Simulação de Ataques de Força Bruta com Kali Linux e Medusa

## 📌 Objetivo do Projeto
Este repositório documenta a criação de um laboratório controlado para simular ataques de força bruta e *password spraying* em serviços vulneráveis (FTP, Web/DVWA e SMB), além de apresentar as respectivas estratégias de mitigação.

> **Aviso Legal:** Todos os testes descritos foram realizados exclusivamente em ambiente local e isolado (rede *Host-Only*), para fins estritamente educacionais.

## 🛠️ Ambiente Utilizado
- **Virtualizador:** Oracle VirtualBox
- **Máquina Atacante:** Kali Linux (IP: `192.168.56.X`)
- **Máquina Alvo:** Metasploitable 2 + DVWA (IP: `192.168.56.Y`)
- **Rede:** Host-Only (isolada)
- **Ferramentas:** Nmap, Medusa

## 📂 Estrutura do Repositório
- `/wordlists`: Listas de usuários e senhas criadas para os testes.
- `/images`: Capturas de tela comprovando o reconhecimento, execução e validação dos acessos.

## 🔍 Etapas Realizadas

### 1. Reconhecimento de Rede
- Validação de conectividade entre as VMs (`ping`).
- Descoberta de portas e serviços ativos no alvo utilizando `nmap`.

### 2. Cenário 1: Serviço FTP
- **Descrição:** Teste de credenciais contra o serviço FTP na porta 21.
- **Resultado:** Acesso validado com as credenciais encontradas (ver evidência em `/images/ftp.png`).
- **Mitigação:** Migração para SFTP, políticas de senha forte e bloqueio automático com Fail2Ban.

### 3. Cenário 2: Aplicação Web (DVWA)
- **Descrição:** Automação de tentativas de autenticação no módulo *Brute Force* do DVWA.
- **Resultado:** Credencial identificada e login validado no navegador (ver `/images/dvwa.png`).
- **Mitigação:** Rate limiting, CAPTCHA, bloqueio temporário de conta e MFA.

### 4. Cenário 3: Serviço SMB (Enumeração e Password Spraying)
- **Descrição:** Enumeração de usuários válidos seguida de *password spraying* com senhas comuns.
- **Resultado:** Validação de acesso ao compartilhamento SMB (ver `/images/smb.png`).
- **Mitigação:** Desativação de SMBv1 e sessões nulas, segmentação de rede e monitoramento de logs.

## 💡 Conclusões e Aprendizados
[Escreva aqui um parágrafo curto sobre o que mais chamou sua atenção durante o laboratório e a importância de combinar políticas de senha com monitoramento ativo.]
