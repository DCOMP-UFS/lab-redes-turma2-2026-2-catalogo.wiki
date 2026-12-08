# 📘 Manual Executivo: UrbanSense

> **Empresa Fornecedora:** Adam Guilherme Mendes Lima  
> **Categoria do Serviço:** Monitoramento e Segurança (Monitoramento Ambiental, Energético e de Cidades Inteligentes)  
> **Modelo de Implantação:** Instalação Local (na infraestrutura do cliente) realizada pela nossa equipe

---

## 1. O que é e para que serve?

O **UrbanSense** é uma plataforma instalada diretamente na rede interna da sua instituição ou laboratório para coletar, organizar e exibir, em tempo real, medições de sensores instalados em edificações, protótipos habitacionais e espaços urbanos — com total privacidade, autonomia e controle local dos dados.

**Principais benefícios para a instituição:**
* **Autonomia e Privacidade Total:** Todos os registros de temperatura, umidade, qualidade do ar, luminosidade e consumo de energia ficam armazenados dentro do próprio laboratório, funcionando continuamente mesmo se a internet externa oscilar ou cair.
* **Alertas Preventivos em Tempo Real:** O sistema identifica automaticamente quando um ambiente ou protótipo ultrapassa limites de conforto térmico, ventilação ou consumo energético, avisando a equipe de pesquisa imediatamente.
* **Painéis e Relatórios Prontos para Decisão:** Transforma leituras contínuas de sensores em gráficos claros e exportáveis, facilitando avaliações de sustentabilidade, acompanhamento em tela grande no laboratório e apresentação de resultados para gestores e parceiros.

---

## 2. Como funciona a contratação e implantação local

Diferente de ferramentas que cobram mensalidades recorrentes por dispositivo na nuvem, o **UrbanSense** é implantado **dentro da sua própria estrutura física**, entregando resposta rápida na rede local e previsibilidade de custos:

1. **Aquisição dos Equipamentos:** A instituição providencia o servidor local e os equipamentos básicos de rede listados na seção de compras abaixo.
2. **Instalação Chave na Mão:** A equipe técnica de **Adam Guilherme Mendes Lima** cuida de toda a instalação do sistema, proteção da rede interna, organização dos painéis e integração com os sensores de campo.
3. **Acesso Interno Simplificado:** Assim que concluída a entrega, coordenadores e pesquisadores acessam os painéis diretamente pelo navegador web de qualquer computador do laboratório (ou por acesso remoto protegido quando estiverem em campo).

---

## 3. Lista de Compras: Equipamentos Necessários (Infraestrutura Local)

Para que nossa equipe realize a instalação e o **UrbanSense** opere com estabilidade e margem para crescimento de pesquisas, a instituição precisará disponibilizar a seguinte estrutura física local:

| Equipamento | Especificação Mínima (Para Cotação) | Obrigatório? | Para que serve na solução? |
| :--- | :--- | :---: | :--- |
| **Servidor Local Dedicado** | Servidor de rack ou torre com processador corporativo (6+ núcleos), 32 GB de memória RAM, 2 discos sólidos rápidos de 1 TB com espelhamento (cópia automática de segurança) | Sim | **Equipamento principal** onde o sistema funciona e onde o histórico dos sensores fica protegido. |
| **Roteador / Proteção de Borda** | Roteador corporativo dedicado com controle de acesso e proteção de perímetro | Sim | Controla a entrada de internet, protege o servidor e permite receber medições externas com segurança. |
| **Distribuidor de Rede (Switch)** | Equipamento de rede corporativo de 24 a 48 portas de alta velocidade com alimentação pelo cabo de rede | Sim | Conecta os computadores das bancadas, o servidor, as antenas sem fio e os equipamentos do laboratório. |
| **Antenas Wi-Fi Corporativas de Teto** | 2 pontos de acesso sem fio modernos de uso profissional | Sim | Garantem sinal estável tanto para os notebooks da equipe quanto para os sensores sem fio em área separada. |
| **Nobreak (Proteção de Energia)** | Nobreak senoidal de 2 kVA a 3 kVA | Recomendado | Mantém o servidor e a rede funcionando em quedas rápidas de energia, evitando perda de medições e danos aos discos. |

> **Resumo para o Setor de Compras:** "Caso o laboratório já disponha de cabeamento de rede e pontos elétricos prontos, o investimento principal para colocar o **UrbanSense** em operação consiste em 1 servidor local dedicado, os equipamentos centrais de rede (roteador, distribuidor de portas e antenas sem fio) e 1 nobreak de proteção."

---

## 4. Acesso à Versão de Demonstração na Nuvem (Test Drive)

Antes de adquirir os equipamentos ou agendar a instalação local, você pode testar os painéis e recursos do **UrbanSense** no nosso ambiente de demonstração hospedado na nuvem:

* **Link de Acesso (Nuvem):** [http://3.91.151.82](http://3.91.151.82)
* **Usuário:** `gestor@urbansense.demo`
* **Senha:** `123456`

### Roteiro de Avaliação Rápida (3 minutos):
1. **Painel Principal:** Ao entrar, o painel **Conforto Térmico e Energia — Protótipo HIS** abre automaticamente na tela principal, exibindo em tempo real os medidores de temperatura, umidade, qualidade do ar, luminosidade e consumo elétrico.
2. **Simulação Prática e Alarmes:** Acesse o menu lateral **Alarmes** para visualizar como o sistema registra ocorrências quando algum indicador ambiental ultrapassa a faixa ideal definida pelo grupo.
3. **Histórico e Relatórios Gerenciais:** No canto superior do painel, altere o filtro de período (últimos 15 minutos, última hora, dia ou semana) e utilize o botão de exportação para conferir como os dados podem ser levados direto para planilhas e relatórios técnicos.

### Manual de Primeiros Passos (Acesso nos Computadores do Laboratório)
1. Abra o navegador (Chrome, Firefox ou Edge) em qualquer estação de trabalho conectada à rede do laboratório.
2. Para o teste de demonstração na nuvem, acesse [http://3.91.151.82](http://3.91.151.82) *(após a implantação definitiva no laboratório, o acesso será feito pelo endereço interno configurado na rede da instituição)*.
3. Informe o e-mail e a senha fornecidos pela coordenação do laboratório.
4. O painel principal já abre automaticamente; caso queira alternar entre outros projetos, clique em **Dashboards** no menu lateral esquerdo para visualizar os gráficos ao vivo ou exportar os dados coletados.

### Vídeos de Treinamento Rápido (Screencasts)
* **Vídeo 1 — Acesso e Visão Geral do Painel:** [Assistir no Google Drive](https://drive.google.com/file/d/13eABfj4YrY5_nfQcxPUfRR2nGFkpaJMH/view?usp=sharing)
* **Vídeo 2 — Filtros de Período, Tela Cheia e Alarmes:** [Assistir no Google Drive](https://drive.google.com/file/d/1UMBz4LW952qsCS97OeMas0aABDeB9HuS/view?usp=sharing)

*(Nota: Este ambiente na nuvem utiliza medições simuladas apenas para demonstração e pode ser reiniciado periodicamente para manutenção.)*

---

## 5. Suporte e Implantação

* **Empresa Responsável:** Adam Guilherme Mendes Lima
* **Consultor Técnico:** Adam Guilherme Mendes Lima
* **Prazo de Instalação Local:** 2 a 3 dias úteis após a entrega dos equipamentos no laboratório