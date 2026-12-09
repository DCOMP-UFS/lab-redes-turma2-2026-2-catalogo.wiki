# Manual Executivo: Activy Control — Observabilidade, Telemetria Ativa e Virtualização de Redes

* **Empresa / Equipe Fornecedora:** Wanessa Silva Santos (DCOMP / CCET / UFS)
* **Grupo de Pesquisa / Unidade Atendida:** LAVINT — Laboratório de Análise de Visualidades, Narrativas e Tecnologias (Laboratórios CT-09 e CT-12 — DCOMP/CCET/UFS)
* **Categoria do Serviço:** Telemetria Ativa, Observabilidade e Infraestrutura de Virtualização em Rede
* **Modelo de Implantação:** Instalação Local (na infraestrutura do cliente) realizada pela nossa equipe

---

## 1. O que é e para que serve?

O **Activy Control** (baseado no ecossistema livre *Activy Watch* / *ActivityWatch*) é uma solução integrada de observabilidade ativa, telemetria de estações de trabalho e virtualização privada desenvolvida para monitorar, organizar e suportar as atividades experimentais e de pesquisa do **LAVINT — Laboratório de Análise de Visualidades, Narrativas e Tecnologias** nos laboratórios **CT-09 (Sala 101)** e **CT-12 (Sala 201)**.

A plataforma reúne em um ambiente local e auditável o acompanhamento em tempo real do uso de ferramentas digitais, o desempenho da infraestrutura de rede e ambientes isolados para experimentação, beneficiando o grupo de pesquisa em:

* **Observabilidade e telemetria centralizada:** Coleta contínua e estruturada do tempo de uso de aplicações, janelas ativas, períodos de ociosidade e métricas de saúde dos ativos de rede e servidores (via `aw-server`, Zabbix e Grafana), eliminando controles manuais dispersos.
* **Virtualização e emulação híbrida:** Suporte simultâneo para até 94 postos de trabalho (46 no CT-09 e 48 no CT-12) instanciarem topologias virtuais (via Proxmox VE, EVE-NG e Containerlab) integradas aos kits físicos das bancadas com latência em LAN inferior a 2 ms.
* **Isolamento e segurança por segmentação:** Controle rigoroso de tráfego por meio de 5 domínios lógicos (VLAN 10 Gerência, VLAN 20 Estações, VLAN 30 Wi-Fi, VLAN 40 Servidores/Telemetria e VLANs 100-199 Ilhas Experimentais), protegendo o acervo e o backbone institucional contra falhas ou acessos não autorizados.
* **Autonomia com Software Livre (Custo Zero de Licenciamento):** Todo o ecossistema opera sobre plataformas Open Source (Debian/Ubuntu Server, Proxmox VE, Docker, Nginx, WireGuard, Zabbix, Grafana e ActivityWatch), eliminando despesas recorrentes com licenças proprietárias e garantindo auditabilidade acadêmica.

---

## 2. Como funciona a contratação e implantação local

Diferente de ferramentas proprietárias dependentes de assinaturas recorrentes na nuvem, o **Activy Control** é implantado diretamente na infraestrutura local dos laboratórios, mantendo os dados de telemetria, logs e ambientes virtuais sob governança da própria instituição.

O processo de implantação funciona da seguinte maneira:

1. **Aquisição dos Equipamentos e Infraestrutura:** A instituição disponibiliza o servidor dedicado em rack, os ativos de comutação/segurança, as estações de trabalho multi-homed e o cabeamento estruturado Cat.6 conforme a lista de compras abaixo.
2. **Instalação Chave na Mão:** A equipe técnica executa o lançamento e a certificação dos pontos de rede (250 MHz), monta o bastidor (Rack 19" 24U), instala o hipervisor Proxmox VE, os contêineres do `aw-server`, o monitoramento Zabbix/Grafana e os agentes coletores nas estações Linux e Windows.
3. **Organização Inicial e Políticas de Rede:** A equipe configura a segmentação das VLANs, as listas de controle de acesso (ACLs), a VPN WireGuard para acesso remoto extraclasse e o provisionamento automatizado (PXE/Clonezilla) para restauração rápida entre turnos.
4. **Acesso Simplificado:** Após a ativação, pesquisadores e docentes acessam os painéis web do **Activy Control** e os ambientes de experimentação diretamente pelo navegador a partir de qualquer estação conectada à rede local (ou remotamente via VPN autorizada).

---

## 3. Lista de Compras: Equipamentos Necessários (Infraestrutura Local)

Para que nossa equipe instale o sistema e ele opere adequadamente, o grupo de pesquisa precisará disponibilizar a seguinte estrutura física:

| Equipamento | Especificação Mínima (Para Cotação) | Obrigatório? | Para que serve na solução? |
| :--- | :--- | :--- | :--- |
| **Servidor Local / Computador Dedicado** | Servidor de rack 2U x86_64 multi-core (mín. 24-32 núcleos), 128 a 256 GB de RAM ECC, armazenamento em RAID-1 NVMe ($2\times 2\text{ TB}$) + RAID-1 HDD ($2\times 4\text{ TB}$), uplinks $2\times 10\text{GbE}$ SFP+ e gerência fora de banda IPMI/iDRAC. | **Sim** | Equipamento principal onde o **Activy Control** (`aw-server`), o hipervisor Proxmox VE, os ambientes virtuais (EVE-NG/Containerlab) e a observabilidade (Zabbix/Grafana) ficarão hospedados. |
| **Armazenamento para Cópias de Segurança** | Arranjo RAID-1 HDD Enterprise ($2\times 4\text{ TB}$) ou unidade de armazenamento dedicada para snapshots e backups diários. | **Recomendado** | Permite manter cópias de segurança segregadas das máquinas virtuais e bases de telemetria e reduzir o risco de perda de informações em caso de falha no servidor. |
| **Roteador / Gateway Principal** | Roteador / firewall de borda x86_64 ou gateway SDN com portas WAN/LAN 10GbE SFP+ e Gigabit, throughput stateful $> 5\text{ Gbps}$ e suporte a VLANs e VPN WireGuard. | **Sim** | Permite a comunicação e o roteamento entre o servidor, as sub-redes de laboratórios e os computadores dos pesquisadores, aplicando políticas de segurança (ACLs) e acesso remoto. |
| **Switch de Rede** | Switch core gerenciável L2/L3 de 48 portas Gigabit Ethernet RJ45 com suporte PoE+ (802.3at), 4 uplinks SFP+ 10GbE, VLAN 802.1Q, LACP, DHCP Snooping, DAI e BPDU Guard. | **Sim** | Distribui a conexão de rede cabeada de alta densidade entre os computadores utilizados pelos pesquisadores e o núcleo do laboratório. |
| **Switch de Rede** | Kits didáticos de bancada para ilhas centrais com switches/roteadores gerenciáveis de 8+ portas e transceptores para interconexão nas VLANs 100-199 (4 kits por sala). | **Sim** | Distribui a conexão física dedicada entre o servidor, os computadores dos pesquisadores e os ativos físicos das ilhas experimentais. |
| **Nobreak** | Nobreak senoidal online de dupla conversão de 3 kVA (formato rack 2U, 220V, placa SNMP para Zabbix e autonomia mínima de 30 min). | **Recomendado** | Protege o servidor e os ativos de rede contra interrupções de energia e permite um desligamento adequado em situações de emergência. |

* **Resumo para o Setor de Compras:** Caso o grupo de pesquisa já possua uma rede cabeada, roteador e conexões disponíveis, o principal investimento será a aquisição de um servidor dedicado e ativos de rede gerenciáveis compatíveis. Recomenda-se também um armazenamento separado para cópias de segurança das máquinas virtuais e dados de telemetria. Maiores detalhes podem ser vistos no BOM do projeto físico (investimento global estimado de R$ 1.016.548,32 para CT-09 e CT-12, sendo R$ 755.980,00 em ativos de TI/rede e R$ 260.568,32 em infraestrutura civil, elétrica, térmica e cabeamento passivo).
* **Observação:** A capacidade de armazenamento deve ser dimensionada de acordo com o volume de séries temporais, logs, imagens de máquinas virtuais e materiais que serão mantidos no ambiente. O armazenamento de cópias de segurança deve ser mantido separado do servidor principal.

---

## 4. Acesso à Versão de Demonstração na Nuvem (Test Drive)

Antes de concluir a aquisição dos equipamentos ou agendar a implantação definitiva nos laboratórios, o grupo de pesquisa **LAVINT** pode testar as funcionalidades de coleta e visualização do **Activy Control** por meio do ambiente de homologação hospedado na nuvem da **Amazon Web Services (AWS)**:

* **Link de Acesso (Nuvem AWS — `us-east-2`):** `http://ec2-13-184-99-173.us-east-2.compute.amazonaws.com:5600`
* **Autenticação:** Acesso aberto direto à interface web de demonstração do servidor `aw-server` (sem necessidade de cadastro prévio no ambiente de homologação).

### Roteiro de Avaliação Rápida (3 minutos)

1. **Acesso à Plataforma:** Abra o link da instância AWS no navegador para visualizar o painel principal do **Activy Control** (`aw-server`).
2. **Exploração da Linha do Tempo (Timeline):** Acesse a aba **Activity** / **Timeline** para observar como as janelas ativas, aplicativos utilizados e intervalos de inatividade (AFK) são registrados cronologicamente.
3. **Categorização e Filtros:** Explore a organização das atividades por categorias de ferramentas (pesquisa, edição, navegação, desenvolvimento) e filtre os períodos de análise.
4. **Exportação e Auditoria (Raw Data):** Acesse a seção **Buckets / Raw Data** para verificar como os eventos brutos são armazenados em formato estruturado (JSON) para posterior extração e análise quantitativa pelo grupo de pesquisa.

* **Acervo de Diagramas e Repositório Técnico:** [Pasta de Diagramas no Google Drive](https://drive.google.com/drive/folders/1YQM_mBk6nFCcGNleUi264niPfIDinwMP) | [Repositório GitHub (Código & IaC)](https://github.com/DCOMP-UFS/lab-redes-turma2-2026-2-repo-wanessasanttos01.git)

> **Nota:** Este ambiente na nuvem é destinado exclusivamente à demonstração e validação técnica da solução, contendo apenas dados de teste sem informações sigilosas. A disponibilidade depende do estado da instância EC2 na AWS, podendo ser pausada fora dos períodos de apresentação e avaliação.

---

## 5. Suporte e Implantação

* **Equipe / Responsável Técnica:** Wanessa Silva Santos (Departamento de Computação — DCOMP / UFS)
* **Grupo de Pesquisa Atendido:** LAVINT — Laboratório de Análise de Visualidades, Narrativas e Tecnologias (CT-09 e CT-12 / CCET / UFS)
* **Prazo de Instalação Local:** 1 a 2 dias úteis para configuração lógica, implantação dos servidores/contêineres do **Activy Control** e ativação dos agentes nas estações após a conclusão da infraestrutura física e disponibilidade dos equipamentos.