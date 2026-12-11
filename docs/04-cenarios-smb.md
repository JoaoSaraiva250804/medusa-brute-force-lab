# Cenário 3: Password Spraying e Auditoria SMB

## 1. Introdução

O SMB (Server Message Block) é um protocolo de comunicação utilizado principalmente para compartilhamento de arquivos, impressoras e outros recursos em redes.

Em ambientes corporativos, configurações inadequadas de autenticação podem representar riscos à segurança das informações.

## 2. Objetivo

Compreender o funcionamento do Password Spraying, conhecer o conceito de enumeração de usuários e identificar os riscos relacionados à autenticação SMB.

## 3. Enumeração de usuários

A enumeração de usuários consiste na identificação de contas existentes em determinado ambiente.

Quando informações sobre contas são expostas indevidamente, elas podem ser utilizadas para planejar tentativas de acesso não autorizado.

Por isso, é importante restringir a exposição de informações sobre usuários e recursos compartilhados.

## 4. Password Spraying

O Password Spraying consiste em testar uma mesma senha contra diferentes contas.

Exemplo conceitual:

- Usuário A: senha fictícia.
- Usuário B: senha fictícia.
- Usuário C: senha fictícia.

O objetivo de quem realiza esse ataque é encontrar contas que utilizam credenciais previsíveis.

Diferentemente do Brute Force tradicional, o Password Spraying distribui as tentativas entre diversas contas, em vez de concentrá-las em apenas um usuário.

## 5. Relação com o SMB

Em um ambiente que utiliza SMB, credenciais comprometidas podem permitir acesso indevido a arquivos e recursos compartilhados, dependendo das permissões da conta.

A ferramenta Medusa possui suporte a módulos relacionados à autenticação SMB.

## 6. Possíveis vulnerabilidades

- Senhas fracas ou reutilizadas.
- Contas com permissões excessivas.
- Compartilhamentos sem controle adequado.
- Falta de monitoramento.
- Exposição desnecessária de informações de usuários.

## 7. Medidas de mitigação

- Implementar autenticação multifator quando aplicável.
- Utilizar políticas de senhas fortes.
- Restringir permissões de compartilhamento.
- Monitorar eventos de autenticação.
- Desabilitar protocolos e configurações inseguras.
- Aplicar políticas de bloqueio e proteção de contas.
- Manter sistemas atualizados.

## 8. Conclusão

O estudo do SMB e do Password Spraying demonstra a importância de proteger contas, compartilhamentos e serviços de rede. O controle de permissões e o monitoramento de autenticação são fundamentais para reduzir riscos em ambientes corporativos.
