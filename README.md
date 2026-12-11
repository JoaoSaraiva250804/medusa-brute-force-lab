# Simulando Ataques de Brute Force com Medusa e Kali Linux

## Sobre o Projeto

Este projeto foi desenvolvido como parte do desafio da formação **AWS e Cibersegurança**, da Digital Innovation One (DIO).

O objetivo é estudar ataques de força bruta (*Brute Force*), compreender o funcionamento da ferramenta Medusa e conhecer técnicas de auditoria de autenticação em diferentes serviços, como FTP, aplicações Web e SMB.

A documentação também aborda os riscos associados ao uso de senhas fracas e as principais estratégias de prevenção contra tentativas não autorizadas de acesso.

**Modalidade:** Estudo documental e demonstrativo.

**Sistema utilizado:** Windows.

**Metodologia:** Pesquisa, estudo conceitual e documentação técnica, sem instalação de ferramentas ou execução prática de ataques.

## Objetivos

- Compreender o funcionamento dos ataques de força bruta.
- Diferenciar Brute Force, Password Spraying e Credential Stuffing.
- Conhecer o Kali Linux e a ferramenta Medusa.
- Estudar cenários de autenticação em FTP, aplicações Web e SMB.
- Compreender o funcionamento das wordlists.
- Identificar vulnerabilidades relacionadas à autenticação.
- Conhecer estratégias de mitigação e proteção.

## Conteúdos do Projeto

### 1. Fundamentos

- [Introdução à Segurança de Autenticação](docs/01-introducao.md)
- [Principais Tipos de Ataques](docs/02-tipos-de-ataques.md)

### 2. Ferramentas

- [Ferramentas de Auditoria em Cibersegurança](docs/03-ferramentas.md)

### 3. Cenários de Ataque

- [Auditoria de Autenticação FTP](docs/04-cenarios-ftp.md)
- [Auditoria de Autenticação em Aplicações Web (DVWA)](docs/04-cenarios-dvwa.md)
- [Password Spraying e Auditoria SMB](docs/04-cenarios-smb.md)

### 4. Recursos e Proteção

- [Estudo sobre Wordlists](docs/05-wordlists.md)
- [Estratégias de Mitigação](docs/06-mitigacoes.md)

### 5. Encerramento

- [Conclusão do Projeto](docs/07-conclusao.md)

## Estrutura do Repositório

```text
medusa-brute-force-lab/
│
├── README.md
│
├── docs/
│   ├── 01-introducao.md
│   ├── 02-tipos-de-ataques.md
│   ├── 03-ferramentas.md
│   ├── 04-cenarios-ftp.md
│   ├── 04-cenarios-dvwa.md
│   ├── 04-cenarios-smb.md
│   ├── 05-wordlists.md
│   ├── 06-mitigacoes.md
│   └── 07-conclusao.md
│
└── wordlists/
    ├── users.txt
    └── passwords.txt
```

## Ferramentas e Tecnologias Estudadas

- Kali Linux
- Medusa
- Hydra
- Ncrack
- John the Ripper
- WPScan
- Patator
- Nmap
- Metasploitable 2
- DVWA
- VirtualBox
- GitHub e Markdown

## Medidas de Segurança Abordadas

- Autenticação multifator (MFA).
- Políticas de senhas fortes.
- Limitação de tentativas de autenticação.
- Monitoramento de logs.
- Controle de acesso.
- Proteção de serviços de rede.
- Resposta a incidentes.

## Observação sobre a Metodologia

Por limitações do ambiente disponível, o projeto foi adaptado para um formato documental e demonstrativo.

Não foram instalados Kali Linux, VirtualBox ou outras ferramentas. Também não foram executados ataques ou testes práticos de autenticação.

Os cenários apresentados são conceituais e os usuários e senhas das wordlists são fictícios.

## Referências

- [Kali Linux - Site Oficial](https://www.kali.org/)
- [Medusa - Documentação](http://www.foofus.net/jmk/medusa/medusa.html)
- [DVWA - Damn Vulnerable Web Application](http://www.dvwa.co.uk/)
- [Nmap - Documentação Oficial](https://nmap.org/book/)
- [GitHub Docs](https://docs.github.com/)

## Considerações Finais

O estudo permitiu compreender diferentes técnicas de ataques a credenciais, conhecer ferramentas utilizadas em auditorias de segurança e identificar estratégias de proteção.

A documentação reúne os principais conceitos relacionados à segurança de autenticação e demonstra a importância de práticas preventivas para proteger sistemas, redes e informações.

---

**Projeto desenvolvido para fins educacionais como parte da formação AWS e Cibersegurança da Digital Innovation One (DIO).**
