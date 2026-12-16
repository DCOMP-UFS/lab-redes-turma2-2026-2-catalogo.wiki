# 📘 Manual Executivo: RPR ShieldGeo

> **Empresa Fornecedora:** RPR Redes e Soluções Ltda. *(Consultor: Rian Purificação de Oliveira)*  
> **Categoria do Serviço:** Segurança Cibernética, Proteção Ativa e Controle de Acesso de Redes  
> **Modelo de Implantação:** Instalação Local (na infraestrutura do cliente) realizada pela nossa equipe

---

## 1. O que é e para que serve?

O **RPR ShieldGeo** é uma solução de segurança e proteção ativa instalada diretamente na rede interna da sua instituição para ajudar gestores e coordenadores — como o grupo de **Engenharia Geotécnica e de Pavimentos (CCET/UFS)** — a proteger laudos técnicos, ensaios de campo, estudos de fundações, solos, barragens de terra e pesquisas em pavimentação asfáltica contra acessos indevidos, com total privacidade e controle local.

**Principais benefícios para a instituição:**
- 🔒 **Autonomia e Privacidade Total:** Todos os dados, registros de auditoria e alertas de segurança ficam armazenados exclusivamente dentro do servidor local do próprio laboratório, sem depender de mensalidades ou serviços em nuvem externa para funcionar.
- 🛡️ **Detecção Precoce e Bloqueio de Intrusões:** Isola automaticamente os setores de trabalho e cria ambientes de isca inteligentes que identificam e bloqueiam imediatamente tentativas de invasão ou exploração antes que qualquer pessoa não autorizada alcance os 29 computadores dos pesquisadores ou os arquivos de ensaios.
- 📊 **Relatórios Claros para Decisão:** Gera registros organizados de ocorrências com data, hora, endereço de origem e ações executadas, permitindo à coordenação acompanhar a segurança da rede de forma simples, transparente e objetiva.

---

## 2. Como funciona a contratação e implantação local

Diferente de plataformas que dependem de mensalidades recorrentes em nuvem, o **RPR ShieldGeo** é implantado **dentro da estrutura física da sua instituição**, garantindo velocidade máxima na rede interna e sigilo absoluto dos dados de pesquisa:

1. 🛒 **Aquisição dos Equipamentos:** A instituição providencia o servidor local dedicado, os equipamentos de rede e os itens de cabeamento listados na tabela abaixo (dimensionados para atender **29 estações de trabalho** com margem de expansão).
2. 🛠️ **Instalação Chave na Mão:** A equipe técnica da **RPR Redes e Soluções Ltda.** realiza toda a instalação física, a organização dos setores da rede, a configuração das regras de proteção, a etiquetagem dos pontos e os testes de certificação.
3. 💻 **Acesso Interno Simplificado:** Após a entrega, a equipe de pesquisa trabalha normalmente nas 29 estações com navegação estável, enquanto a coordenação acompanha os painéis e registros pelo navegador de qualquer computador autorizado conectado à rede interna.

---

## 3. Lista de Compras: Equipamentos Necessários (Infraestrutura Local)

Para que nossa equipe instale o sistema e ele opere com alta estabilidade atendendo às **29 estações de trabalho**, sua instituição precisará disponibilizar a seguinte estrutura física local:

| Equipamento / Material | Especificação Mínima (Para Cotação) | Qtd | Obrigatório? | Investimento Estimado | Para que serve na solução? |
| :--- | :--- | :---: | :---: | :---: | :--- |
| 🖥️ **Servidor Local Dedicado** | Servidor em rack (2U) com 2 processadores corporativos, 64 GB de memória RAM e armazenamento rápido espelhado | 01 | Sim | R$ 25.000,00 | **Equipamento principal** onde o sistema de proteção será instalado e onde os registros ficarão armazenados localmente. |
| 🔥 **Roteador / Firewall de Borda** | Roteador corporativo dedicado com controle avançado de regras de entrada e saída de dados | 01 | Sim | R$ 4.000,00 | Ponto principal de entrada da internet, responsável por filtrar acessos externos e proteger o perímetro da rede. |
| 🔀 **Switches de Rede (24 portas)** | Switches gerenciáveis de alta velocidade com 24 portas cada (48 portas totais para cobrir as 29 estações e expansões) | 02 | Sim | R$ 7.000,00 *(R$ 3.500/un)* | Interligam as **29 estações de trabalho** e isolam o tráfego dos pesquisadores da área de servidores e gerência. |
| 🔋 **Nobreak (UPS)** | Nobreak senoidal online dupla conversão (formato rack 2U) com autonomia mínima de 30 minutos | 01 | Recomendado | R$ 6.000,00 | Protege o servidor e os equipamentos de rede contra quedas de energia, evitando desligamentos bruscos e perda de registros. |
| 🧵 **Cabeamento e Acessórios de Rede** | 2 caixas de cabo de rede de alta velocidade (610m totais), 2 painéis de distribuição de 24 portas, conectores e canaletas | 01 Lote | Sim *(se não houver rede)* | R$ 4.100,00 | Conecta fisicamente as **29 bancadas de trabalho** até o rack central com organização e certificação. |

> 💰 **Resumo para o Setor de Compras:** O investimento total estimado em equipamentos e materiais de infraestrutura para atender às **29 estações de trabalho** é de **R$ 46.100,00** *(mais mão de obra de instalação sob consulta)*. Caso o laboratório já possua o cabeamento estruturado funcionando até as 29 bancadas, o investimento concentra-se nos equipamentos ativos do rack (servidor dedicado, roteador de borda, 2 switches e nobreak), totalizando **R$ 42.000,00**.

---

## 4. Acesso à Versão de Demonstração na Nuvem (Test Drive)

Antes de adquirir os equipamentos ou agendar a instalação local, você pode avaliar o comportamento do sistema através do nosso ambiente de demonstração hospedado na nuvem:

- 🌐 **Página de Apresentação do Produto:** `http://54.209.10.60/` 
- 🖥️ **Console Administrativo Monitorado:** `http://54.209.10.60:8080/admin`
- 💻 **Terminal de Demonstração (Simulação de Acesso):** `ssh -p 2222 admin@4.209.10.60` (IP ATUAL)
- 👤 **Usuário de Teste:** `admin`
- 🔑 **Senha de Teste:** Qualquer senha de demonstração *(ex.: `1234`)*

### ⏱️ Roteiro de Avaliação Rápida:
1. **Painel Principal:** Acesse a página de apresentação (`http://54.209.10.60/`) para visualizar o resumo da arquitetura de proteção e o botão de acesso direto ao ambiente de demonstração.
2. **Simulação Prática (Console Web):** Clique no botão para abrir o console monitorado (`:8080/admin`) no navegador e comprove como o sistema registra imediatamente cada tentativa de acesso externo.
3. **Auditoria de Acesso Restrito:** Conecte-se ao terminal de demonstração, liste os arquivos internos (`ls`) e tente abrir um documento sensível (`cat laudos_barragens_2026.pdf`) para observar o bloqueio imediato (*Permission denied*) e o registro completo de auditoria (data, hora, origem e ações executadas).

> ℹ️ *(Nota: Este ambiente na nuvem utiliza dados fictícios apenas para demonstração e permanece pausado fora dos horários de avaliação para economia de recursos).*

---

## 5. Artefatos Técnicos e Vídeo Demonstrativo

- 📂 **Repositório Técnico do Projeto (Documentação e Automação):** [DCOMP-UFS/lab-redes-turma2-2026-2-repo-RianPOliveira](https://github.com/DCOMP-UFS/lab-redes-turma2-2026-2-repo-RianPOliveira)
- 🎬 **Vídeo de Demonstração (Screencast):** [Assistir no Google Drive](https://drive.google.com/file/d/1A6cjD76-6cQQkGzoIadM6vyrh3orcufj/view)

---

## 6. Suporte e Implantação

- 🏢 **Empresa Responsável:** RPR Redes e Soluções Ltda.
- 👨‍💻 **Consultor Técnico:** Rian Purificação de Oliveira
- ⏳ **Prazo de Instalação Local:** 2 dias úteis após a entrega dos equipamentos no laboratório