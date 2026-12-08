# Manual da Solução para Gestores e Treinamento de Usuários — Observatório Rural (GEPRU/UFS)

> **Nota de Publicação:** Este manual espelha integralmente a página de catálogo da solução para gestores e pesquisadores do Laboratório CT12, disponibilizada diretamente neste repositório para consulta e avaliação.

---

## 1. Resumo Executivo da Solução

O **Observatório Digital das Transformações Rurais em Sergipe (Observatório Rural)** é uma plataforma Web GIS em Software Livre desenvolvida para centralizar, catalogar e disponibilizar acervos geoespaciais, dados censitários e mapas temáticos dos 75 municípios sergipanos.

A solução resolve a fragmentação de bases cartográficas do grupo de pesquisa **GEPRU/UFS**, permitindo que pesquisadores no **Laboratório CT12** e gestores externos visualizem camadas vetoriais e matriciais, filtrem atributos e exportem dados diretamente pelo navegador web, sem exigir instalação local de softwares pesados de geoprocessamento nas estações de trabalho.

---

## 2. Requisitos Mínimos de Hardware e Software

### Ambiente Servidor (Produção / Nuvem)
* **Processamento:** 2 a 4 vCPUs (arquitetura x86_64)
* **Memória RAM:** 4 GB mínimo (8 GB recomendado para renderização simultânea de camadas raster)
* **Armazenamento:** 40 GB SSD NVMe
* **Sistema Operacional:** Ubuntu Server 22.04 LTS ou 24.04 LTS
* **Dependências:** Docker Engine (v24+) e Docker Compose (v2+)

### Estações Clientes (Laboratório CT12 e Acesso Externo)
* **Hardware:** Qualquer desktop, notebook ou dispositivo móvel com acesso à rede
* **Navegador Web:** Google Chrome, Mozilla Firefox, Microsoft Edge ou Safari atualizados
* **Conectividade:** Acesso à rede interna do Laboratório CT12 (`VLAN 30`) ou conexão com a Internet

---

## 3. Manual de Primeiros Passos (Acesso e Operação)

### 3.1 Acesso Público (Consulta de Mapas e Dados)
1. Conecte o computador a qualquer ponto de rede cabeado do Laboratório CT12 (`PT-01` a `PT-48`) ou à rede institucional.
2. Abra o navegador web e acesse o endereço da aplicação:
   * **Ambiente em Nuvem (AWS):** `http://3.228.242.200`
   * **Ambiente Local (Rede Interna CT12):** `http://10.10.20.10`
3. Na tela inicial do portal, clique sobre o **Mapa Web Principal** do Observatório Rural.
4. Utilize o painel lateral esquerdo (**Camadas**) para ativar ou sobrepor os limites municipais de Sergipe e os indicadores temáticos do GEPRU.
5. Clique sobre qualquer município ou ponto mapeado para abrir a janela de atributos e consultar os dados tabulares associados.

### 3.2 Acesso Administrativo (Publicação e Gestão de Camadas)
1. Na barra superior direita do portal Web GIS, clique em **Entrar**.
2. Informe as credenciais administrativas do projeto:
   * **Usuário:** `administrator`
   * **Senha:** *(fornecida na documentação de implantação / ambiente de testes)*
3. Acesse o **Painel de Controle** para criar novos grupos de recursos, importar arquivos geoespaciais (`Shapefile`, `GeoJSON`, `GeoTIFF`) e configurar estilos visuais (`QML`).

---

## 4. Vídeos de Treinamento Rápido (Screencasts)

Os tutoriais em vídeo demonstrando o funcionamento prático da plataforma estão disponíveis nos links abaixo:

* **Vídeo - Visão Geral e Navegação Pública no Mapa Web GIS:** [Assistir ao vídeo no Google Drive](https://drive.google.com/file/d/13zPrmfqJlq2CtXYQKSXGCo8dj99tJ8ov/view?usp=drivesdk)
  * *Conteúdo:* Acesso ao portal via navegador, ativação de camadas temáticas de Sergipe, zoom, filtros e consulta de atributos espaciais.