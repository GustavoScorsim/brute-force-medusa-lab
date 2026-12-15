
# 🔐 Laboratório de Cibersegurança — Brute Force com Medusa

![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![VirtualBox](https://img.shields.io/badge/VirtualBox-183A61?style=for-the-badge&logo=virtualbox&logoColor=white)
![Cybersecurity](https://img.shields.io/badge/Cybersecurity-000000?style=for-the-badge)

## 📋 Sobre o Projeto

Este projeto foi desenvolvido como parte de um desafio prático da DIO, com foco em cibersegurança, análise de vulnerabilidades de autenticação e medidas de mitigação.

O laboratório consiste na análise de serviços e aplicações intencionalmente vulneráveis, utilizando ferramentas de segurança disponíveis no Kali Linux.

Todos os testes foram realizados em um ambiente virtual controlado, exclusivamente para fins educacionais.

---

## 🎯 Objetivos

- Configurar um ambiente virtual de testes de segurança.
- Identificar serviços disponíveis na máquina de laboratório.
- Compreender o funcionamento de ataques de força bruta.
- Analisar vulnerabilidades de autenticação em serviços FTP, HTTP e SMB.
- Compreender os riscos associados a credenciais fracas e previsíveis.
- Validar resultados obtidos por ferramentas automatizadas.
- Identificar medidas de prevenção e mitigação.
- Documentar os resultados e evidências do laboratório.

---

## 🛠️ Ferramentas Utilizadas

| Ferramenta | Finalidade |
|---|---|
| Kali Linux | Sistema operacional utilizado nos testes de segurança |
| Metasploitable 2 | Máquina virtual intencionalmente vulnerável |
| Oracle VirtualBox | Virtualização do ambiente |
| Nmap | Identificação de portas e serviços |
| Medusa | Testes automatizados de autenticação |
| DVWA | Aplicação web intencionalmente vulnerável |
| Enum4linux | Enumeração de informações SMB |
| SMBClient | Validação de compartilhamentos SMB |
| FTP Client | Validação de autenticação FTP |
| Firefox DevTools | Análise de requisições HTTP |
| GitHub | Versionamento e documentação do projeto |

---

## 🖥️ Configuração do Ambiente

O ambiente foi configurado utilizando duas máquinas virtuais conectadas por meio de uma rede Host-only no VirtualBox.

Essa configuração permite a comunicação entre as máquinas do laboratório sem a necessidade de expor os serviços vulneráveis à rede externa.

### Máquinas virtuais

| Máquina | Endereço IP | Finalidade |
|---|---|---|
| Kali Linux | 192.168.56.102 | Estação de testes |
| Metasploitable 2 | 192.168.56.101 | Ambiente vulnerável |

### Configuração de rede

![Configuração de rede do Kali Linux](images/01-ambiente/01-kali-configuracao-rede.png)

### Endereço IP do Kali Linux

![Endereço IP do Kali Linux](images/01-ambiente/02-kali-endereco-ip.png)

### Endereço IP do Metasploitable 2

![Endereço IP do Metasploitable](images/01-ambiente/03-metasploitable-endereco-ip.png)

### Configuração de rede do Metasploitable 2

![Configuração de rede do Metasploitable](images/01-ambiente/04-metasploitable-configuracao-rede.png)

### Teste de conectividade

A comunicação entre as máquinas foi validada por meio de um teste ICMP, apresentando quatro pacotes enviados, quatro recebidos e 0% de perda.

![Teste de conectividade](images/01-ambiente/05-teste-conectividade.png)

---

## 🔎 Cenário 01 — Análise de Autenticação FTP

### Objetivo

Analisar a segurança do mecanismo de autenticação do serviço FTP e compreender os riscos associados à utilização de credenciais previsíveis.

### Metodologia

Inicialmente, foi realizado o reconhecimento dos serviços disponíveis na máquina vulnerável.

Posteriormente, foi conduzido um teste controlado de autenticação utilizando o Medusa, seguido da validação manual do acesso ao serviço FTP.

### Resultados

- Identificação do serviço FTP ativo.
- Identificação de credencial padrão válida.
- Autenticação manual bem-sucedida.
- Listagem de diretórios disponíveis.
- Identificação dos riscos associados à utilização de credenciais fracas e protocolos sem criptografia.

### Evidências

As capturas de tela do cenário estão disponíveis na pasta:

[📁 Evidências do cenário FTP](images/02-ftp/)

### Medidas de proteção recomendadas

- Substituição do FTP convencional por SFTP.
- Remoção de credenciais padrão.
- Utilização de senhas fortes.
- Limitação de tentativas de autenticação.
- Monitoramento de acessos.
- Atualização dos serviços.

---

## 🌐 Cenário 02 — Análise de Autenticação Web (DVWA)

### Objetivo

Analisar o mecanismo de autenticação de uma aplicação web intencionalmente vulnerável e compreender os riscos associados à utilização de credenciais previsíveis.

### Metodologia

O formulário de autenticação do DVWA foi analisado utilizando as ferramentas de desenvolvedor do navegador Firefox.

Também foi realizado um teste automatizado com Medusa, seguido de uma validação manual da autenticação pelo navegador.

### Resultados

- Identificação do formulário de autenticação.
- Análise das requisições HTTP.
- Identificação de comunicação sem criptografia.
- Confirmação manual de autenticação com credencial padrão.
- Identificação de limitações na execução do teste automatizado.

### Limitações do teste

Durante a execução do Medusa, foram apresentados avisos de parâmetros inválidos e possíveis falsos positivos.

Dessa forma, os resultados automatizados não foram considerados conclusivos.

A autenticação foi confirmada manualmente pelo navegador, reforçando a importância da validação dos resultados obtidos por ferramentas automatizadas.

### Evidências

[📁 Evidências do cenário DVWA](images/03-dvwa/)

### Medidas de proteção recomendadas

- Implementação de HTTPS.
- Autenticação multifator (MFA).
- Limitação de requisições (Rate Limiting).
- Bloqueio temporário após sucessivas falhas.
- Remoção de credenciais padrão.
- Monitoramento de atividades suspeitas.

---

## 📂 Cenário 03 — Análise de Autenticação SMB

### Objetivo

Analisar a exposição de informações e a segurança do mecanismo de autenticação do serviço SMB.

### Metodologia

Foi realizada uma enumeração do ambiente utilizando Enum4linux, permitindo identificar informações sobre usuários, grupos e configurações do serviço.

Posteriormente, foi realizado um teste controlado de autenticação com Medusa e uma validação dos compartilhamentos disponíveis utilizando SMBClient.

### Resultados

- Identificação do serviço SMB.
- Identificação de usuários e grupos.
- Identificação de sessões sem credenciais.
- Identificação de credencial padrão válida.
- Listagem dos compartilhamentos disponíveis.
- Identificação da utilização de protocolos e serviços legados.

A listagem dos compartilhamentos não comprova permissões de leitura ou escrita em todos os recursos apresentados.

### Evidências

[📁 Evidências do cenário SMB](images/04-smb/)

### Medidas de proteção recomendadas

- Desabilitar o protocolo SMBv1.
- Restringir sessões anônimas.
- Remover credenciais padrão.
- Atualizar o serviço Samba.
- Aplicar o princípio do menor privilégio.
- Implementar segmentação de rede.
- Revisar permissões de compartilhamentos.

---

## 📊 Resumo dos Resultados

| Cenário | Vulnerabilidade observada | Resultado |
|---|---|---|
| FTP | Credenciais padrão e previsíveis | Autenticação confirmada |
| DVWA | Credenciais padrão e ausência de HTTPS | Autenticação manual confirmada |
| SMB | Credenciais previsíveis e exposição de informações | Autenticação e listagem de compartilhamentos confirmadas |

Os resultados demonstram a importância da utilização de mecanismos robustos de autenticação, atualização de serviços e configurações adequadas de segurança.

---

## 🛡️ Medidas de Mitigação

Com base nas vulnerabilidades observadas durante o laboratório, foi elaborado um documento contendo recomendações de segurança, medidas preventivas e boas práticas de autenticação.

O documento aborda:

- Segurança de serviços FTP.
- Segurança de aplicações web.
- Segurança de serviços SMB.
- Políticas de autenticação.
- Monitoramento e detecção.
- Prevenção de ataques de força bruta.

[📄 Acessar documento completo de mitigação](docs/mitigacoes.md)

As medidas apresentadas são recomendações e não foram implementadas ou testadas integralmente durante o laboratório.

---

## 📁 Estrutura do Repositório

```text
brute-force-medusa-lab/
├── docs/
│   └── mitigacoes.md
├── images/
│   ├── 01-ambiente/
│   ├── 02-ftp/
│   ├── 03-dvwa/
│   └── 04-smb/
└── README.md
```

---

## 📚 Conhecimentos Adquiridos

Durante o desenvolvimento deste projeto, foram explorados os seguintes conhecimentos:

- Virtualização de sistemas operacionais.
- Configuração de redes virtuais.
- Reconhecimento de serviços de rede.
- Fundamentos de testes de segurança.
- Vulnerabilidades de autenticação.
- Conceitos de ataques de força bruta.
- Enumeração de serviços.
- Análise de requisições HTTP.
- Validação de resultados automatizados.
- Identificação de riscos de segurança.
- Estratégias de mitigação.
- Documentação técnica com Markdown.
- Versionamento de projetos utilizando GitHub.

---

## ✅ Conclusão

O desenvolvimento deste laboratório possibilitou compreender, na prática, como credenciais previsíveis, serviços desatualizados e configurações inadequadas podem comprometer a segurança de sistemas e aplicações.

Os testes realizados demonstraram a importância da adoção de políticas de autenticação robustas, mecanismos de proteção, atualização de serviços e monitoramento contínuo.

Além disso, o projeto reforçou a necessidade de interpretar criticamente os resultados fornecidos por ferramentas automatizadas de segurança.

A experiência contribuiu para o desenvolvimento de conhecimentos práticos em cibersegurança, análise de vulnerabilidades e proteção de ambientes computacionais.

---

## ⚠️ Aviso Legal e Ético

Este projeto possui finalidade exclusivamente educacional.

Todos os testes foram realizados em um ambiente virtual próprio e controlado, utilizando sistemas intencionalmente vulneráveis.

Nenhum sistema de terceiros foi utilizado como alvo.

Testes de segurança devem ser realizados exclusivamente em ambientes próprios ou mediante autorização expressa dos responsáveis.

---

## 🔗 Referências

- [DIO](https://www.dio.me/)
- [Kali Linux](https://www.kali.org/)
- [Metasploitable 2](https://docs.rapid7.com/metasploit/metasploitable-2/)
- [Medusa](https://github.com/jmk-foofus/medusa)
- [Nmap](https://nmap.org/)
- [OWASP](https://owasp.org/)

---

## 👨‍💻 Autor

**Gustavo Scorsim**

[![GitHub](https://img.shields.io/badge/GitHub-GustavoScorsim-181717?style=for-the-badge&logo=github)](https://github.com/GustavoScorsim)

Projeto desenvolvido como parte de um desafio prático de cibersegurança da DIO.
