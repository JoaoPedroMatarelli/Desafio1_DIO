# Desafio1_DIO

Após realizar um scan com nmap da rede 
nmap -sn 192.168.56.0/24
Foi encontrada uma maquina com o ip 192.168.56.101
Após isso realizamos um varredura das portas e identificamos algumas portas abertas
<img width="671" height="516" alt="image" src="https://github.com/user-attachments/assets/06a0dcb3-d240-4777-b476-e3d671aa2202" />


Apos isso utilizamos o nosso dicionario de usuarios e senha para realizar um brute force no serviço ssh que esta na porta padrão 22
utilizando o comando
medusa -h 192.168.56.101 -U usuarios.txt -P senhas.txt -M ssh -O resultado.txt
Realizando um cat no arquivo obtemos o seguinte resultado
# Medusa v.2.3 (2026-12-01 20:36:18)
# medusa -h 192.168.56.101 -U usuarios.txt -P senhas.txt -M ssh -O resultado.txt -t 6 
2026-12-01 20:45:33 ACCOUNT FOUND: [ssh] Host: 192.168.56.101 User: msfadmin Password: msfadmin [SUCCESS]
# Medusa has finished (2026-12-01 20:45:35).
onde conseguimos as credenciais para realizar o login
E com isso conseguimos acesso total ao alvo
<img width="932" height="495" alt="image" src="https://github.com/user-attachments/assets/065149e3-0a9f-4e24-9e7e-5fcb4840592b" />

algumas informaçoes obtidas
<img width="1112" height="361" alt="image" src="https://github.com/user-attachments/assets/e5e383bd-1b76-433f-995c-7953b4ac58b7" />


Como o ataque foi feito em Resumo
Etapa do ataque	Vulnerabilidade	Risco
Scan com Nmap	Dispositivos expostos na rede	
Varredura de portas	Serviços acessíveis desnecessariamente	
Brute force com Medusa	Ausência de proteção adequada contra tentativas	
Senha descoberta	Credenciais fracas e previsíveis	
Acesso via SSH	Conta com credenciais padrão	

Recomendações de segurança
Prioridade crítica
A principal  vulnerabilidade  e a que foi a porta de entrada encontrada foi a senha padrão:
Usuário: msfadmin
Senha: msfadmin


Recomendações:
- Nunca utilizar senhas padrão.
- Exigir senhas fortes e exclusivas.
- Utilizar gerenciadores de senhas.
- Evitar nomes, datas de nascimento e palavras comuns.
- Trocar imediatamente credenciais padrão durante a instalação.
Uma senha longa e exclusiva dificulta significativamente ataques de força bruta e dicionário.

Implementar proteção contra força bruta
Prioridade crítica
O ataque realizado com Medusa demonstra que o serviço SSH aceitou diversas tentativas de autenticação.

Restringir portas abertas
