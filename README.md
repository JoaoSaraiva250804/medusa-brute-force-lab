# Simulando Ataques de Brute Force com Medusa e Kali Linux

## Sobre o Projeto

Este projeto foi desenvolvido como parte do desafio prático da formação **AWS e Cibersegurança**, da Digital Innovation One (DIO).

O objetivo é estudar ataques de força bruta (*Brute Force*), compreender o funcionamento da ferramenta Medusa e conhecer técnicas de auditoria de autenticação em diferentes serviços, como FTP, aplicações Web e SMB.

A proposta também aborda os riscos associados ao uso de senhas fracas e as principais estratégias de prevenção contra tentativas não autorizadas de acesso.

**Modalidade:** Estudo documental e demonstrativo.

**Ambiente utilizado:** Windows, com pesquisa e documentação teórica, sem instalação de ferramentas ou execução de ataques.

## Objetivos

- Compreender o funcionamento dos ataques de força bruta.
- Diferenciar Brute Force, Password Spraying e Credential Stuffing.
- Conhecer o Kali Linux e a ferramenta Medusa.
- Estudar cenários de autenticação em FTP, aplicações Web e SMB.
- Compreender o funcionamento das wordlists.
- Identificar vulnerabilidades relacionadas à autenticação.
- Conhecer estratégias de mitigação e proteção.
- Documentar os conhecimentos adquiridos utilizando GitHub e Markdown.

## 1. Conceitos Fundamentais

### Brute Force

O ataque de força bruta consiste em realizar diversas tentativas de autenticação utilizando diferentes combinações de usuários e senhas, até encontrar uma combinação válida.

Esse tipo de ataque pode explorar contas que utilizam senhas fracas, previsíveis ou muito comuns.

### Password Spraying

Consiste em testar uma mesma senha contra várias contas de usuários.

Diferentemente do Brute Force tradicional, que pode testar diversas senhas para uma única conta, o Password Spraying distribui as tentativas entre diferentes usuários.

Essa estratégia procura evitar mecanismos de bloqueio que são acionados após várias tentativas consecutivas em uma única conta.

### Credential Stuffing

É uma técnica que utiliza combinações de usuários e senhas previamente obtidas em vazamentos de dados para tentar acessar outros serviços.

Seu funcionamento depende principalmente da reutilização de senhas pelos usuários.

## 2. Ferramentas e Tecnologias

### Kali Linux

Distribuição Linux baseada em Debian, desenvolvida para atividades de segurança da informação, auditoria, análise de vulnerabilidades e testes de invasão autorizados.

Disponibiliza diversas ferramentas utilizadas por profissionais de cibersegurança.

### Medusa

Medusa é uma ferramenta de código aberto utilizada para testes de autenticação em diferentes serviços de rede.

Seu funcionamento permite avaliar a resistência de mecanismos de autenticação por meio de tentativas controladas de acesso.

### Outras ferramentas estudadas

- **Hydra:** ferramenta utilizada para auditoria de autenticação em diferentes protocolos.
- **Ncrack:** ferramenta voltada para testes de autenticação em serviços de rede.
- **John the Ripper:** ferramenta utilizada para auditoria e análise de senhas.
- **WPScan:** ferramenta de análise de segurança de instalações WordPress.
- **Patator:** ferramenta modular para testes de segurança em diferentes serviços.
- **Nmap:** ferramenta utilizada para descoberta de dispositivos e identificação de serviços em redes.

### Metasploitable 2

Máquina virtual intencionalmente vulnerável, utilizada em laboratórios de segurança para estudar serviços, configurações inseguras e vulnerabilidades.

### DVWA

O Damn Vulnerable Web Application é uma aplicação web vulnerável desenvolvida para fins educacionais.

Permite estudar diferentes falhas de segurança em aplicações web, incluindo problemas relacionados à autenticação.

### VirtualBox

Software de virtualização que permite executar diferentes sistemas operacionais em máquinas virtuais no mesmo computador.

## 3. Cenários de Ataque Estudados

### 3.1. Ataque de força bruta em FTP

O FTP (File Transfer Protocol) é um protocolo utilizado para transferência de arquivos entre computadores.

Um serviço FTP com autenticação fraca pode permitir que usuários não autorizados descubram credenciais válidas.

Neste cenário, o estudo considera:

- Identificação do serviço FTP.
- Compreensão do processo de autenticação.
- Utilização de wordlists fictícias.
- Funcionamento da ferramenta Medusa.
- Identificação dos riscos de senhas previsíveis.

### 3.2. Tentativas automatizadas em formulários Web

Aplicações web frequentemente utilizam formulários de login para autenticar seus usuários.

Quando esses formulários não possuem mecanismos adequados de proteção, podem ficar expostos a tentativas automatizadas de descoberta de senhas.

O estudo considera:

- Funcionamento dos formulários de autenticação.
- Validação de credenciais.
- Importância de limitar tentativas de login.
- Proteção contra automação maliciosa.
- Utilização do DVWA como referência de laboratório.

### 3.3. Password Spraying em SMB

O SMB (Server Message Block) é um protocolo utilizado para compartilhamento de arquivos, impressoras e outros recursos em redes.

Configurações inadequadas e senhas fracas podem facilitar tentativas não autorizadas de autenticação.

O cenário estudado aborda:

- Funcionamento do protocolo SMB.
- Enumeração de usuários.
- Conceito de Password Spraying.
- Riscos de credenciais previsíveis.
- Importância do controle de acesso.

## 4. Wordlists

Wordlists são arquivos de texto que armazenam listas de palavras, nomes de usuários ou senhas utilizadas em auditorias de segurança.

São recursos importantes para compreender como ferramentas de teste de autenticação trabalham com conjuntos de possíveis credenciais.

Para fins demonstrativos, foram planejados dois arquivos fictícios.

**users.txt**

```text
usuario_teste
admin_lab
operador_lab
```

**passwords.txt**

```text
SenhaTeste123
Laboratorio2026
AcessoDemonstrativo
```

As informações acima são fictícias e não representam credenciais reais.

## 5. Funcionamento do Medusa

O Medusa permite realizar testes de autenticação em serviços compatíveis por meio de módulos específicos.

Sua estrutura geral de utilização envolve:

- Identificação do serviço que será avaliado.
- Definição do endereço do ambiente autorizado.
- Seleção do usuário ou arquivo de usuários.
- Seleção da senha ou arquivo de senhas.
- Escolha do módulo correspondente ao serviço.
- Análise dos resultados apresentados.

A ferramenta deve ser utilizada exclusivamente em ambientes próprios ou com autorização explícita para testes.

## 6. Vulnerabilidades e Riscos Identificados

Os cenários estudados demonstram como configurações inadequadas de autenticação podem comprometer a segurança de sistemas.

Entre os principais riscos estão:

- Utilização de senhas simples e previsíveis.
- Reutilização de credenciais em diferentes serviços.
- Ausência de mecanismos de bloqueio ou limitação de tentativas.
- Falta de monitoramento de eventos de autenticação.
- Exposição desnecessária de serviços de rede.
- Configurações inadequadas de permissões e acessos.

## 7. Medidas de Mitigação

Para reduzir os riscos associados aos ataques de força bruta, algumas medidas são fundamentais:

**Autenticação multifator (MFA):** adiciona uma camada extra de segurança ao processo de autenticação.

**Políticas de senhas:** estabelecer requisitos para criação de senhas fortes e evitar credenciais previsíveis.

**Limitação de tentativas:** implementar mecanismos que controlem a quantidade de tentativas de autenticação.

**Monitoramento de logs:** acompanhar eventos de login, tentativas malsucedidas e comportamentos suspeitos.

**Bloqueio e proteção de contas:** implementar mecanismos de proteção contra tentativas excessivas de autenticação, considerando também os riscos de bloqueio malicioso.

**Controle de acesso:** restringir o acesso aos serviços e recursos somente aos usuários autorizados.

**Proteção de protocolos:** utilizar protocolos seguros e evitar a transmissão de credenciais sem criptografia.

## 8. Resultados e Aprendizados

O desenvolvimento deste estudo permitiu organizar e compreender conceitos importantes relacionados à segurança da autenticação.

Os principais aprendizados incluem:

- Diferenças entre os principais tipos de ataques a credenciais.
- Funcionamento geral de ferramentas de auditoria como Medusa, Hydra e Ncrack.
- Importância das wordlists em testes de segurança.
- Riscos associados a serviços FTP, aplicações Web e SMB.
- Necessidade de políticas de segurança e monitoramento contínuo.
- Importância da documentação técnica para compartilhar conhecimentos.

**Observação:** este projeto possui caráter documental. Não foram realizadas instalações, execuções de ferramentas ou simulações práticas de ataques.

## 9. Referências

- [Kali Linux - Site Oficial](https://www.kali.org/)
- [Medusa - Documentação](http://www.foofus.net/jmk/medusa/medusa.html)
- [DVWA - Damn Vulnerable Web Application](http://www.dvwa.co.uk/)
- [Nmap - Documentação Oficial](https://nmap.org/book/)
- [GitHub Docs](https://docs.github.com/)

## 10. Considerações Finais

A segurança da autenticação é um dos elementos fundamentais para a proteção de sistemas e informações.

O estudo de ataques como Brute Force, Password Spraying e Credential Stuffing permite compreender como credenciais podem ser exploradas e por que medidas preventivas são necessárias.

Este projeto representa uma etapa de aprendizado em cibersegurança, reunindo conceitos, ferramentas, cenários de risco e estratégias de mitigação.

---

**Projeto desenvolvido para fins educacionais - Digital Innovation One (DIO).**
