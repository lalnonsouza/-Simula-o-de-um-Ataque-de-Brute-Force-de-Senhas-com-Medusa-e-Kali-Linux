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

## 🔍 Etapas Realizadas

### 1. Reconhecimento de Rede
- Validação de conectividade entre as VMs (`ping`).
- Descoberta de portas e serviços ativos no alvo utilizando `nmap`.

### 2. Cenário 1: Serviço FTP
- **Descrição:** Teste de credenciais contra o serviço FTP na porta 21.
- **Resultado:** Acesso validado com as credenciais encontradas.
- **Mitigação:** Migração para SFTP, políticas de senha forte e bloqueio automático com Fail2Ban.

### 3. Cenário 2: Aplicação Web (DVWA)
- **Descrição:** Automação de tentativas de autenticação no módulo *Brute Force* do DVWA.
- **Resultado:** Credencial identificada e login validado no navegador.
- **Mitigação:** Rate limiting, CAPTCHA, bloqueio temporário de conta e MFA.

### 4. Cenário 3: Serviço SMB (Enumeração e Password Spraying)
- **Descrição:** Enumeração de usuários válidos seguida de *password spraying* com senhas comuns.
- **Resultado:** Validação de acesso ao compartilhamento SMB.
- **Mitigação:** Desativação de SMBv1 e sessões nulas, segmentação de rede e monitoramento de logs.

## 💡 Conclusões e Aprendizados

A execução prática deste laboratório reforçou que ataques baseados em credenciais continuam sendo um dos vetores mais críticos em segurança da informação — não apenas por senhas fracas, mas principalmente pela ausência de controles compensatórios nos serviços expostos.

Principais aprendizados consolidados durante o projeto:

* **Defesa em profundidade é indispensável:** Senhas complexas, isoladamente, não garantem proteção. A combinação de políticas de bloqueio temporário (*Account Lockout*), limitação de requisições (*Rate Limiting*), autenticação multifator (MFA) e monitoramento ativo de logs (como Fail2Ban ou SIEM) reduz drasticamente a eficácia de ataques automatizados.
* **Diferença estratégica entre vetores:** Enquanto a força bruta tradicional gera alto volume de ruído contra uma única conta (facilitando a detecção), técnicas como *Password Spraying* em serviços como SMB exploram a baixa taxa de tentativas por usuário para contornar bloqueios automáticos.
* **Redução da superfície de ataque:** Manter protocolos legados ou inseguros ativos (como FTP em texto claro e SMBv1) e permitir enumeração de usuários sem autenticação facilita o trabalho de reconhecimento e compromete todo o ambiente.
* **Valor do ambiente isolado e da documentação:** Trabalhar com redes *Host-Only* no VirtualBox permitiu testar hipóteses com segurança total, e documentar cada etapa — do reconhecimento à mitigação — demonstrou na prática como transformar testes ofensivos em recomendações claras e acionáveis de defesa.
