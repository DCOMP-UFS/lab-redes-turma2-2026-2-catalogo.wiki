# 📘 Manual Executivo: L'Esporte DataStudio

> **Empresa Fornecedora:** Giovani Barros Luna Gomes  
> **Categoria do Serviço:** Modelagem Visual e Engenharia de Bancos de Dados Científicos  
> **Modelo de Implantação:** Instalação Local (na infraestrutura do cliente) realizada pela nossa equipe

---

## 1. O que é e para que serve?

O **L'Esporte DataStudio** é uma plataforma visual instalada diretamente na rede interna do laboratório para ajudar coordenadores, professores e pesquisadores a projetar, organizar e atualizar bases de dados de atletas, equipes e avaliações esportivas com total privacidade, padronização e controle local.

**Principais benefícios para a instituição:**
- **Autonomia e Privacidade dos Dados:** Todo o planejamento das estruturas de dados e os projetos ficam armazenados dentro da própria rede do laboratório, sem depender de mensalidades em nuvem externa ou expor informações sensíveis de pesquisa.
- **Agilidade na Organização de Pesquisas:** Permite desenhar visualmente como as informações se conectam (por exemplo, ligando modalidades, times, atletas e fichas de avaliação), reduzindo erros manuais e retrabalho na criação de bancos de dados.
- **Padronização e Evolução Segura:** Gera automaticamente os códigos prontos para atualizar o banco de dados real da instituição, garantindo que novos campos, regras de integridade e melhorias de desempenho sejam aplicados sem perda de histórico.

---

## 2. Como funciona a contratação e implantação local

Diferente de plataformas que cobram licenças mensais por usuário em servidores externos, o **L'Esporte DataStudio** é implantado **dentro da infraestrutura física do laboratório**, garantindo velocidade máxima na rede interna e custo previsível:

1. **Aquisição dos Equipamentos:** A instituição providencia o servidor dedicado e os itens de conectividade e proteção elétrica listados na tabela abaixo.
2. **Instalação Chave na Mão:** A equipe técnica realiza toda a montagem lógica, configuração de segurança da rede interna, instalação do sistema e testes de validação.
3. **Acesso Interno Simplificado:** Após a entrega, pesquisadores e alunos acessam a ferramenta diretamente pelo navegador de qualquer uma das 48 estações das bancadas ou pela rede sem fio autorizada, com apoio do nosso portal interativo de treinamento.

---

## 3. Lista de Compras: Equipamentos Necessários (Infraestrutura Local)

Para que nossa equipe instale o sistema e ele atenda com folga todas as estações de trabalho e dispositivos móveis do laboratório, a instituição precisará disponibilizar a seguinte estrutura física local:

| Equipamento | Especificação Mínima (Para Cotação) | Obrigatório? | Para que serve na solução? |
| :--- | :--- | :---: | :--- |
| **Servidor de Rack Dedicado** | Processador 2x Intel Xeon, 64 GB de memória RAM, armazenamento SSD NVMe em redundância (RAID) | Sim | **Equipamento principal** onde o sistema será instalado e onde os projetos e dados locais ficarão armazenados com alta disponibilidade. |
| **Roteador / Firewall de Borda** | Roteador corporativo Gigabit Multi-WAN com suporte a gerenciamento centralizado e segurança integrada (ref.: TP-Link Omada ER7206) | Sim | Ponto de entrada da internet institucional, responsável por isolar o servidor e proteger o acesso interno. |
| **Switch de Rede Corporativo** | Switch gerenciável Gigabit de 48 portas com alimentação pela rede (PoE+) e uplinks ópticos (ref.: TP-Link Omada SG3452P) | Sim | Conecta todas as 48 estações das bancadas ao servidor local com velocidade máxima e estabilidade. |
| **Ponto de Acesso Sem Fio (Wi-Fi 6)** | Access Point corporativo de teto padrão Wi-Fi 6 AX3000 (ref.: TP-Link Omada EAP650) | Recomendado | Garante cobertura sem fio estável em toda a sala para notebooks e tablets de pesquisadores. |
| **No-Break (UPS) de Rack** | No-Break senoidal online de dupla conversão de 3 kVA (3000 VA), padrão Rack 2U, com autonomia mínima de 30 min | Recomendado | Protege o servidor e os ativos de rede contra oscilações e quedas de energia, evitando perda de dados ou desligamentos bruscos. |
| **Cabeamento Estruturado e Acessórios** | 3 caixas de cabo de rede Cat6 (305 m), 2 Patch Panels de 24 portas, 50 conectores fêmea, 50 cabos de manobra (1,5 m) e eletrodutos | Sim | Garante a interligação física certificada e organizada entre o rack central e as 48 bancadas do laboratório. |

> **Resumo para o Setor de Compras:** O investimento total estimado para a infraestrutura física completa (servidor, ativos de rede, proteção elétrica e cabeamento para 48 estações) é de **R$ 39.461,21**, com cotações baseadas em referências oficiais de compras públicas (PNCP) e mercado corporativo.

---

## 4. Acesso à Versão de Demonstração na Nuvem (Test Drive)

Antes de adquirir os equipamentos ou agendar a instalação local, você pode testar todas as funcionalidades do **L'Esporte DataStudio** através do nosso ambiente de demonstração hospedado na nuvem, acompanhado pelo portal de treinamento dos usuários:

- **Link de Acesso (Nuvem):** `https://98.89.171.52.nip.io`
- **Usuário:** `lesporte`
- **Senha:** `lesporte2026`

### Roteiro de Avaliação Rápida:
1. **Importação de Estrutura Existente:** No menu de importação, carregue um roteiro de banco de dados de exemplo (com tabelas de *esportes*, *times* e *atletas*) e observe como a plataforma desenha automaticamente todo o diagrama visual com suas conexões.
2. **Criação Visual e Vínculo de Novas Tabelas:** No painel lateral, clique em **`+`** para criar uma nova tabela (por exemplo, `avaliacoes`), adicione seus campos e arraste uma linha de ligação até a tabela `atletas` para relacionar os registros sem precisar escrever código manualmente.
3. **Regras de Desempenho e Exportação Pronta:** Adicione um índice de busca ou de unicidade (por exemplo, para impedir o cadastro duplicado de um mesmo time na mesma modalidade) e clique em **Exportar** para conferir o código final atualizado e pronto para aplicação no banco de dados.

> [!TIP]
> **Tutorial Completo:** É possível acessar um tutorial mais completo, com vídeos demonstrativos, no link: **[https://giovani-labredes.vercel.app/](https://giovani-labredes.vercel.app/)**

---

## 5. Suporte e Implantação

- **Empresa Responsável:** Giovani Barros Luna Gomes
- **Consultor Técnico:** Giovani Barros Luna Gomes
- **Prazo de Instalação Local:** 2 a 3 dias úteis após a entrega e validação dos equipamentos no laboratório.
