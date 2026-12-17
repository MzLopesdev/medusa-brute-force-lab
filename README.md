
# Laboratório de Cybersecurity — Brute Force com Medusa

## Sobre o Projeto

Este projeto foi desenvolvido como parte de um desafio prático da Digital Innovation One (DIO), com o objetivo de compreender técnicas de força bruta, auditoria de credenciais e vulnerabilidades relacionadas aos mecanismos de autenticação.

Durante o laboratório, foram realizados testes em serviços FTP, HTTP e SMB, utilizando Kali Linux e a ferramenta Medusa em um ambiente virtualizado e controlado.

Além da execução dos testes, o projeto aborda a análise dos resultados e possíveis medidas de prevenção contra os ataques estudados.

## Objetivos

- Compreender o funcionamento de ataques de força bruta.
- Utilizar ferramentas de auditoria de segurança.
- Identificar credenciais fracas e padrões inseguros de autenticação.
- Analisar vulnerabilidades em diferentes protocolos de rede.
- Compreender o conceito de Password Spraying.
- Identificar possíveis falsos positivos.
- Documentar evidências e propor medidas de mitigação.

## Ambiente de Laboratório

| Tecnologia | Finalidade |
|---|---|
| Kali Linux | Sistema operacional utilizado para os testes |
| Metasploitable 2 | Máquina virtual propositalmente vulnerável |
| VMware Workstation | Virtualização do ambiente |
| Medusa v2.3 | Auditoria automatizada de credenciais |
| DVWA | Aplicação web vulnerável para fins educacionais |
| FTP Client | Validação de autenticação FTP |
| SMBClient | Enumeração de compartilhamentos SMB |
| Enum4linux | Enumeração de usuários, compartilhamentos e políticas de segurança SMB |

### Configuração do ambiente

- Máquina de testes: Kali Linux.
- Máquina alvo: Metasploitable 2.
- Endereço IP do alvo: `192.168.75.131`.
- Serviços analisados: FTP, HTTP e SMB.
- Ambiente de virtualização: VMware Workstation.

- ## Wordlists Utilizadas

Durante o laboratório, foram utilizadas listas reduzidas
de usuários e senhas para os testes de autenticação.

| Arquivo | Finalidade | Quantidade de registros |
|---|---|---:|
| users.txt | Lista de usuários | 4 |
| pass.txt | Lista de senhas | 4 |
| smb_users.txt | Lista de usuários SMB | 3 |
| senhas_spray.txt | Lista de senhas para Password Spraying | 4 |

As listas foram elaboradas exclusivamente para o ambiente
educacional, com o objetivo de demonstrar os riscos
associados à utilização de credenciais fracas e previsíveis.

## 1. Brute Force em FTP

O primeiro cenário consistiu na realização de uma auditoria de credenciais no serviço FTP da máquina Metasploitable 2.

Foram utilizadas listas simples de usuários e senhas para avaliar a existência de combinações de autenticação vulneráveis.

### Execução do teste

A ferramenta Medusa foi utilizada para automatizar as tentativas de autenticação no serviço FTP.

![Execução do teste FTP](images/Proof01.png)

### Resultado

Durante a execução, foi identificada uma combinação válida de usuário e senha padrão do ambiente de laboratório.

O resultado demonstra o risco associado à utilização de credenciais previsíveis e à ausência de mecanismos adequados de proteção contra tentativas repetidas de autenticação.

### Validação do acesso

Após a identificação das credenciais, foi realizada uma conexão ao serviço FTP para confirmar o resultado apresentado pela ferramenta.

![Validação do acesso FTP](images/Proof02.png)

O servidor retornou a mensagem `230 Login successful`, confirmando que a autenticação foi realizada com sucesso.

Também foi identificada a utilização do serviço vsFTPd 2.3.4.

## 2. Auditoria de Autenticação Web — DVWA

O segundo cenário consistiu na realização de tentativas automatizadas de autenticação no formulário de login do DVWA (Damn Vulnerable Web Application).

O objetivo foi compreender como aplicações web podem apresentar vulnerabilidades relacionadas à utilização de senhas fracas e à ausência de mecanismos de proteção contra tentativas automatizadas.

### Execução do teste

Foi utilizado o módulo HTTP do Medusa para realizar testes de autenticação no formulário web.

![Teste de autenticação DVWA](images/Proof03.png)

### Análise dos resultados

Durante a execução, a ferramenta apresentou diversas combinações de credenciais como válidas.

Entretanto, esses resultados podem representar falsos positivos, uma vez que diferentes respostas HTTP e comportamentos da aplicação podem interferir na interpretação das tentativas de autenticação.

Não foi registrada uma validação manual dessas credenciais.

Esse cenário demonstrou a importância de não confiar exclusivamente nos resultados de ferramentas automatizadas, sendo necessário analisar e validar os resultados antes de confirmar uma vulnerabilidade.

## 3. Auditoria de Credenciais SMB

O terceiro cenário teve como objetivo analisar a segurança das credenciais utilizadas pelo serviço SMB (Server Message Block).

O protocolo SMB permite o compartilhamento de arquivos, diretórios e outros recursos entre dispositivos conectados a uma rede.

Durante o laboratório, também foi estudado o conceito de Password Spraying, técnica que consiste em testar um conjunto reduzido de senhas comuns em diferentes contas de usuário.

### Enumeração de usuários com Enum4linux

Foi utilizada a ferramenta Enum4linux v0.9.1 para
identificar informações sobre o serviço SMB da máquina
Metasploitable 2.

A enumeração permitiu identificar 35 contas de usuários
na listagem principal, além de informações sobre o
servidor e suas políticas de autenticação.

#### Informações identificadas

| Informação | Resultado |
|---|---|
| Hostname | METASPLOITABLE |
| Workgroup | WORKGROUP |
| Serviço | Samba 3.0.20-Debian |
| Usuários enumerados | 35 |
| Complexidade de senhas | Desativada |
| Bloqueio por tentativas | Não definido |
| Sessões anônimas | Permitidas |

Os resultados demonstram a importância de restringir
a exposição de informações internas e implementar
políticas adequadas de autenticação.

O registro da enumeração está disponível no diretório
[logs](./logs).

### Execução do teste

Foram utilizadas listas reduzidas de usuários e senhas para realizar uma auditoria de autenticação no serviço SMB por meio do Medusa.

![Auditoria de credenciais SMB](images/Proof04.png)

### Resultado

A ferramenta identificou uma combinação válida de credenciais no serviço SMB.

O resultado evidencia os riscos relacionados à utilização de senhas fracas, credenciais padrão e configurações inadequadas de autenticação.

A ordem das tentativas registrada nas evidências não permite confirmar a execução do Password Spraying em seu formato clássico.

## 4. Enumeração de Compartilhamentos SMB

Após a identificação das credenciais, foi utilizada a ferramenta SMBClient para verificar os compartilhamentos disponibilizados pelo servidor.

![Enumeração de compartilhamentos SMB](images/Proof05.png)

### Compartilhamentos identificados

| Compartilhamento | Tipo |
|---|---|
| print$ | Disk |
| tmp | Disk |
| opt | Disk |
| IPC$ | IPC |
| ADMIN$ | IPC |
| msfadmin | Disk |

Também foi identificada a utilização do Samba 3.0.20-Debian.

A enumeração permitiu compreender como credenciais vulneráveis podem facilitar a descoberta de recursos internos de uma rede.

A listagem dos compartilhamentos não significa, necessariamente, que o usuário possui permissão de leitura ou escrita em todos os recursos identificados.

## 5. Resultados Obtidos

| Serviço | Resultado | Status |
|---|---|---|
| FTP | Credenciais identificadas | Confirmado |
| FTP | Autenticação validada | Confirmado |
| HTTP / DVWA | Possíveis credenciais identificadas | Não validado |
| SMB | Credenciais identificadas | Confirmado |
| SMB | Enumeração de compartilhamentos | Confirmado |

## 6. Vulnerabilidades e Riscos

Com base nos testes realizados, foi possível identificar e discutir os seguintes riscos de segurança:

- Utilização de credenciais padrão.
- Utilização de senhas fracas e previsíveis.
- Exposição de serviços de rede.
- Utilização de versões antigas de serviços.
- Possibilidade de tentativas automatizadas de autenticação.
- Exposição de informações sobre compartilhamentos de rede.
- Possibilidade de acesso não autorizado.

## 7. Recomendações de Mitigação

### Segurança de credenciais

- Utilizar senhas fortes, longas e exclusivas.
- Alterar credenciais padrão.
- Implementar autenticação multifator (MFA), quando disponível.
- Evitar a reutilização de senhas.
- Implementar políticas de segurança de credenciais.

### Proteção contra força bruta

- Limitar tentativas consecutivas de autenticação.
- Implementar bloqueios temporários de contas.
- Utilizar mecanismos de Rate Limiting.
- Monitorar tentativas de login suspeitas.
- Implementar ferramentas de proteção, como Fail2Ban, quando aplicável.

### Segurança de serviços e redes

- Manter sistemas e serviços atualizados.
- Desabilitar serviços desnecessários.
- Substituir FTP por alternativas seguras, como SFTP.
- Utilizar HTTPS em aplicações web.
- Desabilitar protocolos obsoletos, como SMBv1.
- Implementar regras de firewall.
- Segmentar a rede.
- Aplicar o princípio do menor privilégio.

## 8. Aprendizados Adquiridos

A realização deste projeto permitiu desenvolver conhecimentos práticos relacionados à segurança da informação, administração de sistemas Linux e protocolos de rede.

Entre os principais aprendizados, destacam-se:

- Funcionamento de ataques de força bruta.
- Conceitos de Password Spraying.
- Utilização do Kali Linux.
- Auditoria de credenciais com Medusa.
- Funcionamento dos protocolos FTP, HTTP e SMB.
- Validação de resultados de ferramentas automatizadas.
- Identificação de possíveis falsos positivos.
- Enumeração de recursos de rede.
- Documentação técnica de testes de segurança.
- Medidas de prevenção e mitigação de vulnerabilidades.

## 9. Estrutura do Repositório

```text
medusa-brute-force-lab/
├── README.md
├── images/
│   ├── Proof01.png
│   ├── Proof02.png
│   ├── Proof03.png
│   ├── Proof04.png
│   └── Proof05.png
├── wordlists/
│   ├── users.txt
│   ├── pass.txt
│   ├── smb_users.txt
│   └── senhas_spray.txt
└── logs/
    └── enum4_output.txt
```

## 10. Considerações Finais

Este laboratório demonstrou a importância da implementação de mecanismos seguros de autenticação e da adoção de boas práticas de segurança da informação.

Os testes realizados permitiram compreender como credenciais fracas e serviços desatualizados podem representar riscos para sistemas e redes corporativas.

Também foi possível compreender que a utilização de ferramentas automatizadas deve ser acompanhada de análise crítica e validação dos resultados.

O projeto contribuiu para o desenvolvimento de conhecimentos fundamentais em Cybersecurity, segurança ofensiva, segurança defensiva e administração de redes.

## Referências

- [Digital Innovation One (DIO)](https://www.dio.me/)
- [Kali Linux](https://www.kali.org/)
- [Medusa](https://github.com/jmk-foofus/medusa)
- [DVWA](https://github.com/digininja/DVWA)
- [Metasploitable 2](https://docs.rapid7.com/metasploit/metasploitable-2/)
- [OWASP](https://owasp.org/)
- [Samba](https://www.samba.org/)

## Aviso Legal

Todos os testes apresentados neste repositório foram realizados em um ambiente virtualizado, controlado e destinado exclusivamente a fins educacionais.

O conteúdo possui finalidade de aprendizado e conscientização sobre segurança da informação. A realização de testes de segurança em sistemas de terceiros exige autorização prévia.

---

Projeto desenvolvido para o desafio de Cybersecurity da Digital Innovation One (DIO).
