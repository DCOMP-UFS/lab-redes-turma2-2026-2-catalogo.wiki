
Rede de laboratório para 30 estações, com um servidor Linux que hospeda o lobby de partidas do jogo livre [0 A.D.](https://play0ad.com/), uma página de treinamento e um painel de monitoramento. Todo o software é livre.

**Autor:** Renner do Nascimento Brito

## Acesso ao Grafana

**Link:** http://98.89.183.140/grafana/

**Usuário:** `admin`

**Senha:** `TroqueEstaSenha123`

No painel, abra **Dashboards → Node Exporter Full** e escolha **Last 15 minutes** no canto superior direito.

## Resumo da solução

A rede é dividida em três VLANs: Gerência (equipamentos de rede), Servidores (o servidor Linux) e Usuários (as 30 estações). As estações alcançam o servidor apenas nas portas necessárias e não alcançam a Gerência.

O que o gestor ganha:

- Custo de licença zero, porque todo o software é livre.
- Ambiente isolado por VLAN, com política de negar por padrão entre elas.
- Painel no Grafana para acompanhar CPU, memória e rede do servidor.
- Implantação refeita em minutos: o `docker compose up -d` sobe todos os serviços a partir do repositório.

Serviços do servidor: Nginx (página de treinamento e acesso ao Grafana), ejabberd (lobby XMPP), Prometheus com node-exporter (métricas) e Grafana (painéis).

## Implantação na AWS

Além do laboratório físico, os mesmos serviços foram publicados em uma instância EC2 (AWS Academy, região us-east-1, Ubuntu Server, 8 GB de memória). A implantação usa o `docker-compose.yml` da pasta `iac` do repositório do projeto.

Portas liberadas no Security Group da instância:

| Porta | Protocolo | Uso |
| --- | --- | --- |
| 22 | TCP | SSH (restrito aos IPs do administrador) |
| 80 | TCP | Nginx (página de treinamento e Grafana) |
| 5222 | TCP | Lobby XMPP (ejabberd) |

> O ambiente roda no AWS Academy Learner Lab e só responde enquanto a sessão do laboratório está ativa. Se o link do Grafana não abrir, avise o autor para reiniciar a instância.

## Vídeos de treinamento rápido

Screencasts de 2 a 3 minutos, a gravar e linkar aqui:

- [ ] Como instalar o 0 A.D.
- [ ] Como entrar no lobby e criar uma partida
- [ ] Como ler o painel de monitoramento
- [ ] Como subir o serviço com `docker compose up -d`

## Requisitos mínimos de hardware

| Item | Servidor (lobby, web, monitoramento) | Estação cliente (0 A.D.) |
| --- | --- | --- |
| CPU | 4 núcleos | 2 núcleos, 2 GHz ou mais |
| Memória | 8 GB | 4 GB (8 GB recomendado) |
| Disco | 60 GB SSD | 10 GB livres |
| Rede | 1 Gbps | 100 Mbps ou 1 Gbps |
| Vídeo | Não necessário | GPU com OpenGL 3.x |
| Sistema | Debian ou Ubuntu Server LTS | Linux, Windows ou macOS |

Valores de referência a validar no laboratório. Para a versão instalada, consulte os requisitos oficiais em [play0ad.com](https://play0ad.com/).

## Manual de primeiros passos

1. Ligue a estação e conecte o cabo de rede. O endereço IP é obtido sozinho, na faixa `10.10.30.x`.
2. Abra o navegador e acesse `http://jogo.lab.local` para ver a página de treinamento.
3. Instale o 0 A.D. pelo gerenciador de pacotes do sistema ou pelo instalador do site oficial, [play0ad.com](https://play0ad.com/).
4. Abra o 0 A.D., escolha **Multiplayer** e depois **Lobby**.
5. Informe o servidor `lab.local`, crie sua conta (ou entre, se já tem uma) e confirme.
6. No lobby, entre em uma partida aberta ou crie uma nova. A partida usa a porta UDP 20595 no computador de quem a hospeda.

Se a criação de conta pelo próprio jogo não funcionar, o administrador pode cadastrar o usuário no servidor:

```bash
docker compose exec ejabberd bin/ejabberdctl register usuario lab.local senha
```

## Guia do gestor: acompanhar o servidor

O painel fica em `http://jogo.lab.local/grafana/`, com o usuário `admin` e a senha definida no arquivo `.env`. Na primeira vez, faça uma única vez:

1. Abra **Connections**, depois **Data sources**, e clique em **Add data source**.
2. Escolha **Prometheus**, informe a URL `http://prometheus:9090` e clique em **Save & test**.
3. Abra **Dashboards**, depois **New** e **Import**, digite `1860` (painel "Node Exporter Full") e escolha o Prometheus como fonte de dados.

| Painel | O que mostra | Quando investigar |
| --- | --- | --- |
| CPU Busy | Uso do processador | Acima de 80% por vários minutos |
| RAM Used | Memória em uso | Acima de 85% de forma contínua |
| Root FS Used | Espaço em disco ocupado | Acima de 80% |
| Network Traffic | Tráfego de entrada e saída | Picos fora do horário de aula |

Os limites são sugestões de partida e podem ser ajustados depois de observar o laboratório em uso.

## Roteiro de teste

| Passo | Ação | Resultado esperado |
| --- | --- | --- |
| 1 | Pingar `10.10.20.10` de uma estação | Resposta abaixo de 5 ms |
| 2 | Abrir `http://jogo.lab.local` | A página de treinamento carrega |
| 3 | Abrir o lobby no 0 A.D. | Login aceito |
| 4 | Duas estações entram na mesma partida | A partida inicia |
| 5 | Abrir `http://jogo.lab.local/grafana/` | Gráficos de CPU, memória e rede do servidor |
| 6 | Tentar acessar `10.10.10.1` de uma estação | Bloqueado pela regra 9 do firewall |

Roteiro equivalente para a implantação na AWS (só o Grafana):

| Passo | Ação | Resultado esperado |
| --- | --- | --- |
| 1 | Abrir o link da seção "Acesso ao Grafana" | Tela de login do Grafana |
| 2 | Entrar com o usuário e a senha da mesma seção | Painel do Grafana abre |
| 3 | Abrir **Dashboards → Node Exporter Full** | Gráficos de CPU, memória e rede da instância |

## Solução de problemas

| Sintoma | O que verificar |
| --- | --- |
| A estação não recebe IP | Cabo