# Manual da Solução: Acesso Remoto com Apache Guacamole

**Projeto:** Laboratório CT12 (UFES) - Projeto de pesquisa *Petrologia Metamórfica e Evolução Crustal*
**Versão do manual:** 1.0 | **Software:** Apache Guacamole 1.5.5 | **Responsável:** Gian Glauberty Santos Nascimento 
---

## Sumário
1. [Visão geral](#1-visão-geral)
2. [Como a solução funciona](#2-como-a-solução-funciona)
3. [Requisitos mínimos](#3-requisitos-mínimos)
4. [Primeiros passos (usuários)](#4-primeiros-passos-usuários)
5. [Usando a sessão remota](#5-usando-a-sessão-remota)
6. [Guia do administrador](#6-guia-do-administrador)
7. [Operação e manutenção](#7-operação-e-manutenção)
8. [Segurança](#8-segurança)
9. [Solução de problemas](#9-solução-de-problemas)
10. [Perguntas frequentes](#10-perguntas-frequentes)
11. [Glossário](#11-glossário)

---

## 1. Visão geral

### 1.1 Resumo para gestores
O **Apache Guacamole** é um *gateway* de acesso remoto que funciona **dentro do navegador**. O pesquisador abre o endereço do serviço, faz login com senha e código de segurança (MFA) e escolhe a máquina de pesquisa que deseja usar. A tela dessa máquina aparece no navegador. Nada precisa ser instalado no computador do usuário.

| Pergunta | Resposta |
|---|---|
| Qual problema resolve? | Os softwares e dados de pesquisa (cartografia, geocronologia, geoquímica, petrografia) ficam em máquinas dedicadas, sem cópias soltas em computadores pessoais. |
| Quanto custa a licença? | **Zero.** O Guacamole é software livre (licença Apache 2.0). |
| Quem pode usar? | Pesquisadores e alunos cadastrados, organizados em grupos. |
| É seguro? | Acesso por HTTPS, senha + MFA (TOTP), permissões por usuário e histórico de sessões. |
| Quantos usuários simultâneos? | Até 48 (um por mesa do laboratório). |
| Precisa instalar algo? | Não. Basta um navegador atual (Chrome, Firefox, Edge). |

### 1.2 Benefícios para o projeto de pesquisa
- Os dados brutos permanecem no laboratório.
- Acesso de qualquer computador da rede autorizada, inclusive de casa se a instituição liberar.
- Rastreabilidade: quem acessou, quando e qual máquina.
- Menos custo de manutenção: o poder de processamento fica concentrado nos hosts de pesquisa.

---

## 2. Como a solução funciona

### 2.1 Arquitetura

![Topologia em três camadas](../docs/img/topologia-3-camadas.svg)

O usuário nunca se conecta diretamente à máquina de pesquisa. O caminho é:

```
Navegador -> HTTPS (443) -> Nginx -> Guacamole -> guacd -> Host de pesquisa (RDP/VNC/SSH)
```

| Componente | Função |
|---|---|
| **Nginx** | Recebe o acesso HTTPS e repassa ao Guacamole |
| **Guacamole (guacamole-client)** | Interface web, login, MFA e permissões |
| **PostgreSQL** | Guarda usuários, conexões, permissões e histórico |
| **guacd (guacamole-server)** | Traduz RDP, VNC e SSH para o navegador |
| **Hosts de pesquisa** | Máquinas onde rodam os softwares científicos |

### 2.2 Redes (VLANs)
| VLAN | Nome | Faixa | Uso |
|---|---|---|---|
| 10 | Gerência | 10.10.10.0/24 | Administração dos equipamentos |
| 20 | Servidores | 10.10.20.0/24 | Guacamole e serviços |
| 30 | Usuários | 10.10.30.0/24 | Estações do laboratório |
| 40 | Hosts de pesquisa | 10.10.40.0/24 | Máquinas remotas |

As estações (VLAN 30) só alcançam a porta 443 do servidor Guacamole. O acesso direto aos hosts de pesquisa (VLAN 40) é bloqueado.

### 2.3 Ambiente de demonstração
Os testes da disciplina foram feitos na AWS:

| Projeto lógico | Teste na AWS |
|---|---|
| VLAN 20 (Servidores) | Instância EC2 `guacamole-server` (grupo de segurança `sg-guacamole`) |
| VLAN 40 (Hosts de pesquisa) | Instância EC2 `host-pesquisa` (grupo `sg-pesquisa`) |
| Bloqueio VLAN 30 para VLAN 40 | `sg-pesquisa` aceita conexões só do `sg-guacamole` |

> A instância usada (t3.micro) serve apenas para demonstração. O dimensionamento real está na seção 3.

---

## 3. Requisitos mínimos

### 3.1 Hardware do servidor Guacamole
| Componente | Demonstração (testes) | Produção (até 48 sessões) |
|---|---|---|
| CPU | 1 vCPU | 8 vCPU |
| Memória | 1 GB + 2 GB de swap | 16 GB (32 GB recomendado) |
| Disco | 20 GB | 100 GB SSD, mais espaço para gravações |
| Rede | 100 Mbps | 1 Gbps |
| Sistema | Ubuntu Server 24.04 LTS | Ubuntu Server 24.04 LTS |
| Software | Docker e Docker Compose v2 | Docker e Docker Compose v2 |

### 3.2 Hosts de pesquisa
- Linux com **xrdp** ou **TigerVNC**, ou Windows com Área de Trabalho Remota (RDP).
- Recursos (CPU, RAM, disco, GPU) compatíveis com os softwares científicos usados.
- Rede: porta 3389 (RDP), 5900 a 5910 (VNC) ou 22 (SSH), liberada **apenas** para o servidor Guacamole.

### 3.3 Computador do usuário
| Item | Requisito |
|---|---|
| Navegador | Chrome, Firefox ou Edge atualizados |
| Rede | 10 Mbps estáveis por sessão (recomendado 100 Mbps na LAN) |
| Telefone | App autenticador (Google Authenticator, Microsoft Authenticator ou Authy) |

### 3.4 Banda
Cada sessão gráfica consome entre 1 e 5 Mbps. Para 48 sessões, cerca de 240 Mbps no pico, o que cabe num uplink Gigabit.

---

## 4. Primeiros passos (usuários)

### 4.1 Antes de começar
Você precisa de: **usuário e senha** (fornecidos pelo administrador), um **navegador** e um **app autenticador** no celular.

### 4.2 Passo a passo do primeiro acesso
1. Abra o navegador e entre em `https://<ENDEREÇO-DO-SERVIDOR>/`.
2. Na primeira vez, o navegador avisa que o certificado não é confiável (certificado interno). Clique em **Avançado** e depois em **Continuar**.
3. Digite seu **usuário** e **senha** e clique em **Entrar**.
4. Aparece um **QR code**. No celular, abra o app autenticador, toque em **adicionar conta** e escaneie o QR code.
5. Digite o **código de 6 dígitos** que o app mostra e clique em **Continuar**.
6. Você chega à tela inicial, com as conexões liberadas para você.

![QR code do MFA (borrar antes de publicar)](../docs/img/mfa-qrcode.png)

> **Importante:** o QR code contém a chave secreta da sua conta. Nunca publique nem compartilhe a imagem.

### 4.3 Entradas seguintes
Todo login pede **senha + código de 6 dígitos** atual do app (o código muda a cada 30 segundos).

### 4.4 Trocar a senha
Clique no seu nome (canto superior direito), depois em **Configurações**, depois em **Preferências** e preencha a seção de alterar senha.

---

## 5. Usando a sessão remota

### 5.1 Abrir uma conexão
Na tela inicial, clique no nome da máquina (por exemplo, `Host-Pesquisa-01`). Se pedir usuário e senha da máquina remota, informe os dados fornecidos pelo administrador.

![Tela inicial com as conexões](../docs/img/tela-inicial.png)

### 5.2 Menu lateral do Guacamole
Pressione **Ctrl + Alt + Shift** para abrir ou fechar o menu lateral. Dele você acessa:
- área de transferência (copiar e colar entre seu computador e a máquina remota);
- teclado na tela e opções de entrada;
- transferência de arquivos, quando habilitada para a conexão;
- ajuste de tamanho da tela;
- lista de conexões abertas.

### 5.3 Copiar e colar
1. No seu computador, copie o texto normalmente.
2. Abra o menu lateral (Ctrl + Alt + Shift).
3. O conteúdo aparece na caixa de área de transferência; ele já fica disponível para colar na máquina remota.
4. Para o caminho inverso, copie na máquina remota e o texto aparece na mesma caixa.

Se o navegador perguntar sobre acesso à área de transferência, clique em **Permitir**.

### 5.4 Transferir arquivos
| Tipo de conexão | Como transferir |
|---|---|
| SSH | Se o administrador habilitou o SFTP, o menu lateral mostra o navegador de arquivos |
| RDP | Se o administrador habilitou o redirecionamento de unidade, aparece uma unidade compartilhada ao abrir o menu lateral |

Se a opção não aparecer, a conexão não tem transferência habilitada. Peça ao administrador.

### 5.5 Encerrar corretamente
- **Desconectar:** menu lateral, depois **Desconectar** (ou `Ctrl+Alt+Shift` e o botão de sair).
- Se você apenas fechar a aba, **a sessão continua ativa na máquina remota** e pode ser retomada pela mesma conexão.
- Ao terminar, saia também do Guacamole (nome do usuário, depois **Sair**).

### 5.6 Boas práticas
- Salve seus resultados dentro do host de pesquisa e em local indicado pela equipe, não no computador pessoal.
- Use o código MFA apenas você mesmo; não compartilhe sua conta.
- Em computadores compartilhados, **saia do Guacamole** ao terminar.

---

## 6. Guia do administrador

> Este guia vale para quem tem a conta `guacadmin` ou permissão de administração.

### 6.1 Primeiro acesso do administrador
1. Entre com `guacadmin` e a senha padrão (`guacadmin`).
2. Cadastre o autenticador (MFA), como na seção 4.2.
3. **Troque a senha imediatamente** (seção 4.4).
4. Anote a nova senha em local seguro.

### 6.2 Criar um usuário
1. Menu do usuário, depois **Configurações**, depois aba **Usuários**, depois **Novo usuário**.
2. Informe nome de usuário e senha.
3. Marque as permissões necessárias. Para um usuário comum, **não** marque permissões administrativas.
4. Na seção **Conexões**, marque as máquinas que ele pode acessar.
5. Clique em **Salvar**.

### 6.3 Criar grupos
Use grupos para facilitar permissões: `Admin`, `Pesquisadores`, `Alunos`.
1. **Configurações**, depois **Grupos**, depois **Novo grupo**.
2. Defina as conexões do grupo e adicione os membros.

### 6.4 Criar uma conexão
1. **Configurações**, depois **Conexões**, depois **Nova conexão**.
2. Preencha:

| Campo | SSH | RDP | VNC |
|---|---|---|---|
| Nome | `Host-Pesquisa-01` | `Host-GIS-01` | `Host-Geocron-01` |
| Protocolo | SSH | RDP | VNC |
| Nome do host | IP privado do host | IP privado do host | IP privado do host |
| Porta | 22 | 3389 | 5900 |
| Usuário e senha | do host | do host | senha VNC |
| Observação | | Marcar *Ignorar certificado do servidor* se o certificado for interno | |

3. Clique em **Salvar**.
4. Dê permissão a usuários ou grupos (edite o usuário ou grupo e marque a conexão).

### 6.5 Habilitar transferência de arquivos
- **SSH:** na conexão, seção *SFTP*, marque **Enable SFTP**.
- **RDP:** na conexão, seção *Device Redirection*, marque **Enable drive** e defina uma pasta. A pasta precisa existir no contêiner do `guacd`, o que exige acrescentar um volume no `docker-compose.yml` (por exemplo, `./drive:/drive` no serviço `guacd`) e usar `/drive` como caminho.

### 6.6 Histórico e gravação de sessões
- **Histórico:** menu do usuário, **Configurações**, aba **Histórico**. Mostra quem acessou, qual conexão, início e fim.
- **Gravação de tela (opcional):** na conexão, seção *Screen Recording*, informe um caminho de gravação. É necessário um volume compartilhado entre `guacd` e `guacamole` e a variável `RECORDING_SEARCH_PATH` no contêiner `guacamole`. Esse recurso **não** vem ligado na configuração base do projeto.

### 6.7 Redefinir o MFA de um usuário
Se o usuário perder o celular, o administrador precisa redefinir o cadastro de MFA dele na tela de edição do usuário, para que ele cadastre um novo autenticador no próximo login. Confira o local exato da opção na interface da versão instalada.

### 6.8 Remover um usuário
**Configurações**, **Usuários**, selecione o usuário, **Excluir**. O histórico de sessões anterior permanece.

---

## 7. Operação e manutenção

Todos os comandos são executados no servidor, dentro da pasta `iac` do projeto.

### 7.1 Comandos do dia a dia
| Ação | Comando |
|---|---|
| Ver o estado dos serviços | `docker compose ps` |
| Subir os serviços | `docker compose up -d` |
| Parar os serviços | `docker compose down` |
| Reiniciar só o Guacamole | `docker compose restart guacamole` |
| Ver logs | `docker compose logs --tail=50 guacamole` |
| Ver consumo de memória | `docker stats --no-stream` |

### 7.2 Primeira instalação
```bash
cd iac
./setup.sh              # gera .env, certificado e SQL inicial
docker compose up -d
```
Aguarde de 1 a 3 minutos na primeira subida, porque o Java demora a iniciar.

### 7.3 Backup do banco de dados
```bash
docker compose exec -T postgres pg_dump -U guacamole_user guacamole_db > backup_$(date +%F).sql
```
Agende um backup diário com `cron`:
```
0 2 * * * cd /caminho/iac && docker compose exec -T postgres pg_dump -U guacamole_user guacamole_db > /backup/guac_$(date +\%F).sql
```
Guarde as cópias fora do servidor.

### 7.4 Restaurar um backup
```bash
cat backup_AAAA-MM-DD.sql | docker compose exec -T postgres psql -U guacamole_user guacamole_db
```
Teste a restauração periodicamente; backup que nunca foi testado não é garantia.

### 7.5 Atualização
1. Faça um backup (7.3).
2. Altere `GUAC_VERSION` no arquivo `.env`.
3. Rode `docker compose pull` e depois `docker compose up -d`.
4. Em atualizações entre versões do Guacamole, consulte as notas de versão: o banco pode precisar de scripts de atualização.

### 7.6 Monitoramento (opcional)
`docker compose --profile monitoring up -d` sobe Prometheus, node-exporter e Grafana. Em máquinas com pouca memória (como o t3.micro), não habilite.

### 7.7 Certificado HTTPS
O projeto gera um certificado autoassinado, que faz o navegador mostrar um aviso. Para eliminar o aviso, use um domínio e um certificado válido (por exemplo, Let's Encrypt) e troque os arquivos em `iac/certs/`.

---

## 8. Segurança

| Medida | Situação |
|---|---|
| HTTPS | Obrigatório: a porta 80 só redireciona para 443 |
| MFA (TOTP) | Ativado para todos os usuários |
| Senha do `guacadmin` | Deve ser trocada no primeiro acesso |
| Isolamento de rede | Usuários só alcançam o servidor Guacamole; hosts de pesquisa aceitam conexões só dele |
| SSH do servidor | Liberado só para o IP do administrador |
| Menor privilégio | Usuários comuns sem permissões administrativas |
| Auditoria | Histórico de sessões no painel |
| Backup | Dump diário do banco |

**Nunca** deixe as portas SSH (22) ou RDP (3389) abertas para `0.0.0.0/0`.

---

## 9. Solução de problemas

| Sintoma | Causa provável | O que fazer |
|---|---|---|
| Página mostra **502 Bad Gateway** | Guacamole ainda iniciando ou contêiner parado | Espere 2 a 3 min; veja `docker compose ps` e `docker compose logs guacamole` |
| Contêiner `guacamole` reiniciando sem parar | Variável de ambiente ausente, ou falta de memória | Confira os logs; confirme o swap com `free -h` |
| Aviso de certificado no navegador | Certificado autoassinado | Esperado; ou instale certificado válido |
| Login do admin recusado | Banco inicializado com dados antigos | `docker compose down -v`, apagar `init/initdb.sql`, `./setup.sh`, `docker compose up -d` |
| Código MFA recusado | Relógio do celular errado ou código vencido | Ative a hora automática; digite o código seguinte |
| Perdi o celular (MFA) | App autenticador perdido | Peça ao administrador para redefinir o MFA |
| Conexão não abre | IP errado, porta fechada ou credenciais erradas | Use o IP **privado** do host; confira o grupo de segurança e a senha |
| Conexão RDP com tela preta | Sessão remota não iniciou | Marque *Ignorar certificado*, confira o `xrdp` no host |
| Tela lenta ou travando | Pouca memória no servidor ou rede lenta | `docker stats`; reduza a resolução da conexão; considere uma instância maior |
| Não consigo colar texto | Permissão do navegador negada | Permita o acesso à área de transferência; use o menu lateral |

---

## 10. Perguntas frequentes

**Preciso instalar algum programa?**
Não. Só o navegador e o app autenticador no celular.

**Meus arquivos ficam salvos onde?**
Na máquina de pesquisa (host remoto). Se fechar a aba, a sessão e seus arquivos continuam lá.

**Posso usar pelo celular?**
Tecnicamente sim, mas a experiência com programas de GIS ou análise de dados é ruim em tela pequena. Use computador.

**Duas pessoas podem usar a mesma máquina ao mesmo tempo?**
Depende da configuração do host. Em geral, cada conexão RDP é uma sessão única por usuário; combine com o administrador.

**O que acontece se a internet cair durante o uso?**
A sessão remota continua rodando no host. Ao reconectar, você volta para ela.

**Quem vê o que eu faço?**
O administrador vê o histórico de acesso (usuário, máquina, horário). A gravação de tela só existe se for habilitada para a conexão.

---

## 11. Glossário

| Termo | Significado |
|---|---|
| **Gateway de acesso remoto** | Sistema que intermedia o acesso a outras máquinas |
| **Clientless** | Funciona sem instalar programa; apenas pelo navegador |
| **RDP** | Protocolo de área de trabalho remota (Windows, ou Linux com xrdp) |
| **VNC** | Protocolo de acesso gráfico remoto |
| **SSH** | Protocolo de acesso remoto por terminal (linha de comando) |
| **SFTP** | Transferência de arquivos sobre SSH |
| **MFA / TOTP** | Segundo fator de autenticação; código de 6 dígitos que muda a cada 30 s |
| **VLAN** | Rede lógica separada dentro da mesma infraestrutura física |
| **ACL** | Lista de regras que permite ou bloqueia o tráfego |
| **Docker / Compose** | Tecnologia que roda cada serviço num contêiner isolado |
| **guacd** | Daemon do Guacamole que fala RDP, VNC e SSH |
| **Host de pesquisa** | Máquina remota onde rodam os softwares científicos |

---

*Fim do manual.*