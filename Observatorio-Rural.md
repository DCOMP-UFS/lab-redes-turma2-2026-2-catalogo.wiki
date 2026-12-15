# Manual executivo: Observatório Rural

> **Nota de Publicação:** Este manual espelha integralmente a página de catálogo da solução para gestores e pesquisadores do Laboratório CT12, disponibilizada diretamente neste repositório para consulta e avaliação.
>
> **Links de Acesso Rápido (Ambiente em Produção):**
> - **Portal de Apresentação (Landing Page):** [http://3.228.242.200:8080](http://3.228.242.200:8080)
> - **Plataforma Web GIS (Tela de Login):** [http://3.228.242.200/resource/0](http://3.228.242.200/resource/0)
> - Login: admin | Rural@123

---

## 1. Resumo Executivo da Solução

O **Observatório Digital das Transformações Rurais em Sergipe (Observatório Rural)** é uma plataforma Web GIS em Software Livre desenvolvida para centralizar, catalogar e disponibilizar acervos geoespaciais, dados censitários e mapas temáticos dos 75 municípios sergipanos.

A solução resolve a fragmentação de bases cartográficas, permitindo que pesquisadores no **Laboratório CT12** e gestores externos visualizem camadas vetoriais e matriciais, filtrem atributos e exportem dados diretamente pelo navegador web, sem exigir instalação local de softwares pesados de geoprocessamento nas estações de trabalho.

---

## 2. Requisitos Mínimos de Hardware e Software

### Ambiente Servidor (Produção / Nuvem)
- **Processamento:** 2 a 4 vCPUs (arquitetura x86_64)
- **Memória RAM:** 4 GB mínimo (8 GB recomendado para renderização simultânea de camadas raster)
- **Armazenamento:** 40 GB SSD NVMe
- **Sistema Operacional:** Ubuntu Server 22.04 LTS ou 24.04 LTS
- **Dependências:** Docker Engine (v24+) e Docker Compose (v2+)

### Estações Clientes (Laboratório CT12 e Acesso Externo)
- **Hardware:** Qualquer desktop, notebook ou dispositivo móvel com acesso à rede
- **Navegador Web:** Google Chrome, Mozilla Firefox, Microsoft Edge ou Safari atualizados
- **Conectividade:** Acesso à rede interna do Laboratório CT12 (`VLAN 30`) ou conexão com a Internet

---

## 3. Lista de Compras (Infraestrutura e Ativos de TI)

Estimativa orçamentária baseada em equipamentos de padrão corporativo (especificações genéricas, sem vínculo de marca) para implantação da infraestrutura local da solução no Laboratório CT12:

| Item | Unid. | Qtd. | Unitário (R$) | Subtotal (R$) |
| :--- | :---: | :---: | :---: | :---: |
| Cabo UTP Cat.6 antichama (caixa 305 m) | cx | 5 | 900,00 | 4.500,00 |
| Módulo RJ-45 fêmea Cat.6 (bancadas e AP) | un | 49 | 25,00 | 1.225,00 |
| Patch panel 24 portas Cat.6, 1U | un | 3 | 450,00 | 1.350,00 |
| Patch cord Cat.6 1,5 m (rack) | un | 49 | 20,00 | 980,00 |
| Patch cord Cat.6 2,5 m (bancadas) | un | 48 | 25,00 | 1.200,00 |
| Rack de parede 19", 24U, fechado | un | 1 | 2.800,00 | 2.800,00 |
| Switch A 48p Gigabit PoE+ gerenciável, 2 SFP | un | 1 | 6.500,00 | 6.500,00 |
| Switch B 24p Gigabit PoE gerenciável, 2 SFP | un | 1 | 3.500,00 | 3.500,00 |
| Cabo DAC SFP entre os switches | un | 1 | 250,00 | 250,00 |
| Roteador/firewall de borda | un | 1 | 3.000,00 | 3.000,00 |
| Access point Wi-Fi 6 | un | 1 | 1.500,00 | 1.500,00 |
| Servidor 2U (4+ vCPU, 16 GB RAM, 500 GB SSD) | un | 1 | 18.000,00 | 18.000,00 |
| Nobreak senoidal dupla conversão, rack 2U | un | 1 | 9.000,00 | 9.000,00 |
| Calha de tomadas (PDU) 8T | un | 1 | 250,00 | 250,00 |
| DIO / bandeja óptica com cordões | un | 1 | 600,00 | 600,00 |
| Guia de cabo horizontal 1U | un | 5 | 60,00 | 300,00 |
| Bandeja fixa de TI | un | 1 | 150,00 | 150,00 |
| Lançamento e conectorização (49 pontos) | pt | 49 | 180,00 | 8.820,00 |
| Certificação dos pontos com relatório | pt | 49 | 35,00 | 1.715,00 |
| **Total Estimado** | | | | **65.640,00** |

**Notas do Dimensionamento:**
- **Estações e Software (Custo Zero):** Reaproveitamento de 8 desktops já existentes para geoprocessamento fixo e 40 pontos de bancada para notebooks individuais; licenciamento 100% gratuito em software livre (validação em nuvem via AWS Free Tier).
- **Topologia e Reserva Técnica:** Os 3 patch panels e os 2 switches (interligados via DAC SFP) somam 72 portas Gigabit para atender aos 49 pontos com ~32% de reserva técnica (ABNT NBR 14565), garantindo isolamento por VLANs e tráfego dedicado ao servidor local, AP Wi-Fi 6 e roteador de borda.
- **Escopo:** Contempla exclusivamente ativos de TI e cabeamento estruturado (obras civis, elétrica, climatização e mobiliário integram o orçamento físico da unidade).

---

## 4. Manual de Primeiros Passos (Acesso e Operação)

### 4.1 Fluxo de Entrada e Consulta de Mapas
1. Conecte o computador a qualquer ponto de rede cabeado do Laboratório CT12 (`PT-01` a `PT-48`) ou à rede institucional.
2. Abra o navegador web e acesse o **Portal de Apresentação (Landing Page)** da solução:
   - **Ambiente em Nuvem (AWS):** [http://3.228.242.200:8080](http://3.228.242.200:8080)
   - **Ambiente Local (Rede Interna CT12):** `http://10.10.20.10`
3. Na Landing Page, consulte o guia rápido de operação e clique no botão **Acessar Mapa Interativo** para ser redirecionado à tela de autenticação da plataforma ([http://3.228.242.200/login](http://3.228.242.200/login)).
4. Após autenticar-se, selecione o **Mapa Web Principal** do Observatório Rural.
5. Utilize o painel lateral esquerdo (**Camadas**) para ativar ou sobrepor os limites municipais de Sergipe e os indicadores temáticos da solução.
6. Clique sobre qualquer município ou ponto mapeado para abrir a janela de atributos e consultar os dados tabulares associados.

### 4.2 Acesso Administrativo (Publicação e Gestão de Camadas)
1. Acesse diretamente [http://3.228.242.200/login](http://3.228.242.200/login) (ou clique em **Acessar Mapa Interativo** na Landing Page).
2. Informe as credenciais administrativas do projeto:
   - **Usuário:** `administrator`
   - **Senha:** *(fornecida na documentação de implantação / ambiente de testes)*
3. Acesse o **Painel de Controle** para criar novos grupos de recursos, importar arquivos geoespaciais (`Shapefile`, `GeoJSON`, `GeoTIFF`) e configurar estilos visuais (`QML`).

---

## 5. Vídeos de Treinamento Rápido (Screencasts)

Os tutoriais em vídeo demonstrando o funcionamento prático da plataforma estão disponíveis nos links abaixo:

- **Vídeo - Visão Geral e Navegação Pública no Mapa Web GIS:** [Assistir ao vídeo no Google Drive](https://drive.google.com/file/d/13zPrmfqJlq2CtXYQKSXGCo8dj99tJ8ov/view?usp=drivesdk)
  - *Conteúdo:* Acesso ao portal via navegador, ativação de camadas temáticas de Sergipe, zoom, filtros e consulta de atributos espaciais.

--- 

## 6. Suporte e implementação

- Empresa Responsável: Karol Sthefanny da Cruz Menezes
- Consultor Técnico: Karol Sthefanny da Cruz Menezes