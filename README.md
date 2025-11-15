Estudo Teórico de Ataques de Força Bruta com Medusa

Este repositório documenta a realização do desafio de projeto da DIO. Este projeto segue a abordagem flexível proposta, focando em documentar em detalhes o estudo e os exemplos de código associados ao cenário de pentest.
O objetivo deste documento é, portanto, demonstrar a compreensão teórica dos ataques de força bruta, do uso de ferramentas como Medusa e Nmap, e, o mais importante, das estratégias de mitigação.

 1. O Ambiente de Laboratório (Teórico)

O cenário proposto envolveria a configuração de um laboratório de pentest seguro. A arquitetura desse ambiente é a base de qualquer teste de segurança ético e seria composta por:

- Software de Virtualização: O "hospedeiro" que permite a criação de máquinas virtuais (VMs) isoladas.
- Máquina Atacante: Uma VM com o sistema operacional focado em pentest, contendo todas as ferramentas necessárias (Medusa, Nmap, etc.).
- Máquina-Alvo  Metasploitable 2: Uma VM intencionalmente vulnerável, servindo como um "saco de pancadas" legal e seguro para os testes.
- Configuração de Rede: Este é um ponto crucial. A rede "Host-Only" criaria uma "bolha" onde as VMs atacante e alvo poderiam se comunicar, mas estariam isoladas da rede principal e da internet. Isso garante que os testes não afetem outros dispositivos e que as VMs vulneráveis não sejam expostas a ataques reais.

2. Ferramentas e Conceitos-Chave

O desafio se concentra em demonstrar o entendimento de conceitos específicos:

Nmap (Network Mapper):
    - Função:A principal ferramenta de reconhecimento (Discovery).
    - Uso no Cenário: Antes de atacar, o Nmap seria usado para "escanear" o IP da máquina-alvo (Metasploitable 2) para descobrir quais portas estão abertas e quais serviços estão rodando nelas (ex: `nmap -sV 192.168.56.101`). Isso confirmaria os alvos: Porta 21 (FTP), Porta 80 (HTTP), Porta 445 (SMB).

Medusa:
    - Função:** Um utilitário de linha de comando modular e rápido para ataques de força bruta paralela. Sua principal vantagem é a capacidade de testar múltiplas combinações de usuário/senha contra diversos serviços simultaneamente.

Ataque de Força Bruta vs. Password Spraying:
    Força Bruta (Brute Force): Foca em um usuário e tenta milhares de senhas contra ele (ex: Usuário `admin` + lista `rockyou.txt`).
    Password Spraying: Foca em uma senha e a tenta contra milhares de usuários. É mais lento, mas muito mais discreto e eficaz em ambientes corporativos onde senhas comuns como `Verao2024!` são frequentes. O desafio propõe isso para o SMB.

3.  Análise dos Cenários de Ataque (Estudo)

Aqui detalhamos como os ataques seriam executados teoricamente.
Cenário 1: Força Bruta em FTP (Porta 21)

- Vulnerabilidade: O Metasploitable 2 executa um serviço FTP (`vsftpd`) com uma conta de usuário (`msfadmin`) que usa uma senha idêntica (`msfadmin`). Esta é uma falha de configuração de "crencial padrão".
- Comando Teórico (Medusa):
    (bash)
    # -h: Host (alvo)
    # -U: Arquivo de lista de usuários (usuarios.txt)
    # -P: Arquivo de lista de senhas (senhas.txt) 
    # -M: Módulo de serviço (ftp)
    
    medusa -h 192.168.56.101 -U usuarios.txt -P senhas.txt -M ftp
   
 Resultado Esperado: O Medusa testaria as combinações e, ao encontrar `msfadmin:msfadmin`, reportaria: `[SUCCESS] - Found account [msfadmin:msfadmin]`.

Cenário 2: Força Bruta em Formulário Web (DVWA)

- Vulnerabilidade: O DVWA (Damn Vulnerable Web Application) na máquina-alvo possui um formulário de login (em nível "Low") sem qualquer proteção contra automação (como CAPTCHA ou limite de tentativas).
- Comando Teórico (Medusa): Este comando é mais complexo, pois o Medusa precisa simular um navegador.
    (bash)
    # -M web-form: Módulo para formulários web
    # -m FORM: A URL da página de login
    # -m PARAMS: Os parâmetros que o formulário envia (%USER% e %PASS% são placeholders)
    # -m DENY: A string de texto que aparece na página quando o login falha (assim o Medusa sabe que errou)
    # -m T: Headers, crucial para enviar o Cookie de sessão (ex: PHPSESSID e security=low)
    
    medusa -h 192.168.56.101 -U usuarios.txt -P senhas.txt -M web-form \
    -m FORM:"/dvwa/vulnerabilities/brute/" \
    -m PARAMS:"username=%USER%&password=%PASS%&Login=Login" \
    -m DENY:"Login failed" \
    -m T:"Cookie: PHPSESSID=...; security=low"
    
- Resultado Esperado: O Medusa identificaria a credencial `admin:password`.

Cenário 3: Password Spraying em SMB (Porta 445)

- Vulnerabilidade: Reutilização de senha. O mesmo usuário `msfadmin` que tem acesso ao FTP provavelmente tem acesso ao SMB (serviço de compartilhamento de arquivos do Windows/Samba) com a mesma senha.
- Comando Teórico (Medusa)
    (bash)
    # -p: Define uma *única* senha para o "spraying"
    # -U: Lista de usuários para testar
    # -M: Módulo (smbnt - SMB para Samba/Windows)
    
    medusa -h 192.168.56.101 -U usuarios.txt -p 'msfadmin' -M smbnt
    
- Resultado Esperado: O Medusa testaria a senha `'msfadmin'` contra todos os usuários da lista e encontraria uma correspondência para o usuário `msfadmin`.

4.  Recomendações de Mitigação (Defesa)

Esta é a parte mais crítica do estudo. Como um profissional de Blue Team (defesa) impediria esses ataques?

1.  Contra o Cenário 1 (FTP):
    - Eliminar Credenciais Padrão: A primeira ação em qualquer sistema deve ser trocar todas as senhas padrão. A senha `msfadmin` nunca deveria existir.
    - Usar Protocolos Seguros: Desativar o FTP por completo e substituí-lo por SFTP (que usa o SSH), que criptografa a conexão e é mais resistente.
    - Firewall: Restringir o acesso ao serviço de FTP/SFTP apenas a IPs conhecidos e confiáveis.

2.  Contra o Cenário 2 (Web):
    - Implementar CAPTCHA: A solução mais eficaz contra a automação. Um simples "Não sou um robô" quebraria o script do Medusa.
    - Rate Limiting (Limite de Tentativas): Bloquear um endereço IP após 5 tentativas de login falhas por, por exemplo, 10 minutos. Isso tornaria o ataque de força bruta inviável.
    - Autenticação Multifator (MFA): A defesa definitiva. Mesmo que o atacante descubra a senha (`admin:password`), ele não conseguiria o acesso sem o segundo fator (ex: código do Google Authenticator).

3.  Contra o Cenário 3 (SMB):
    - Política de Senhas Fortes: Exigir senhas complexas (comprimento, caracteres especiais, etc.) e proibir a reutilização de senhas entre serviços.
    - Account Lockout (Bloqueio de Contas): Assim como o Rate Limiting, mas no nível do diretório (Active Directory, Samba). Se uma conta falhar o login 5 vezes, ela é bloqueada até que um administrador a libere. Isso para imediatamente ataques de *password spraying*.
    - Segmentação de Rede: O serviço SMB (Porta 445) é um dos mais perigosos e visados. Ele NUNCA deve ser exposto à internet e, idealmente, deve ser restrito apenas a máquinas que precisam dele.

. Perfeito Guys .......................................................................................................................................................................................................
