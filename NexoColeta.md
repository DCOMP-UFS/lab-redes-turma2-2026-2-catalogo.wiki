# 📘 Manual Executivo: NexoColeta - Implantação da plataforma de coleta de dados ESMira

> **Empresa Fornecedora:** NexoColeta<br>
> **Categoria do Serviço:** Gestão de Pesquisas em Coleta de Dados Longitudinal<br>
> **Modelo de Implantação:** Instalação Local Dedicada (na sala de pesquisa do cliente) realizada pela nossa equipe

---

## 1. O que é e para que serve?

O **NexoColeta** é uma solução digital instalada diretamente dentro da rede interna da sua instituição para ajudar gestores e coordenadores de pesquisa a **conduzir estudos populacionais, acompanhar participantes em tempo real e centralizar registros com sigilo absoluto**, sem depender de servidores externos na internet.

**Principais benefícios para a organização:**
- **Soberania e Privacidade Total (LGPD):** Todos os formulários, respostas de pacientes e relatórios estatísticos ficam armazenados fisicamente dentro da sala de pesquisa da instituição, eliminando riscos de vazamento em nuvens de terceiros.
- **Operação Contínua Sem Quedas:** Mesmo que o link de internet externa da instituição oscile ou fique indisponível, os pesquisadores continuam acessando o painel, tabulando dados e sincronizando dispositivos móveis na rede interna sem interrupção.
- **Agilidade na Análise e Decisão:** Os dados coletados em campo ou nas estações da sala são organizados automaticamente em painéis visuais prontos para exportação e tomada de decisão científica.

---

## 2. Como funciona a contratação e implantação local

Diferente de plataformas que cobram mensalidades recorrentes por usuário ou limite de formulários na nuvem, o **NexoColeta** é implantado **em infraestrutura própria na sua sala**, garantindo velocidade máxima e custo previsível:

1. **Aquisição dos Equipamentos:** A instituição providencia o servidor local, os equipamentos de rede e a proteção elétrica listados na tabela de compras abaixo.
2. **Instalação Chave na Mão:** Nossa equipe técnica realiza toda a montagem física no gabinete fechado, organização dos pontos de rede, configuração de segurança e implantação automatizada do sistema.
3. **Acesso Interno Simplificado:** Após a entrega, gestores e pesquisadores acessam o sistema diretamente pelo navegador web de qualquer computador da sala ou tablet/notebook conectado ao Wi-Fi interno.

---

## 3. Lista de Compras: Equipamentos Necessários (Infraestrutura Local)

Para que nossa equipe instale o sistema e ele opere com estabilidade para até 20 pesquisadores simultâneos, a instituição precisará disponibilizar a seguinte estrutura física:

| Equipamento | Especificação Mínima (Para Cotação) | Obrigatório? | Para que serve na solução? |
| :--- | :--- | :---: | :--- |
| **Servidor Local Dedicado** | Servidor em formato rack (ou torre corporativa) com processador Multi-Core (Xeon ou equivalente), mínimo 16 GB RAM (recomendado 64 GB), armazenamento SSD de 480 GB em espelhamento (RAID 1) e placa de rede Gigabit. | Sim | **Equipamento principal** onde o sistema de pesquisa é executado e onde os dados dos estudos ficam armazenados com segurança. |
| **Roteador / Firewall de Borda** | Roteador corporativo com controle de acesso e proteção de borda. | Sim | Protege a rede da sala contra acessos externos não autorizados e gerencia a conexão com a internet. |
| **Switch de Rede Gerenciável** | Switch Gigabit Ethernet de 24 portas (com suporte a alimentação de antenas Wi-Fi via cabo). | Sim | Interliga os computadores das bancadas ao servidor central com alta velocidade e isola o tráfego interno. |
| **Pontos de Acesso Wi-Fi Corporativos** | 2 antenas Wi-Fi corporativas de teto/parede (Dual-Band). | Recomendado | Garantem sinal sem fio estável em toda a sala para notebooks e celulares dos pesquisadores de campo. |
| **No-Break (UPS) Senoidal** | No-Break senoidal de 1500 VA a 3000 VA com autonomia mínima de 30 minutos. | Recomendado | Protege o servidor e os equipamentos de rede contra quedas ou oscilações de energia elétrica, evitando perda de dados. |
| **Gabinete Rack e Cabeamento** | Rack fechado 19" com ventilação, régua de tomadas e cabos de rede certificados (Categoria 6). | Sim | Organiza, refrigera e protege fisicamente todos os equipamentos em um único ponto seguro da sala. |

> **Resumo para o Setor de Compras:** *"Para implantar a sala completa para 20 pesquisadores, o investimento resume-se a 1 servidor local dedicado, 1 conjunto de rede (firewall, switch e 2 antenas Wi-Fi), 1 no-break e o gabinete rack com cabeamento estruturado — sem nenhuma taxa de licença mensal de software."*

---

## 4. Acesso à Versão de Demonstração (Test Drive)

Antes da implantação definitiva, os gestores podem validar o funcionamento da plataforma através do nosso ambiente de demonstração:

- **IP Público:** `100.57.136.238`
- **Link de Acesso (Ambiente de Teste / Local):** `http://100.57.136.238`
- **Acesso à tela de login:** `http://100.57.136.238/?admin`
- **Usuário Gestor:** `admin`
- **Senha:** `admin12345678`

### Roteiro de Avaliação Rápida (3 minutos):
1. **Painel de Estudos:** Ao entrar, visualize a lista de projetos de pesquisa ativos, o total de participantes cadastrados e a taxa de respostas recebidas no dia.
2. **Criação e Simulação de Formulário:** Clique no menu **Estudos $\rightarrow$ Novo Questionário** para visualizar como as perguntas e notificações periódicas são configuradas sem necessidade de programação.
3. **Exportação de Resultados:** Acesse **Relatórios $\rightarrow$ Exportar Dados** para baixar a planilha consolidada pronta para análise estatística.

*(Nota: Este ambiente de demonstração utiliza registros fictícios apenas para validação funcional).*

### Vídeo de Treinamento Rápido

Para facilitar a capacitação contínua da equipe de pesquisa sem interromper a rotina do laboratório, disponibilizamos um tutorial curto de objetivo: [Acesse aqui o nosso tutorial](https://drive.google.com/file/d/1adjWPwh_S8aQyoFU9DQLlxqsvXbCD_T9/view?usp=sharing)

Além disso, você pode consultar o nosso site para conhecer mais sobre o ESMira e aprender a utilizá-lo passo a passo: [Acesse aqui o nosso site](https://fernandasfarias.github.io/labdeRedes-site/)

---

## 5. Suporte e Implantação

- **Empresa Responsável:** NexoColeta
- **Consultor Técnico:** Fernanda Silva Farias
- **Prazo de Instalação Local:** 1 a 2 dias úteis após a entrega dos equipamentos na sala de pesquisa.