
# Desafio 1 - DIO | Reconhecimento de Rede e Auditoria SSH

## Sobre o projeto

Este projeto foi desenvolvido como parte de um desafio da Digital Innovation One (DIO), com o objetivo de aplicar conhecimentos de reconhecimento de rede, identificação de portas abertas e auditoria de credenciais em um ambiente controlado.

O laboratório foi realizado utilizando as ferramentas Nmap e Medusa, tendo como alvo uma máquina virtual Metasploitable 2.

## 1. Reconhecimento da rede

Inicialmente, foi realizado um reconhecimento da rede utilizando o Nmap para identificar os dispositivos ativos.

**Comando utilizado:**

```bash
nmap -sn 192.168.56.0/24
```

Durante a varredura, foi identificada uma máquina com o seguinte endereço IP:

- **IP identificado:** `192.168.56.101`

## 2. Varredura de portas

Após identificar o dispositivo, foi realizada uma varredura de portas para identificar os serviços disponíveis e possíveis pontos de entrada.

**Ferramenta utilizada:** Nmap

**Resultado:**

![Varredura de portas com Nmap](https://github.com/user-attachments/assets/06a0dcb3-d240-4777-b476-e3d671aa2202)

## 3. Auditoria de credenciais SSH

Após identificar o serviço SSH em execução na porta padrão 22, foi realizada uma auditoria de credenciais utilizando a ferramenta Medusa.

Para o teste, foram utilizados dois dicionários:

- `usuarios.txt`: lista de usuários.
- `senhas.txt`: lista de senhas.

**Comando utilizado:**

```bash
medusa -h 192.168.56.101 -U usuarios.txt -P senhas.txt -M ssh -O resultado.txt -t 6
```

Onde:
- `-h`: endereço IP do alvo.
- `-U`: arquivo contendo os usuários.
- `-P`: arquivo contendo as senhas.
- `-M`: módulo utilizado (SSH).
- `-O`: arquivo para salvar os resultados.
- `-t`: quantidade de threads.

### Resultado encontrado

Durante a execução, a Medusa identificou uma combinação válida de credenciais:

```text
ACCOUNT FOUND: [ssh]
Host: 192.168.56.101
User: msfadmin
Password: msfadmin
[SUCCESS]
```

O resultado demonstrou que o serviço SSH aceitava uma combinação de usuário e senha padrão, permitindo a autenticação remota.

## 4. Acesso ao equipamento via SSH

Após identificar as credenciais, foi realizada uma conexão SSH com a máquina analisada.

**Comando utilizado:**

```bash
ssh msfadmin@192.168.56.101
```

Devido à utilização de algoritmos criptográficos antigos no servidor, foi necessário ajustar os parâmetros de compatibilidade SSH para estabelecer a conexão.

Após a autenticação, foi possível acessar o terminal do equipamento e obter informações sobre o sistema.

**Evidência do acesso:**

![Acesso SSH](https://github.com/user-attachments/assets/065149e3-0a9f-4e24-9e7e-5fcb4840592b)

## 5. Informações obtidas

Após estabelecer a conexão, foram realizadas consultas para identificar informações do sistema operacional e do ambiente analisado.

![Informações do sistema](https://github.com/user-attachments/assets/e5e383bd-1b76-433f-995c-7953b4ac58b7)

## 6. Análise das vulnerabilidades identificadas

Com base nas etapas realizadas, foram identificados os seguintes pontos de atenção:

| Etapa do ataque | Vulnerabilidade identificada | Risco |
|---|---|---|
| Scan com Nmap | Dispositivos identificáveis na rede | Baixo isoladamente |
| Varredura de portas | Serviços potencialmente desnecessários expostos | Médio/Alto |
| Brute force com Medusa | Ausência de proteção suficiente contra tentativas repetidas | Alto |
| Senha descoberta | Utilização de credenciais padrão e previsíveis | Crítico |
| Acesso via SSH | Possibilidade de autenticação remota com credenciais comprometidas | Crítico |

## 7. Recomendações de segurança

### 7.1. Utilização de senhas fortes

**Prioridade: Crítica**

A principal vulnerabilidade identificada foi a utilização de credenciais padrão:

- **Usuário:** `msfadmin`
- **Senha:** `msfadmin`

Recomendações:

- Nunca utilizar senhas padrão.
- Exigir senhas fortes e exclusivas.
- Utilizar gerenciadores de senhas.
- Evitar nomes, datas de nascimento e palavras comuns.
- Trocar imediatamente credenciais padrão durante a instalação.

Uma senha longa e exclusiva dificulta significativamente ataques de força bruta e dicionário.

### 7.2. Implementar proteção contra força bruta

**Prioridade: Alta**

O teste realizado com a Medusa demonstrou que o serviço SSH permitia tentativas repetidas de autenticação.

Recomendações:

- Implementar ferramentas como Fail2ban.
- Configurar limites de tentativas de autenticação.
- Monitorar tentativas malsucedidas.
- Implementar alertas para atividades suspeitas.
- Avaliar mecanismos adicionais de autenticação.

### 7.3. Restringir portas abertas

**Prioridade: Alta**

A varredura com Nmap permitiu identificar diversos serviços disponíveis no equipamento.

Recomendações:

- Desativar serviços que não são utilizados.
- Configurar regras de firewall.
- Restringir o acesso SSH a endereços IP autorizados.
- Evitar exposição desnecessária de serviços à internet.
- Realizar auditorias periódicas de portas abertas.

### 7.4. Melhorar a segurança do SSH

**Prioridade: Alta**

Foi identificado que o servidor utilizava algoritmos criptográficos antigos, como SSH-RSA e SSH-DSS.

Recomendações:

- Atualizar o OpenSSH.
- Utilizar algoritmos criptográficos modernos.
- Preferir autenticação por chaves SSH.
- Desabilitar autenticação por senha quando possível.
- Desabilitar acesso direto do usuário root.

### 7.5. Manter o sistema atualizado

**Prioridade: Alta**

Sistemas operacionais e serviços desatualizados podem apresentar vulnerabilidades conhecidas.

Recomendações:

- Instalar atualizações de segurança.
- Atualizar serviços e aplicações.
- Remover softwares desnecessários.
- Acompanhar vulnerabilidades conhecidas.

## 8. Conclusão

O desafio permitiu colocar em prática conhecimentos de reconhecimento de rede, identificação de serviços e auditoria de credenciais.

Durante o exercício, foi possível identificar uma máquina ativa na rede, realizar uma varredura de portas, identificar o serviço SSH e utilizar a ferramenta Medusa para testar as credenciais disponíveis.

Como resultado, foi encontrada uma combinação de usuário e senha padrão que permitiu realizar a autenticação remota no equipamento.

O exercício demonstrou como credenciais fracas, serviços expostos e configurações desatualizadas podem comprometer a segurança de uma infraestrutura.

Além da exploração, foram identificadas medidas preventivas que poderiam reduzir significativamente os riscos encontrados.

## Ferramentas utilizadas

- **Nmap:** reconhecimento de rede e varredura de portas.
- **Medusa:** auditoria de credenciais.
- **SSH:** acesso remoto ao equipamento.
- **Metasploitable 2:** máquina virtual vulnerável utilizada no laboratório.
- **Ubuntu:** sistema operacional utilizado durante os testes.

## Aviso

Todos os testes foram realizados em um ambiente virtual controlado, com finalidade exclusivamente educacional.

As técnicas apresentadas devem ser utilizadas somente em sistemas próprios ou com autorização explícita.
