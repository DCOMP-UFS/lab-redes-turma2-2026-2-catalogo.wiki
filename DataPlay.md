# 📘 Manual da Solução: Redash (Business Intelligence & Visualização de Dados)

**Empresa Fornecedora:** Sibele Oliveira Cruz  
**Categoria:** Business Intelligence / Análise de Dados *(ou Serviço Web e Forms)*  
**Software Implantado:** Redash v26.9.0 (Open Source)  
**Endereço de Acesso (Produção/Homologação):** `http://52.21.243.151`

---

## 📋 1. Resumo da Solução

O **Redash** é uma plataforma livre (open-source) de **Business Intelligence (BI)** e visualização de dados projetada para democratizar o acesso às informações corporativas. A solução permite que analistas e gestores conectem-se diretamente a diversos bancos de dados (PostgreSQL, MySQL, SQLite, APIs, entre outros), escrevam consultas SQL ou NoSQL, criem visualizações gráficas interativas e compartilhem dashboards em tempo real através do navegador web, sem a necessidade de instalar clientes pesados nas estações de trabalho.

### Principais Benefícios para a Gestão
* **Centralização de Indicadores:** Consolidação de métricas de diferentes setores em painéis gerenciais unificados.
* **Atualização Automatizada:** Agendamento de consultas (*Refresh Schedules*) para manter os gráficos sempre atualizados.
* **Sistema de Alertas:** Envio automático de notificações quando um indicador ultrapassa ou fica abaixo de uma meta definida.
* **Acesso 100% Web:** Nenhuma instalação local exigida nos computadores dos colaboradores.

---

## 🎥 2. Vídeos de Treinamento Rápido

Abaixo estão os tutoriais em vídeo (screencasts) demonstrando na prática o funcionamento, a configuração de fontes de dados e a criação de painéis gerenciais no Redash:

* **Vídeo 01 – Demonstração Geral, Conexão de Banco de Dados, Consultas SQL e Criação de Dashboards:**  
  🔗 **[Assistir ao Vídeo de Treinamento]()**

> **O que é demonstrado no vídeo:**
> 1. Acesso via navegador web e autenticação no painel administrativo.
> 2. Configuração e teste de conexão com fonte de dados PostgreSQL.
> 3. Execução de consulta SQL e criação de visualização gráfica (gráfico de barras).
> 4. Montagem, publicação e compartilhamento de um Dashboard gerencial.

---

## 💻 3. Requisitos Mínimos de Hardware e Infraestrutura

Por utilizar uma arquitetura baseada em microsserviços em contêineres Docker (Servidor Web Gunicorn, Workers assíncronos, Scheduler, PostgreSQL, Redis e Proxy Reverso Nginx), o servidor de hospedagem deve atender aos seguintes requisitos mínimos:

| Componente | Requisito Mínimo Exigido | Ambiente Implantado (AWS Academy EC2) |
| :--- | :--- | :--- |
| **Processador (CPU)** | 2 vCPUs (Arquitetura x86_64 ou ARM64) | 2 vCPUs (`t3.medium` / `t2.medium`) |
| **Memória RAM** | 4 GB | 4 GB |
| **Armazenamento** | 20 GB (SSD recomendado) | 20 GB EBS (`gp3`) |
| **Sistema Operacional** | Linux Ubuntu 22.04 LTS ou 24.04 LTS | Ubuntu Server 22.04/24.04 LTS |
| **Dependências de Software** | Docker Engine + Docker Compose Plugin | Docker + Docker Compose v2 |
| **Conectividade / Firewall** | Porta TCP `80` (HTTP) liberada para acesso web | Security Group liberado na porta `80` (`0.0.0.0/0`) |

---

## 🚀 4. Manual de Primeiros Passos (Guia de Acesso e Teste)

O Redash opera inteiramente via navegador web, dispensando a instalação de softwares clientes nas estações de trabalho dos usuários.

### 4.1. Como Acessar o Sistema
1. **Abra o Navegador Web:** Em qualquer estação de trabalho conectada à rede, abra um navegador atualizado (Google Chrome, Mozilla Firefox, Microsoft Edge ou Safari).
2. **Informe o Endereço do Serviço:** Na barra de endereços, digite o IP público do servidor precedido obrigatoriamente por `http://`:
   ```text
   http://52.21.243.151
3. **Login:** Digite o e-mail `sibeleoliveirac@academico.ufs.br` e a senha `202479@Ju`