

# Medidas de Mitigação e Recomendações de Segurança

## 1. Introdução

Este documento apresenta as medidas de mitigação recomendadas para as vulnerabilidades de autenticação analisadas durante o laboratório prático de cibersegurança.

Os testes foram realizados utilizando Kali Linux e Metasploitable 2, em um ambiente virtual controlado, configurado com rede Host-only no VirtualBox.

O objetivo é compreender os riscos associados a credenciais fracas, configurações inseguras e mecanismos de autenticação vulneráveis, além de identificar estratégias de prevenção.

---

## 2. Serviço FTP

### Vulnerabilidades identificadas

- Utilização de credenciais padrão e previsíveis.
- Utilização de uma versão desatualizada do serviço FTP.
- Comunicação sem criptografia pelo protocolo FTP convencional.
- Suscetibilidade a tentativas automatizadas de autenticação.

### Riscos associados

- Acesso não autorizado ao servidor.
- Exposição de arquivos e informações confidenciais.
- Possibilidade de alteração ou exclusão de arquivos, dependendo das permissões.
- Interceptação de credenciais durante a comunicação.

### Medidas de mitigação

- Substituir o FTP convencional por SFTP.
- Remover ou alterar credenciais padrão.
- Utilizar senhas fortes e exclusivas.
- Restringir o acesso ao serviço por meio de firewall.
- Implementar mecanismos de limitação de tentativas de autenticação.
- Monitorar os registros de acesso.
- Manter os serviços atualizados.

---

## 3. Aplicação Web — DVWA

### Vulnerabilidades identificadas

- Utilização de credenciais previsíveis.
- Comunicação HTTP sem criptografia.
- Autenticação com credenciais padrão.

### Riscos associados

- Comprometimento de contas de usuários.
- Acesso não autorizado à aplicação.
- Exposição de informações sensíveis.
- Possibilidade de comprometimento de funcionalidades administrativas.

### Medidas de mitigação

- Implementar autenticação multifator (MFA).
- Utilizar HTTPS com certificados TLS válidos.
- Implementar limitação de requisições (Rate Limiting).
- Aplicar bloqueios temporários após sucessivas falhas de autenticação.
- Armazenar senhas utilizando algoritmos seguros, como Argon2id ou bcrypt.
- Monitorar comportamentos suspeitos.
- Utilizar CAPTCHA como mecanismo complementar de proteção.
- Eliminar credenciais padrão.

### Observação sobre o teste

Durante a execução do teste automatizado com Medusa, foram apresentados avisos relacionados a parâmetros inválidos e possíveis falsos positivos.

Por esse motivo, os resultados automatizados não foram considerados conclusivos. A autenticação com uma credencial válida foi confirmada manualmente por meio do navegador.

Essa situação demonstra a importância da validação dos resultados fornecidos por ferramentas automatizadas de segurança.

---

## 4. Serviço SMB

### Vulnerabilidades identificadas

- Utilização de credenciais padrão e previsíveis.
- Possibilidade de enumeração de usuários e grupos.
- Permissão de sessões sem credenciais.
- Utilização de versões antigas do Samba e do protocolo SMB.
- Exposição de informações sobre compartilhamentos de rede.

### Riscos associados

- Exposição de informações sobre contas do sistema.
- Acesso não autorizado a recursos compartilhados.
- Possibilidade de movimentação lateral na rede.
- Comprometimento de informações corporativas.
- Possibilidade de acesso a recursos administrativos.

### Medidas de mitigação

- Desabilitar o protocolo SMBv1.
- Utilizar versões atualizadas do SMB e Samba.
- Desabilitar sessões anônimas desnecessárias.
- Restringir a enumeração de usuários.
- Aplicar o princípio do menor privilégio.
- Revisar as permissões dos compartilhamentos.
- Restringir o acesso às portas SMB por meio de firewall.
- Implementar segmentação de rede.
- Monitorar tentativas de autenticação malsucedidas.
- Remover credenciais padrão.

---

## 5. Boas Práticas de Autenticação

Independentemente do serviço utilizado, recomenda-se a adoção das seguintes práticas:

- Utilizar senhas longas, fortes e exclusivas.
- Evitar senhas comuns, previsíveis ou reutilizadas.
- Implementar autenticação multifator sempre que possível.
- Utilizar gerenciadores de senhas.
- Remover contas desnecessárias ou inativas.
- Alterar credenciais padrão antes da disponibilização de serviços.
- Aplicar políticas de acesso baseadas no menor privilégio.
- Implementar mecanismos de proteção contra tentativas automatizadas.
- Monitorar eventos de autenticação continuamente.

---

## 6. Monitoramento e Detecção

O monitoramento contínuo é fundamental para identificar possíveis tentativas de comprometimento.

Algumas ferramentas e tecnologias recomendadas são:

| Ferramenta | Finalidade |
|---|---|
| Fail2ban | Bloqueio temporário de origens com sucessivas falhas de autenticação |
| Wazuh | Monitoramento de segurança e análise de eventos |
| Suricata | Detecção e prevenção de intrusões na rede |
| Snort | Detecção e prevenção de atividades suspeitas |
| SIEM | Centralização e correlação de eventos de segurança |
| Firewall | Controle e restrição do tráfego de rede |

### Indicadores de atividades suspeitas

- Elevado número de falhas de autenticação.
- Tentativas de acesso a diferentes contas em um curto período.
- Autenticações realizadas em horários incomuns.
- Acessos provenientes de origens desconhecidas.
- Tentativas recorrentes de acesso a serviços administrativos.

---

## 7. Resumo das Medidas de Mitigação

| Vulnerabilidade | Medida recomendada | Prioridade sugerida |
|---|---|---|
| Credenciais padrão | Remover ou substituir credenciais | Alta |
| Senhas fracas | Implementar políticas de senhas seguras | Alta |
| Tentativas automatizadas | Rate Limiting e bloqueios temporários | Alta |
| FTP sem criptografia | Substituir por SFTP | Alta |
| HTTP sem criptografia | Implementar HTTPS | Alta |
| SMBv1 | Desabilitar o protocolo legado | Alta |
| Enumeração de usuários | Restringir sessões anônimas | Alta |
| Serviços desatualizados | Aplicar atualizações de segurança | Alta |
| Permissões excessivas | Aplicar o princípio do menor privilégio | Alta |
| Monitoramento insuficiente | Implementar ferramentas de monitoramento | Alta |

---

## 8. Conclusão

O laboratório demonstrou como credenciais previsíveis, serviços desatualizados e configurações inseguras podem comprometer a segurança de sistemas e aplicações.

A adoção de mecanismos de autenticação robustos, atualização de serviços, segmentação de rede, criptografia e monitoramento contínuo contribui significativamente para a redução dos riscos de segurança.

Além disso, os testes reforçaram a importância da validação manual dos resultados obtidos por ferramentas automatizadas.

As medidas apresentadas neste documento são recomendações de segurança e não foram implementadas ou testadas integralmente durante o laboratório.

---

## 9. Considerações Éticas

Todos os testes foram realizados exclusivamente em um ambiente virtual controlado, utilizando sistemas intencionalmente vulneráveis para fins educacionais.

Este projeto possui finalidade acadêmica e busca desenvolver conhecimentos em cibersegurança, análise de vulnerabilidades e proteção de sistemas.

Testes de segurança devem ser realizados somente em ambientes próprios ou mediante autorização expressa dos responsáveis.

---

## 10. Referências

- [OWASP](https://owasp.org/)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [NIST](https://www.nist.gov/)
- [MITRE ATT&CK — Brute Force](https://attack.mitre.org/techniques/T1110/)
- [Kali Linux](https://www.kali.org/)
- [Samba](https://www.samba.org/)
- [Wazuh](https://wazuh.com/)
- [Fail2ban](https://github.com/fail2ban/fail2ban)
