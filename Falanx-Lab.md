
Rede de laboratório para 30 estações, com um servidor Linux que hospeda o lobby de partidas do jogo livre [0 A.D.](https://play0ad.com/), uma página de treinamento e um painel de monitoramento. Todo o software é livre.

**Autor:** Renner do Nascimento Brito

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

**IP público (Elastic IP):** `98.89.183.140`

| Serviço | Endereço |
| --- | --- |
| Página de treinamento | `http://98.89.183.140` |
| Painel de monitoramento (Grafana) | `http://98.89.183.140/grafana/` |
| Lobby XMPP (ejabberd) | `98.89.183.140`, porta TCP 5222 |

A conta administrativa do Grafana é restrita ao responsável pelo projeto. Quem for avaliar usa a conta de leitura descrita na seção "Acesso para avaliação".

Para usar os nomes do laboratório (`jogo.lab.local` e `lab.local`) a partir de qualquer computador, adicione esta linha ao arquivo `hosts`:

```
98.89.183.140  jogo.lab.local lab.local
```

No Linux e no macOS o arquivo é `/etc/hosts`. No Windows é `C:\Windows\System32\drivers\etc\hosts`.

Portas liberadas no Security Group da instância:

| Porta | Protocolo | Uso |
| --- | --- | --- |
| 22 | TCP | SSH (restrito aos IPs do administrador) |
| 80 | TCP | Nginx (página de treinamento e Grafana) |
| 5222 | TCP | Lobby XMPP (ejabberd) |

> O ambiente na AWS fica disponível enquanto a instância estiver em execução. Fora desse período os endereços acima não respondem.

## Acesso para avaliação

Todos os serviços estão no ar em `98.89.183.140`, sem necessidade de VPN ou SSH. Quem for avaliar o projeto pode usar as contas abaixo.

| Serviço | Endereço | Acesso |
| --- | --- | --- |
| Página de treinamento | `http://98.89.183.140` | Livre |
| Painel de monitoramento (Grafana) | `http://98.89.183.140/grafana/` | Usuário `avaliador`, senha `Avaliador@2026` (somente leitura) |
| Lobby do 0 A.D. | Servidor `lab.local` | Usuário `avaliador`, senha `Avaliador@2026`, ou criar uma conta no próprio jogo |

No painel, abra **Dashboards → Node Exporter Full** e escolha **Last 15 minutes** no canto superior direito.

Para entrar no lobby pelo 0 A.D., adicione ao arquivo `hosts` do computador:

```
98.89.183.140  jogo.lab.local lab.local
```

As contas `avaliador` são exclusivas para avaliação: no Grafana o papel é *Viewer*, que permite ver os painéis mas não alterar nada.

**Disponibilidade:** o ambiente roda no AWS Academy Learner Lab e só responde enquanto a sessão do laboratório está ativa. Se algum endereço não abrir, avise o autor para reiniciar a instância.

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

**Fora do laboratório (acesso à implantação na AWS):** adicione a linha de `hosts` da seção "Implantação na AWS" e siga os mesmos passos. Os nomes `jogo.lab.local` e `lab.local` passam a apontar para `98.89.183.140`.

## Guia do gestor: acompanhar o servidor

O painel fica em `http://jogo.lab.local/grafana/` (na AWS, `http://98.89.183.140/grafana/`), com o usuário `admin` e a senha definida no arquivo `.env`. Na primeira vez, faça uma única vez:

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

Roteiro equivalente para a implantação na AWS (os passos 1, 4 e 6 não se aplicam, porque dependem da rede física):

| Passo | Ação | Resultado esperado |
| --- | --- | --- |
| 1 | Abrir `http://98.89.183.140` | A página de treinamento carrega |
| 2 | Abrir `http://98.89.183.140/grafana/` | Tela de login do Grafana |
| 3 | Entrar com `avaliador` e a senha da seção "Acesso para avaliação" | Painel do Grafana abre |
| 4 | Abrir o lobby no 0 A.D. com o servidor `lab.local` (com a linha de `hosts`) | Login aceito |
| 5 | Ver o painel 1860 | Gráficos de CPU, memória e rede da instância |

## Solução de problemas

| Sintoma | O que verificar |
| --- | --- |
| A estação não recebe IP | Cabo conectado e porta do switch na VLAN 30; serviço DHCP ativo no roteador |
| `jogo.lab.local` não abre | Nome apontando para `10.10.20.10` no DNS (ou no arquivo `hosts`); teste `http://10.10.20.10` |
| A página abre, mas o Grafana não | `docker compose ps` mostra o `grafana` em execução; senha do `.env` |
| Login do lobby recusado | `docker compose logs ejabberd`; usuário cadastrado em `lab.local` |
| Lobby conecta, mas a partida não inicia | Porta UDP 20595 liberada no computador de quem hospeda; ambos na VLAN 30 |
| Gráficos vazios no Grafana | Alvo `servidor-linux` como `UP` no Prometheus; IP correto em `prometheus.yml` |
| Na AWS, `98.89.183.140` não responde | Instância em execução; portas 80 e 5222 no Security Group; `docker compose ps` na pasta `iac` |
| Na AWS, o SSH não conecta | Regra da porta 22 no Security Group com o IP atual do administrador |
| Na AWS, o endereço mudou | O Elastic IP foi liberado ou a instância foi recriada; atualizar esta página |

## Contato

Responsável pelo projeto: Renner do Nascimento Brito. O código, os documentos de projeto lógico e físico e o passo a passo de implantação ficam no repositório do projeto, nas pastas `docs` e `iac`.