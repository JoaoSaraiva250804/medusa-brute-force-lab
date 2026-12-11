# Cenário 1: Auditoria de Autenticação FTP

## 1. Introdução

O FTP (File Transfer Protocol) é um protocolo utilizado para transferir arquivos entre computadores por meio de uma rede.

Serviços FTP que utilizam senhas fracas ou configurações inadequadas podem estar sujeitos a tentativas de acesso não autorizado.

## 2. Objetivo

Compreender como ataques de força bruta podem afetar serviços FTP e conhecer o funcionamento de ferramentas de auditoria, como o Medusa.

## 3. Funcionamento do cenário

Em um laboratório controlado, o processo de avaliação pode envolver:

1. Identificação do serviço FTP.
2. Verificação da disponibilidade do serviço.
3. Análise dos mecanismos de autenticação.
4. Utilização de wordlists fictícias.
5. Avaliação dos riscos associados às credenciais fracas.

O Medusa possui suporte a módulos específicos para diferentes serviços, incluindo FTP.

## 4. Exemplo conceitual

Uma auditoria de autenticação FTP utiliza informações previamente definidas para avaliar se as políticas de senhas são suficientemente resistentes.

As listas fictícias utilizadas neste projeto estão disponíveis em `wordlists/users.txt` e `wordlists/passwords.txt`.

## 5. Possíveis vulnerabilidades

- Senhas fracas.
- Ausência de criptografia na transmissão de credenciais.
- Contas sem necessidade de acesso ao serviço.
- Falta de monitoramento de tentativas malsucedidas.
- Configurações inadequadas de permissões.

## 6. Medidas de mitigação

- Priorizar SFTP ou FTPS em vez de FTP sem criptografia.
- Utilizar senhas fortes e exclusivas.
- Restringir o acesso por rede e por usuário.
- Monitorar tentativas de autenticação.
- Desabilitar contas e serviços desnecessários.

## 7. Conclusão

O estudo demonstra a importância de proteger serviços de transferência de arquivos contra acessos não autorizados, especialmente quando utilizam mecanismos de autenticação vulneráveis.
