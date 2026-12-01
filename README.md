# Dio-CyberSecurity🔐 Ataques de Força Bruta com Medusa e Kali Linux

Laboratório prático de segurança ofensiva em ambiente controlado, simulando ataques de força bruta contra os serviços FTP, Web (DVWA) e SMB, com foco em entender o funcionamento desses ataques e, principalmente, em como se defender deles.

Desafio da trilha de Cibersegurança da Digital Innovation One (DIO).

⚠️ Aviso legal e ético

Todo o conteúdo deste repositório foi produzido e executado em um laboratório isolado, montado dentro do VirtualBox com rede host-only (sem contato com a internet ou com qualquer rede de produção). Os alvos são máquinas propositalmente vulneráveis, criadas para estudo: o Metasploitable 2 e a aplicação DVWA (Damn Vulnerable Web Application).

Ataques de força bruta, enumeração e varredura contra sistemas de terceiros sem autorização formal por escrito são crime no Brasil (Lei nº 12.737/2012 — "Lei Carolina Dieckmann" — e artigos relacionados do Código Penal). O objetivo aqui é exclusivamente educacional e defensivo: aprender a reconhecer esses ataques para conseguir preveni-los.

🎯 Objetivos
Compreender como funciona um ataque de força bruta em diferentes serviços (FTP, Web, SMB);
Usar o Kali Linux e a ferramenta Medusa para auditoria de senhas em ambiente controlado;
Entender o papel do Nmap no reconhecimento que antecede o ataque;
Reconhecer as vulnerabilidades que tornam o ataque possível e propor mitigações concretas;
Documentar o processo de forma clara, usando o GitHub como portfólio técnico.
🧠 Conceitos fundamentais
O que é um ataque de força bruta?

Força bruta é a tentativa de descobrir uma credencial (senha, PIN, chave) testando sistematicamente várias combinações até acertar. Ele não explora uma falha de código: explora o elo humano — senhas fracas, previsíveis ou reutilizadas. Existem algumas variações importantes:

Variação	Como funciona	Quando usar
Força bruta pura	Testa todas as combinações possíveis de caracteres	Senhas muito curtas; é lento e "barulhento"
Ataque de dicionário	Testa uma lista pré-pronta de senhas prováveis (wordlist)	O mais comum e eficiente contra senhas humanas
Password spraying	Testa uma ou poucas senhas contra muitos usuários	Burla o bloqueio por tentativas, que conta erros por conta
Credential stuffing	Reutiliza pares usuário:senha vazados em outros sites	Explora a reutilização de senhas

O password spraying merece atenção: em vez de martelar uma conta com mil senhas (o que dispararia o bloqueio depois de poucas tentativas), ele faz o contrário — testa a senha Senha123 em 500 usuários, uma vez em cada. Como cada conta recebe só uma tentativa, muitos mecanismos de bloqueio nem percebem.

O que é a Medusa?

A Medusa é um "login brute-forcer" modular, paralelo e rápido, criado por Joe Mondloch (foofus.net). "Modular" significa que ela fala vários protocolos através de módulos (ftp, ssh, http, smbnt, mysql, etc.). "Paralelo" significa que ela testa várias credenciais ao mesmo tempo, usando threads, o que a torna bem veloz. É uma das três ferramentas clássicas da categoria, ao lado do Hydra e do Ncrack.

Anatomia de um comando Medusa
bash
medusa -h 10.10.10.20 -U usuarios.txt -P senhas.txt -M ftp -t 4 -f -O log.txt
Parâmetro	Significado
-h	Host alvo (um IP). Use -H para uma lista de hosts
-u	Um único usuário. Use -U para uma lista (arquivo) de usuários
-p	Uma única senha. Use -P para uma lista (arquivo) de senhas
-M	Módulo / protocolo a atacar (ftp, ssh, http, smbnt...)
-t	Número de tentativas em paralelo (threads). Valores altos podem derrubar o serviço
-f	Para assim que encontra o primeiro par válido naquele host
-O	Grava a saída (log) em arquivo
-n	Porta alternativa, se o serviço não estiver na porta padrão
-m	Passa parâmetros específicos do módulo (essencial no módulo web)

💡 Dica de leitura do log: a linha que interessa é a marcada com ACCOUNT FOUND. As linhas ACCOUNT CHECK mostram apenas as tentativas em andamento.

🖧 Arquitetura do laboratório

Duas máquinas virtuais no VirtualBox, conectadas por uma rede interna host-only — ou seja, elas enxergam uma à outra, mas não têm saída para a internet. Esse isolamento é o que torna o experimento seguro.

        ┌──────────────────────────────────────────────┐
        │              VirtualBox (host-only)           │
        │                                               │
        │   ┌─────────────────┐     ┌─────────────────┐ │
        │   │   KALI LINUX    │     │ METASPLOITABLE 2│ │
        │   │   (atacante)    │────▶│     (alvo)      │ │
        │   │  10.10.10.10    │     │  10.10.10.20    │ │
        │   │                 │     │  FTP · DVWA ·   │ │
        │   │  Medusa · Nmap  │     │  SMB · SSH ...  │ │
        │   └─────────────────┘     └─────────────────┘ │
        │          rede interna  10.10.10.0/24          │
        └──────────────────────────────────────────────┘
Máquina	Papel	Sistema	IP (exemplo)
Kali Linux	Atacante / auditor	Kali Rolling	10.10.10.10
Metasploitable 2	Alvo vulnerável	Ubuntu 8.04 (proposital)	10.10.10.20
Configuração da rede
No VirtualBox, em cada VM: Configurações → Rede → Conectado a: "Rede interna" (dê o mesmo nome às duas, ex.: labnet).
Suba as duas VMs.
Confirme os IPs com ip a (Kali) e ifconfig (Metasploitable).
Teste a conectividade a partir do Kali:
bash
ping -c 3 10.10.10.20

As credenciais padrão do Metasploitable 2 são msfadmin / msfadmin — guarde, porque elas aparecem bastante nos testes abaixo.

🔎 Etapa 1 — Reconhecimento com Nmap

Antes de atacar, é preciso saber o que está aberto. Um ataque de força bruta sem reconhecimento é um tiro no escuro. O Nmap mapeia portas, serviços e versões:

bash
# -sV identifica a versão dos serviços | -p- varre todas as 65535 portas
nmap -sV -p- 10.10.10.20

Saída resumida esperada no Metasploitable 2:

PORT     STATE SERVICE     VERSION
21/tcp   open  ftp         vsftpd 2.3.4
22/tcp   open  ssh         OpenSSH 4.7p1
80/tcp   open  http        Apache httpd 2.2.8
139/tcp  open  netbios-ssn Samba smbd 3.X - 4.X
445/tcp  open  netbios-ssn Samba smbd 3.X - 4.X
3306/tcp open  mysql       MySQL 5.0.51a
...

Isso nos dá os três alvos do laboratório: FTP (21), HTTP/DVWA (80) e SMB (139/445).

💥 Etapa 2 — Cenário A: Força bruta em FTP

O FTP (porta 21) transmite credenciais em texto puro e, no Metasploitable, aceita login de vários usuários do sistema. É o cenário mais direto para começar.

Preparando as wordlists

Este repositório traz duas listas simples em /wordlists:

usuarios.txt — nomes de usuário comuns (root, admin, msfadmin, user...);
senhas.txt — senhas fracas e previsíveis (123456, password, msfadmin...).

Em um projeto real, você usaria listas maiores que já vêm no Kali, como a clássica rockyou.txt:

bash
# No Kali, a rockyou vem compactada; descompacte antes de usar
gunzip /usr/share/wordlists/rockyou.txt.gz
Executando o ataque
bash
medusa -h 10.10.10.20 -U wordlists/usuarios.txt -P wordlists/senhas.txt -M ftp -t 4 -f

Saída esperada (resumida):

ACCOUNT CHECK: [ftp] Host: 10.10.10.20 User: msfadmin Password: 123456 (1 of 20)
ACCOUNT CHECK: [ftp] Host: 10.10.10.20 User: msfadmin Password: password (2 of 20)
...
ACCOUNT FOUND: [ftp] Host: 10.10.10.20 User: msfadmin Password: msfadmin [SUCCESS]
Validando o acesso

Encontrar a credencial no log não basta — o passo final de qualquer auditoria é provar que ela funciona:

bash
ftp 10.10.10.20
# Usuário: msfadmin
# Senha:   msfadmin
# Se logar, o acesso está confirmado.

Para automatizar tudo isso, veja o script scripts/ataque-ftp.sh.

🌐 Etapa 3 — Cenário B: Força bruta em formulário Web (DVWA)

Aqui o alvo não é um serviço de rede, e sim o formulário de login de uma aplicação web — a página Brute Force da DVWA. Isso exige mais atenção, porque precisamos descrever à Medusa como o formulário funciona.

Preparação na DVWA
Acesse http://10.10.10.20/dvwa pelo navegador do Kali e faça login (padrão: admin / password).
Em DVWA Security, deixe o nível em Low (para o primeiro teste).
Na página Brute Force, inspecione o formulário (F12) e observe três coisas:
os nomes dos campos (username, password);
a forma de envio (neste caso, GET);
a mensagem exibida quando a senha está errada (ex.: "Username and/or password incorrect."). Essa mensagem é a chave para a Medusa saber o que é "falha".
Capturando o cookie de sessão

O login da DVWA depende de um cookie de sessão autenticado. Pegue o valor de PHPSESSID nas ferramentas de desenvolvedor do navegador (aba Application → Cookies) — algo como PHPSESSID=abcd1234....

Executando o ataque

Usamos o módulo http, passando os parâmetros do formulário com -m:

bash
medusa -h 10.10.10.20 \
  -u admin \
  -P wordlists/senhas.txt \
  -M http \
  -m DIR:/dvwa/vulnerabilities/brute/ \
  -m METHOD:GET \
  -m FORM-DATA:"username=&password=&Login=Login" \
  -m FORM:"username={USER}&password={PASS}&Login=Login" \
  -m DENY-SIGNAL:"Username and/or password incorrect." \
  -m HEADER:"Cookie: PHPSESSID=SEU_COOKIE_AQUI; security=low"

A ideia central: a Medusa envia cada senha da wordlist e lê a resposta. Enquanto aparecer a mensagem de erro (DENY-SIGNAL), a tentativa falhou; quando a mensagem some, a senha estava certa.

Saída esperada:

ACCOUNT FOUND: [http] Host: 10.10.10.20 User: admin Password: password [SUCCESS]

🔁 Experimento recomendado: repita o ataque com o nível de segurança da DVWA em Medium e High. Em Medium, o código insere um atraso (sleep) a cada falha, deixando o ataque muito mais lento. Em High, entra um token anti-CSRF que muda a cada requisição — o que praticamente inviabiliza a automação simples e mostra, na prática, o valor dessa defesa.

🖥️ Etapa 4 — Cenário C: Password spraying em SMB com enumeração

O SMB (portas 139/445) é o protocolo de compartilhamento de arquivos do Windows/Samba. O plano aqui tem duas partes: enumerar os usuários que existem e depois fazer password spraying contra eles.

Enumerando usuários

Antes de testar senhas, descobrimos quem existe na máquina. Ferramentas úteis no Kali:

bash
# enum4linux faz uma enumeração ampla de SMB (usuários, shares, grupos)
enum4linux -U 10.10.10.20

# alternativa moderna
nmap --script smb-enum-users -p 445 10.10.10.20

Isso costuma revelar contas como msfadmin, user, service, postgres, etc. Salve os nomes encontrados em usuarios.txt.

Executando o password spraying

Em vez de testar muitas senhas por usuário, testamos poucas senhas contra todos os usuários — o que reduz o risco de bloqueio por conta:

bash
# Uma unica senha (-p) contra a lista inteira de usuarios (-U) = spraying
medusa -h 10.10.10.20 -U wordlists/usuarios.txt -p msfadmin -M smbnt -t 2

Saída esperada:

ACCOUNT FOUND: [smbnt] Host: 10.10.10.20 User: msfadmin Password: msfadmin [SUCCESS]

O módulo correto na Medusa para SMB moderno é o smbnt. Mantenha o paralelismo (-t) baixo em SMB para não sobrecarregar o serviço.

🛡️ Etapa 5 — Medidas de mitigação

Esta é a parte mais importante do desafio: entendido o ataque, como impedi-lo? As defesas se organizam em camadas.

Políticas de senha e autenticação
Senhas fortes e longas: mínimo de 12–14 caracteres, misturando tipos. O tamanho é o fator que mais aumenta o custo da força bruta — cada caractere a mais multiplica o espaço de busca.
MFA / 2FA (autenticação multifator): é a defesa mais eficaz. Mesmo que a senha vaze, o atacante não tem o segundo fator. Transforma "descobri a senha" em "ainda não entrei".
Proibir senhas comuns: bloquear no cadastro qualquer senha que apareça em listas de vazamentos conhecidos (ex.: lista Have I Been Pwned).
Nunca reutilizar senhas entre serviços — é o que viabiliza o credential stuffing.
Bloqueio e desaceleração (fundamental contra força bruta)
Account lockout: bloquear a conta temporariamente após N tentativas erradas (ex.: 5). Barra a força bruta clássica.
Atenção ao spraying: como o lockout conta erros por conta, ele sozinho não detém o password spraying. Por isso, complemente com limite de tentativas por IP de origem e por janela de tempo.
Rate limiting e backoff progressivo: atrasar cada nova tentativa (como faz a DVWA em nível Medium) torna o ataque inviável na prática.
CAPTCHA após algumas falhas, para barrar a automação em formulários web.
Tokens anti-CSRF em formulários (como a DVWA em nível High), que quebram scripts automatizados.
Rede e exposição
Não expor serviços sensíveis à internet: FTP, SMB e RDP não deveriam estar abertos publicamente. Mantê-los atrás de VPN reduz drasticamente a superfície de ataque.
Trocar protocolos inseguros: abandonar o FTP (texto puro) em favor de SFTP/FTPS; manter o SMB atualizado e desabilitar versões antigas (SMBv1).
Firewall e segmentação de rede para limitar quem alcança cada serviço.
Monitoramento e resposta
Logs e alertas para rajadas de falhas de login (um pico de erros é a assinatura típica de força bruta).
Fail2ban (ou equivalente): lê os logs e bane automaticamente o IP que erra demais — é a tradução prática de quase tudo acima em uma ferramenta.
IDS/IPS para detectar padrões de varredura e ataque.
Resumo — ataque × defesa
Ataque demonstrado	Por que funcionou	Defesa principal
Força bruta em FTP	Senha fraca + protocolo em texto puro	MFA, senha forte, trocar por SFTP, Fail2ban
Força bruta em DVWA (Low)	Sem lockout, sem atraso, sem CAPTCHA	Rate limiting, CAPTCHA, token anti-CSRF (nível High)
Spraying em SMB	Senha padrão + usuários enumeráveis	Bloquear enumeração, limitar por IP, senhas fortes
🧰 Ferramentas utilizadas
Ferramenta	Função no laboratório
Kali Linux	Distribuição do atacante/auditor
VirtualBox	Virtualização e rede host-only isolada
Metasploitable 2	Máquina-alvo propositalmente vulnerável
DVWA	Aplicação web vulnerável para o cenário de formulário
Medusa	Ferramenta de força bruta (FTP, HTTP, SMB)
Nmap	Reconhecimento de portas e serviços
enum4linux	Enumeração de usuários via SMB
📂 Estrutura do repositório
medusa-bruteforce-lab/
├── README.md                 # esta documentação
├── wordlists/
│   ├── usuarios.txt          # lista de usuários para os testes
│   └── senhas.txt            # lista de senhas fracas para os testes
├── scripts/
│   └── ataque-ftp.sh         # automação do ataque de FTP com Medusa
└── images/                   # coloque aqui suas capturas de tela
📸 Evidências (prints)

Organize suas capturas de tela na pasta /images e referencie-as aqui. Sugestões do que capturar:

[ ] Saída do nmap com as portas abertas;
[ ] ACCOUNT FOUND do ataque de FTP;
[ ] Login de FTP validado com a credencial descoberta;
[ ] Ataque na DVWA (níveis Low e, se possível, High para comparar);
[ ] Enumeração de usuários e o password spraying no SMB.

Exemplo de como inserir uma imagem no Markdown:

markdown
![Ataque de força bruta em FTP](images/ftp-account-found.png)
🧾 Conclusão e aprendizados

Este laboratório mostrou, na prática, que o ponto mais frágil raramente é a criptografia — é a senha. A Medusa não "quebrou" nenhum algoritmo: ela apenas aproveitou senhas fracas, padrões não trocados e serviços expostos sem qualquer limite de tentativas.

O mais valioso foi enxergar os dois lados: ao reproduzir o ataque, ficou claro o que, do outro lado, o teria impedido. Um simples atraso entre tentativas, um bloqueio por IP, um segundo fator de autenticação ou a troca do FTP por SFTP mudariam completamente o resultado. Segurança, no fim, é uma questão de camadas — nenhuma defesa isolada basta, mas juntas elas tornam o ataque caro demais para valer a pena.

📚 Referências
Kali Linux – Site Oficial
DVWA – Damn Vulnerable Web Application
Medusa – Documentação (foofus.net)
Nmap – Manual Oficial
Metasploitable 2 – Documentação (Rapid7)
OWASP – Blocking Brute Force Attacks
<p align="center"> Desenvolvido como parte da trilha de Cibersegurança da <a href="https://www.dio.me/">Digital Innovation One</a> 🚀 </p>
