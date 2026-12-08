# 📘 Manual Executivo: AlertaLab

> **Empresa Fornecedora:** Marcos Assunção  
> **Categoria do Serviço:** Centralização de Alertas e Notificações Corporativas Multicanal  
> **Modelo de Implantação:** Instalação Local (na infraestrutura do cliente) realizada pela nossa equipe

---

## 1. O que é e para que serve?

O **AlertaLab** é uma solução instalada diretamente na rede da sua empresa para ajudar gestores e equipes técnicas a **centralizar o envio de avisos críticos e comunicados operacionais em múltiplos canais simultaneamente** com total privacidade e controle local.

**Principais benefícios para a empresa:**
* **Autonomia e Privacidade:** Todas as configurações, listas de destinatários e registros de envio ficam armazenados dentro do servidor da própria empresa, sem depender de plataformas externas de terceiros para gerenciar seus contatos.
* **Agilidade na Comunicação de Incidentes:** Permite disparar um único aviso e entregá-lo automaticamente por e-mail, Telegram, Discord e Slack ao mesmo tempo, reduzindo o tempo de resposta em casos de manutenção ou falhas nos setores.
* **Padronização e Segurança de Acesso:** Centraliza os disparos em um painel único protegido na rede interna, evitando que colaboradores utilizem contas pessoais para enviar comunicados oficiais ou que pessoas não autorizadas disparem alertas falsos.

---

## 2. Como funciona a contratação e implantação local

Diferente de sistemas que dependem de mensalidades recorrentes em nuvem, o **AlertaLab** é implantado **dentro da sua empresa**, garantindo velocidade máxima na rede interna e propriedade total sobre a infraestrutura:

1. **Aquisição dos Equipamentos:** Sua empresa providencia o servidor local e os equipamentos de rede listados na tabela abaixo (caso ainda não os possua).
2. **Instalação Chave na Mão:** A equipe técnica de **Marcos Assunção** realiza toda a instalação do sistema, configuração de segurança, isolamento de acesso e integração com os canais de comunicação da sua empresa.
3. **Acesso Interno Simplificado:** Após a entrega, os gestores e operadores autorizados acessam o painel pelo navegador de qualquer computador da rede administrativa da empresa.

---

## 3. Lista de Compras: Equipamentos Necessários (Infraestrutura Local)

Para que nossa equipe instale o sistema e ele opere de forma contínua e segura nos ambientes da empresa (como os prédios CT-09 e CT-12), sua empresa precisará disponibilizar a seguinte estrutura física local:

| Equipamento | Especificação Mínima (Para Cotação) | Obrigatório? | Para que serve na solução? |
| :--- | :--- | :---: | :--- |
| **Servidor Local Dedicado (Rack 1U)** | Processador Intel Xeon (ou equivalente corporativo), 64 GB RAM, armazenamento SSD NVMe em redundância e portas de rede Gigabit | Sim | **Equipamento principal** onde o software será instalado e onde todas as configurações e registros ficarão armazenados. |
| **Roteador / Gateway Corporativo** | Roteador Gigabit Multi-WAN com suporte a gerenciamento centralizado e regras de firewall (ex.: linha TP-Link Omada ER605) | Sim | Controla a entrada e saída de internet e protege o servidor contra acessos não autorizados. |
| **Switch de Rede Gerenciável** | Switch Gigabit de 48 portas gerenciável com suporte a alimentação PoE+ (ex.: TP-Link JetStream SG3452P) | Recomendado | Interliga os setores e salas com alto desempenho e separa o tráfego administrativo dos demais usuários. |
| **Nobreak Senoidal (Rack 2U)** | Nobreak Senoidal de 1500VA (1 unidade por bastidor/sala técnica) | Recomendado | Protege o servidor e os equipamentos de rede contra quedas de energia, evitando interrupções no envio de alertas críticos. |

> **Resumo para o Setor de Compras:** Caso a empresa já disponha de rede cabeada estruturada e roteador corporativo em operação, o investimento essencial concentra-se na aquisição de **1 servidor dedicado**, **switches gerenciáveis** para interligação dos setores e **nobreaks** para proteção elétrica contínua.

---

## 4. Acesso à Versão de Demonstração na Nuvem (Test Drive)

Antes de adquirir os equipamentos ou agendar a instalação local, você pode testar todas as funcionalidades do sistema através do nosso ambiente de demonstração hospedado na nuvem:

* **Link de Acesso (Nuvem):** `http://184.193.220.214:8000`
* **Usuário:** Não exigido no modo de avaliação (acesso direto pela chave de configuração)
* **Chave de Demonstração:** `lab-ct09-ct12`

### Roteiro de Avaliação Rápida (3 minutos):
1. **Painel Principal:** Ao entrar no endereço acima, informe a chave de demonstração `lab-ct09-ct12` no campo de carregamento para visualizar a área de gerenciamento centralizado do **AlertaLab**.
2. **Simulação Prática:** Acesse a aba **Notifications (Envio de Notificações)**, preencha um título, escreva uma mensagem de aviso (ex.: *"Manutenção programada no laboratório às 18h"*) e clique em **Send Notification** para disparar o alerta simultaneamente aos canais conectados.
3. **Gerenciamento de Canais:** Acesse a aba **Configuration (Configuração)** para visualizar como os destinos de entrega (e-mails e grupos de mensageria) são organizados por etiquetas (*tags*) para cada setor da empresa.

*(Nota: Este ambiente na nuvem utiliza canais fictícios apenas para demonstração e é reiniciado automaticamente a cada 4 horas).*

---

## 5. Suporte e Implantação

* **Empresa Responsável:** Marcos Assunção  
* **Consultor Técnico:** Marcos Assunção  
* **Prazo de Instalação Local:** 1 a 2 dias úteis após a entrega dos equipamentos na empresa