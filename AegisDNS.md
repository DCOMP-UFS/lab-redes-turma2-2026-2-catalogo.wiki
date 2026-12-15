# 📘 Manual Executivo: AegisDNS

* **Empresa Fornecedora:** Paulo Henrique Carvalho de Andrade
* **Categoria do Serviço:** Segurança de Rede, Privacidade (LGPD) e Controle de Acesso DNS
* **Modelo de Implantação:** Instalação Local (na infraestrutura do cliente) realizada pela nossa equipe

---

## 1. O que é e para que serve?

O **AegisDNS** é uma solução instalada diretamente na rede da sua empresa para ajudar gestores a **proteger dados sensíveis, bloquear rastreadores e anúncios invasivos e acelerar a navegação interna na camada DNS** com total privacidade e controle local.

### Principais benefícios para a empresa:
* **Conformidade Legal e Privacidade (LGPD):** Todos os registros de consultas e filtros ficam armazenados dentro do servidor da própria empresa, bloqueando na origem o envio não autorizado de telemetria e metadados de navegação para terceiros.
* **Proteção Perimetral sem Instalação nos Computadores:** Intercepta domínios maliciosos, phishing e rastreadores antes mesmo que a conexão seja estabelecida, protegendo 100% das estações cabeadas e Wi-Fi automaticamente.
* **Desempenho e Economia de Banda:** O cache DNS local responde às consultas frequentes em milissegundos, reduzindo a latência de acesso a sistemas institucionais e eliminando o tráfego pesado de publicidade.
* **Auditoria e Controle Gerencial:** Gera painéis visuais intuitivos para o gestor acompanhar o volume de tráfego, identificar ameaças bloqueadas e liberar domínios específicos com um clique.

---

## 2. Como funciona a contratação e implantação local

Diferente de sistemas que dependem de mensalidades recorrentes em nuvem, o **AegisDNS** é implantado dentro da sua empresa, garantindo soberania dos dados e velocidade máxima na rede interna:

1. **Aquisição dos Equipamentos:** Sua empresa providencia o servidor dedicado local e os itens básicos listados na tabela abaixo.
2. **Instalação Chave na Mão:** A equipe técnica da **AegisDNS** realiza toda a instalação do sistema operacional, configuração dos containers de filtragem, integração com o roteador/DHCP da empresa e aplicação das políticas de backup.
3. **Acesso Interno Simplificado:** Após a instalação, o gestor acessa os painéis pelo navegador de qualquer computador autorizado conectado à rede da empresa (ou via túnel seguro).

---

## 3. Lista de Compras: Equipamentos Necessários (Infraestrutura Local)

Para que nossa equipe instale o sistema e ele opere sem lentidão, sua empresa precisará disponibilizar a seguinte estrutura física local:

| Equipamento | Especificação Mínima (Para Cotação) | Obrigatório? | Para que serve na solução? |
| :--- | :--- | :---: | :--- |
| **Servidor Local / Mini PC Dedicado** | Processador Quad-Core (i5 ou equivalente), 8 GB RAM, 80 GB a 240 GB SSD, placa de rede Gigabit | **Sim** | Equipamento principal onde o AegisDNS será instalado e onde os logs e caches ficarão armazenados localmente. |
| **Roteador / Gateway Principal** | Roteador corporativo ou firewall com suporte a configuração de servidor DHCP / DNS | **Sim** | Distribui automaticamente o IP do AegisDNS como servidor DNS padrão para todos os dispositivos da rede. |
| **Switch de Rede Gerenciável** | Switch Gigabit de 16 ou 24 portas (com suporte a VLANs e ACLs) | **Recomendado** | Interliga os setores e permite bloquear consultas DNS externas diretas, impedindo que usuários burlem o filtro. |
| **Nobreak (UPS)** | Nobreak senoidal de 600VA a 1200VA | **Recomendado** | Protege o servidor local contra quedas de energia e evita corrupção de dados ou desligamentos bruscos. |

> **Resumo para o Setor de Compras:** Caso a empresa já possua rede cabeada, switch e roteador funcionando, o único investimento em hardware será a compra de **1 computador/servidor dedicado de porte básico** e **1 nobreak**.

---

## 4. Acesso à Versão de Demonstração na Nuvem (Test Drive)

Antes de adquirir os equipamentos ou agendar a instalação local, você pode testar todas as funcionalidades do sistema através do nosso ambiente de demonstração hospedado na nuvem (AWS):

* **Link de Acesso (Painel Web):** [http://3.81.39.230:8080](http://3.81.39.230:8080)
* **Servidor DNS para Testes de Terminal:** `3.81.39.230` (Porta `53` UDP/TCP)
* **Usuário:** `admin`
* **Senha:** `Admin123`
* **DNS pública:** `ec2-3-81-39-230.compute-1.amazonaws.com`
* **Vídeo Demonstrativo (Screencast):** [Assistir ao Tour Guiado no Google Drive](https://drive.google.com/file/d/134v_aVQ2Rp9IgHL8uspNMXKLfRG_ft8P/view?usp=drive_link)

### Roteiro de Avaliação Rápida (3 minutos):
1. **Painel Principal:** Ao entrar, observe o resumo visual em tempo real do total de consultas DNS processadas, o percentual de rastreadores/ameaças bloqueados e o tempo médio de resposta em milissegundos.
2. **Simulação Prática (Via Terminal ou Navegador):** No terminal do seu computador, execute `nslookup ufs.br 3.81.39.230` (acesso permitido) e `nslookup doubleclick.net 3.81.39.230` (bloqueado com retorno `0.0.0.0`), depois clique no menu **Registro de consultas** para visualizar ambos os eventos registrados ao vivo.
3. **Gestão de Regras e Listas:** Acesse o menu **Filtros > Listas de bloqueio DNS** e **Regras de filtragem personalizadas** para ver como o gestor ativa listas de proteção ou cria exceções imediatas para sites corporativos.

*(Nota: Este ambiente de demonstração na nuvem roda em laboratório temporário de homologação para testes ao vivo durante a apresentação).*

---

## 5. Suporte e Implantação

* **Empresa Responsável:** AegisDNS
* **Consultor Técnico:** Paulo Henrique Carvalho de Andrade
* **Prazo de Instalação Local:** 1 a 2 dias úteis após a disponibilidade dos equipamentos na infraestrutura do cliente