# 📘 Manual Executivo: ZooFlow – Mapas de Processos da Produção Animal

> **Empresa Fornecedora:** Davison Santos  
> **Categoria do Serviço:** Documentação e Modelagem Visual de Processos  
> **Modelo de Implantação:** Instalação Local (na infraestrutura do cliente) realizada pela nossa equipe

---

## 1. O que é e para que serve?

O **ZooFlow** é uma solução instalada diretamente na rede do laboratório para ajudar pesquisadores e gestores a **desenhar, organizar e compartilhar os processos da produção animal** (fluxos de manejo, desenhos de experimentos, plantas de instalações e etapas da cadeia produtiva), com total privacidade e controle local.

Tudo funciona pelo navegador: não é preciso instalar programas nos computadores. Os desenhos ficam guardados em um local central do próprio laboratório, onde todo o grupo encontra a versão mais recente.

**Principais benefícios para a empresa:**
* **Autonomia e privacidade:** os desenhos e dados das pesquisas ficam armazenados dentro da própria universidade, em equipamento do laboratório. Não há mensalidade nem dependência de sites externos para funcionar.
* **Trabalho em grupo organizado:** todos os integrantes do grupo de pesquisa acessam a mesma pasta central. Isso acaba com versões espalhadas em pen drives e e-mails.
* **Segurança dos arquivos:** o sistema faz uma cópia automática e cifrada dos arquivos todas as noites e uma cópia semanal guardada fora do equipamento principal. Se algo der errado, o trabalho é recuperado.
* **Figuras prontas para publicação:** os diagramas são exportados como imagem em alta qualidade, prontos para artigos, relatórios, dissertações e apresentações.

---

## 2. Como funciona a contratação e implantação local

Diferente de sistemas que dependem de mensalidades em nuvem, o **ZooFlow** é implantado **dentro do laboratório**, garantindo velocidade máxima na rede interna:

1. **Aquisição dos Equipamentos:** a instituição providencia o servidor local e os itens básicos listados na tabela abaixo.
2. **Instalação Chave na Mão:** a equipe técnica de **Davison Santos** realiza toda a instalação do sistema, a configuração de segurança e a integração com a rede do laboratório. Isso inclui a área de arquivos do grupo, as cópias automáticas e o acompanhamento do funcionamento.
3. **Acesso Interno Simplificado:** após a instalação, pesquisadores e gestores acessam o ZooFlow pelo navegador de qualquer computador do laboratório, inclusive pela rede sem fio. Fora do laboratório, o acesso é feito pela conexão remota segura da universidade.

---

## 3. Lista de Compras: Equipamentos Necessários (Infraestrutura Local)

Para que nossa equipe instale o sistema e ele opere sem lentidão, a instituição precisará disponibilizar a seguinte estrutura física local:

| Equipamento | Especificação Mínima (Para Cotação) | Obrigatório? | Para que serve na solução? |
| :--- | :--- | :---: | :--- |
| **Servidor Local Dedicado** | Servidor de rack 1U de profundidade reduzida; processador de 8 núcleos; 32 GB de memória com correção de erros (ECC); 2 SSD de 480 GB espelhados para o sistema; 2 HDD de 2 TB; 2 portas de rede de 10 Gbit/s; garantia de 3 anos no local | Sim | **Equipamento principal** onde o ZooFlow é instalado e onde os desenhos e as cópias de segurança ficam armazenados. |
| **Nobreak de Rack** | Nobreak senoidal de 3 kVA, de rack (2U), com porta de comunicação compatível com o software de desligamento automático | Sim | Mantém o servidor, o switch e as antenas ligados em quedas de energia e desliga o servidor com segurança se a falta for longa, evitando perda de dados. |
| **Discos Externos USB** | 2 discos portáteis de 2 TB, usados em rodízio semanal | Sim | Guardam a cópia semanal de segurança, cifrada, fora do servidor: um fica no rack e o outro em outra sala. |
| **Switch de Rede** | Switch gerenciável de 48 portas Gigabit com alimentação para antenas (PoE+) e 4 portas de 10 Gbit/s | Sim (já previsto na obra) | Liga os computadores, as antenas Wi-Fi e o servidor. |
| **Cabos e Módulo de Conexão** | 2 cabos DAC de 10 Gbit/s e 1 módulo SFP com porta RJ45 | Sim | Os cabos ligam o servidor ao switch em alta velocidade; o módulo conecta a porta de gerência remota do servidor. |
| **Antenas Wi-Fi** | 2 pontos de acesso Wi-Fi 6 alimentados pelo cabo de rede | Recomendado (já previsto na obra) | Permitem usar o ZooFlow em notebooks e tablets dos pesquisadores. |
| **Rack de Equipamentos** | Rack de piso 19" de 24U × 870 mm, com porta com chave | Sim | Abriga e protege o servidor, o switch e o nobreak. Precisa ser de piso, e não de parede, por causa do peso do nobreak e do servidor. |
| **Roteador / Firewall Principal** | Equipamento institucional da universidade | Já existente | Ponto de entrada da internet, usado apenas para as atualizações do sistema. |

> **Resumo para o Setor de Compras:** como o cabeamento, o switch e as antenas Wi-Fi já estão previstos na reforma do laboratório, o investimento específico do ZooFlow é a compra de **1 servidor dedicado, 1 nobreak de 3 kVA, 2 discos externos de 2 TB, 2 cabos DAC e 1 módulo SFP**, estimado em **cerca de R$ 49,4 mil** (preços de novembro de 2026, a confirmar por cotação formal). O rack previsto na obra deve ser trocado por um modelo de piso de 24U.

---

## 4. Acesso à Versão de Demonstração na Nuvem (Test Drive)

Antes de adquirir os equipamentos ou agendar a instalação local, você pode testar as funcionalidades do sistema no nosso ambiente de demonstração hospedado na nuvem:

* **Link de Acesso (Nuvem):** [https://zooflow.3-225-242-18.sslip.io/inicio/](https://zooflow.3-225-242-18.sslip.io/inicio/)
* **Usuário:** `avaliador`
* **Senha:** `123456`

### Roteiro de Avaliação Rápida (3 minutos):
1. **Painel Principal:** depois de informar usuário e senha, você verá o portal do ZooFlow. Clique em **Abrir o editor** e observe a tela inicial, com as opções de **criar um novo diagrama** ou **abrir um arquivo existente**, e a área de desenho com a biblioteca de formas à esquerda.
2. **Simulação Prática:** escolha **Criar novo diagrama** e selecione um modelo de **Fluxograma**. Monte em poucos cliques um fluxo de manejo, por exemplo: Chegada do lote → Pesagem → Vacinação → Separação por baia.
3. **Relatórios Gerenciais:** acesse **Arquivo → Exportar como** e gere uma imagem (PNG ou SVG) pronta para apresentação à coordenação ou para inserir em um artigo.

*(Nota: este ambiente na nuvem é apenas para demonstração e não guarda os desenhos dos visitantes: para manter um desenho, use **Arquivo → Salvar como → Dispositivo**. O endereço é fixo e fica disponível durante as sessões do laboratório de nuvem da turma; o ambiente é desligado automaticamente ao fim de cada sessão.)*

---

## 5. Suporte e Implantação

* **Empresa Responsável:** Davison Santos
* **Consultor Técnico:** Davison Santos
* **Prazo de Instalação Local:** 3 a 5 dias úteis após a entrega dos equipamentos no laboratório (instalação do servidor, configuração da área de arquivos e das cópias de segurança, e testes com os usuários)
