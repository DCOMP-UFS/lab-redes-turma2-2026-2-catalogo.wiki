# Manual Executivo: CustódiaTech — Acervo Digital Soberano (LEPP/UFS)

* **Empresa Fornecedora:** Ryan Dias dos Santos Nascimento
* **Categoria do Serviço:** Preservação Digital, Arquivamento Web e Gestão de Fontes Primárias
* **Modelo de Implantação:** Instalação Local na infraestrutura do cliente realizada pela nossa equipe

---

## 1. O que é e para que serve?

A **CustódiaTech** é uma solução de arquivamento web auto-hospedada (baseada na plataforma livre ArchiveBox) instalada diretamente na rede local dos laboratórios de pesquisa para ajudar coordenadores e pesquisadores a **preservar, organizar e consultar páginas da internet, documentos públicos e notícias antes que sejam alterados ou removidos do ar (*link rot*)**, com total soberania e controle local.

### Principais benefícios para a organização:
* **Soberania e Privacidade dos Dados:** Todo o acervo capturado (páginas HTML, PDFs, capturas de tela e arquivos WARC) fica armazenado localmente no servidor do laboratório, sem depender de serviços externos de terceiros ou correr risco de perda de fontes primárias.
* **Preservação Imutável para Pesquisa:** Ajuda a garantir que portais governamentais, diários oficiais, notícias e publicações utilizadas nas pesquisas do Laboratório de Estudos do Poder e da Política (LEPP) permaneçam íntegros e acessíveis mesmo se o site original sair do ar.
* **Acesso Centralizado e Busca Rápida:** Permite que até 20 pesquisadores simultâneos nos laboratórios CT-09 e CT-12 (ou externamente via acesso seguro) pesquisem por texto completo, tags e datas diretamente pelo navegador web.

---

## 2. Como funciona a contratação e implantação local

Diferente de plataformas proprietárias que cobram assinaturas recorrentes em nuvem, a solução **CustódiaTech** é implantada na infraestrutura física do cliente, proporcionando alta velocidade na rede interna e custo zero de licenciamento de software:

1. **Aquisição dos Equipamentos:** A instituição disponibiliza o servidor de rack dedicado, unidade de backup e no-break listados na tabela abaixo (aproveitando a rede cabeada Cat6 e os switches PoE previstos para os laboratórios).
2. **Instalação Chave na Mão:** A equipe técnica da **CustódiaTech Infraestrutura** realiza o provisionamento automatizado (Infrastructure as Code via Docker), a segmentação de segurança por VLANs, a configuração de HTTPS e as rotinas de backup diário.
3. **Acesso Interno Simplificado:** Após a entrega, pesquisadores e gestores acessam o portal do acervo pelo navegador de qualquer estação de trabalho dos laboratórios CT-09 e CT-12 (ou remotamente mediante autenticação).

---

## 3. Lista de Compras: Equipamentos Necessários (Infraestrutura Local)

Para que nossa equipe instale o sistema e ele opere com estabilidade e capacidade de armazenamento para o acervo, a instituição precisará disponibilizar a seguinte estrutura física local:

| Equipamento | Especificação Mínima (Para Cotação) | Obrigatório? | Para que serve na solução? |
| :--- | :--- | :---: | :--- |
| **Servidor Local de Rack (2U)** | Processador Intel Xeon ou AMD EPYC (mín. 4 núcleos), 32GB RAM ECC, SSD NVMe 512GB + HDD 2TB 7200 RPM, 2 portas Gigabit | **Sim** | Equipamento principal instalado no Rack do CT-09 onde a plataforma e os serviços de monitoramento são executados e onde o acervo fica armazenado. |
| **Roteador / Firewall de Borda** | Roteador corporativo Rack 1U com suporte a VLANs (802.1Q), ACLs IPv4/IPv6 e HTTPS | **Sim** | Controla o acesso seguro entre os laboratórios, isola a rede de servidores e permite a coleta externa de páginas web. |
| **Switch Gerenciável Gigabit PoE** | Switch gerenciável L2/L3 de 48 portas Gigabit PoE+ (previsto no Edital 011/2025 para CT-09 e CT-12) | **Sim** | Interliga as 94 estações de trabalho, os Access Points Wi-Fi e o servidor central em alta velocidade. |
| **Unidade Externa de Backup** | HD Externo corporativo USB 3.2 de 4TB | **Recomendado** | Armazena as cópias de segurança diárias automatizadas com retenção de 30 dias. |
| **No-Break (UPS) Senoidal** | No-Break Senoidal Online Dupla Conversão Rack 2U (1500VA–2000VA) | **Recomendado** | Protege o servidor e os ativos do rack contra quedas de energia, reduzindo o risco de corrupção do banco de dados e perda de capturas em andamento. |

> **Resumo para o Setor de Compras:** Como os laboratórios CT-09 e CT-12 já contam com cabeamento Cat6, racks 24U e switches gerenciáveis previstos no Termo de Referência (Edital nº 011/2025 - FEST), o investimento adicional concentra-se na aquisição de **1 servidor de rack dedicado com armazenamento de 2TB, 1 unidade externa de backup de 4TB, 1 roteador/firewall de borda e 1 no-break senoidal**.

---

## 4. Acesso à Versão de Demonstração na Nuvem (Test Drive)

Antes de concluir a implantação física local, gestores e pesquisadores podem testar todas as funcionalidades da plataforma através do nosso ambiente de demonstração hospedado na nuvem (**Amazon EC2**):

* **Link de Acesso (Nuvem):** `http://100.52.158.53:8000`
* **Usuário:** `admin`
* **Senha:** `Lepp@Ufs2026`

### Roteiro de Avaliação Rápida:
1. **Painel Principal (Catálogo do Acervo):** Ao acessar o link, observe a listagem central de URLs já preservadas com miniaturas, data de captura, tags temáticas e barra de busca rápida por palavras-chave.
2. **Simulação Prática de Arquivamento:** Clique em **Log In** no canto superior direito, entre com as credenciais acima, clique no menu **`+ Add`**, cole o endereço de uma notícia ou página institucional (ex.: portal da UFS ou site governamental) e clique em **`Add URLs and archive`**.
3. **Consulta aos Formatos Preservados:** Após alguns segundos, clique sobre o item recém-adicionado no painel principal para visualizar os múltiplos formatos gerados automaticamente (**Página HTML completa, PDF, Screenshot PNG e Arquivo WARC**), demonstrando a preservação integral do conteúdo.

*(Nota: Este ambiente na nuvem utiliza uma instância de demonstração hospedada na AWS para fins de homologação e apresentação acadêmica.)*

### 🎬 Demonstração em Vídeo
* **[Assistir ao vídeo de demonstração da execução do ArchiveBox](https://drive.google.com/file/d/1mLDSxxjBdgIZzwLhMEPQEQcIggfKM2rg/view?usp=sharing)**
---

## 5. Suporte e Implantação

* **Empresa Responsável:** CustódiaTech Infraestrutura — Engenharia de Redes e Software Livre
* **Consultor Técnico:** Ryan Dias
* **Prazo Estimado de Instalação Local:** 3 a 5 dias úteis após a disponibilização dos equipamentos no Rack do Laboratório CT-09.