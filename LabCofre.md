# 📘 Manual Executivo: LabCofre — Nuvem Privada para Laboratórios de Pesquisa

> **Empresa Fornecedora:** Iago Lucas Santos Marques de Souza  
> **Categoria do Serviço:** Armazenamento e Colaboração em Nuvem Privada para Pesquisa Científica  
> **Modelo de Implantação:** Instalação Local (na infraestrutura do cliente) realizada pela nossa equipe  
> **Tecnologia:** Nextcloud Hub (Software Livre), com Nginx, Redis e PostgreSQL  
> **Cliente de referência:** Grupo de Pesquisa em Geometria Diferencial — Universidade Federal de Sergipe (UFS), Sala 101, Prédio CT-09

---

## 1. O que é e para que serve?

O **LabCofre** é uma solução instalada diretamente na rede do seu laboratório para ajudar gestores e coordenadores de pesquisa a **guardar, versionar e compartilhar tudo o que o grupo produz** (artigos em LaTeX, bases bibliográficas, códigos e anotações) com total privacidade e controle local. Ela é baseada no **Nextcloud Hub**, plataforma de Software Livre, sem custo de licença.

No laboratório de referência, 46 computadores (45 pesquisadores/alunos e 1 professor) e os notebooks pessoais da equipe passam a trabalhar sobre os mesmos arquivos, sempre atualizados, sem depender de e-mail, pen drive ou serviços de nuvem de terceiros.

**Principais benefícios para o laboratório:**
* **Autonomia e Privacidade:** Artigos, resultados e dados de pesquisa ficam armazenados dentro da própria instituição, em servidor próprio, separado da rede geral da universidade. Sem mensalidade e sem depender de internet externa para trabalhar no dia a dia.
* **Controle de versões dos trabalhos:** Cada alteração em um artigo ou rascunho fica registrada. Se alguém apagar ou sobrescrever um arquivo por engano, é possível voltar à versão anterior. Se duas pessoas editarem o mesmo arquivo ao mesmo tempo, o sistema bloqueia a gravação simultânea e guarda as duas versões (uma delas como "cópia de conflito"), sem corromper o arquivo.
* **Trabalho integrado ao dia a dia do grupo:** Os programas que o grupo já usa (editores de LaTeX, SageMath, Mathematica, Python/JupyterLab) continuam instalados nos computadores, e os arquivos que eles produzem ficam em pastas sincronizadas automaticamente. As bases bibliográficas (arquivos `.bib`) podem ficar em uma pasta compartilhada com todo o grupo, e cada pesquisador pode sincronizar os anexos (PDFs) da sua biblioteca pessoal do Zotero com o servidor.
* **Segurança e continuidade:** Os dados ficam gravados em dois discos espelhados, o servidor tem proteção contra queda de energia (nobreak) e a rede é dividida em áreas isoladas (equipe, servidor, administração e Wi-Fi), com firewall dedicado e acesso externo liberado só se o laboratório quiser. O espelhamento protege contra a falha de um disco. Para se proteger também de exclusões em massa ou de perda do servidor, recomendamos o disco de backup listado na seção 3.

---

## 2. Como funciona a contratação e implantação local

Diferente de sistemas que dependem de mensalidades em nuvem, o **LabCofre** é implantado **dentro do seu laboratório**, com acesso rápido pela rede interna Gigabit:

1. **Aquisição dos Equipamentos:** O laboratório providencia o servidor local e os itens de rede listados na tabela abaixo. A obra de cabeamento (47 pontos de rede certificados) e a reforma da sala seguem o edital da instituição.
2. **Instalação Chave na Mão:** A equipe técnica de **Iago Lucas Santos Marques de Souza** realiza toda a instalação do sistema, a configuração de segurança, a separação da rede em áreas e o cadastro dos usuários e grupos de pesquisa.
3. **Acesso Interno Simplificado:** Após a instalação, cada pesquisador acessa o sistema pelo navegador de qualquer computador do laboratório, ou instala o programa **Nextcloud Desktop**, que mantém as pastas do seu notebook sincronizadas automaticamente. Para o acesso de fora do laboratório (opcional), a instituição fornece um endereço de internet fixo.

---

## 3. Lista de Compras: Equipamentos Necessários (Infraestrutura Local)

Para que nossa equipe instale o sistema e ele opere sem lentidão para os 46 computadores do laboratório e os notebooks da equipe, o laboratório precisará disponibilizar a seguinte estrutura física local:

| Equipamento | Especificação Mínima (Para Cotação) | Obrigatório? | Para que serve na solução? |
| :--- | :--- | :---: | :--- |
| **Servidor Local (formato rack, 2U)** | 2 processadores Intel Xeon (ou equivalente), 64 GB de memória, 2 discos SSD NVMe espelhados de 2 TB cada (cerca de 40 GB por usuário, com folga para versões e crescimento), 2 portas de rede Gigabit | Sim | **Equipamento principal** onde o sistema será instalado e onde todos os arquivos da pesquisa ficarão guardados. |
| **Roteador de Borda com Firewall** | Equipamento dedicado, 4 ou mais portas Gigabit e porta para fibra óptica (a fibra chega da instituição) | Sim | Ponto de entrada da internet. Protege o servidor, separa as áreas da rede e define quem pode acessar o quê. |
| **Switch de Rede** | Gerenciável, 48 portas Gigabit que alimentam equipamentos pelo próprio cabo, com 2 a 4 portas extras para fibra | Sim | Distribui a rede para os 46 computadores e para o ponto de Wi-Fi, separa as áreas da rede e permite identificar falhas por porta. |
| **Componentes de fibra óptica** | 3 transceivers SFP/SFP+, 1 distribuidor óptico (DIO) de rack e 2 cordões ópticos LC duplex | Sim | Ligam a fibra da instituição ao firewall e o firewall ao switch. |
| **Nobreak** | Senoidal online, 3 kVA, formato rack, autonomia de 30 minutos | Sim | Protege servidor, firewall e switch contra queda de energia e evita perda de dados ou desligamentos bruscos. |
| **Rack 19" 24U e acessórios** | Armário fechado com ventilação, régua de tomadas 20A, 2 painéis de conexão de 24 portas, organizadores e cabos de rede categoria 6 | Sim | Abriga e organiza todos os equipamentos da sala técnica. |
| **Ponto de Acesso Wi-Fi** | Corporativo, padrão Wi-Fi 6, alimentado pelo cabo de rede | Recomendado | Permite que os notebooks pessoais dos pesquisadores sincronizem os arquivos sem cabo, em uma rede separada da dos computadores do laboratório. |
| **Disco de backup** | Disco externo ou NAS com capacidade igual ou maior que a do servidor | Recomendado | Guarda cópias periódicas dos arquivos e do banco de dados, para recuperar o sistema mesmo em caso de perda do servidor. |

> **Resumo para o Setor de Compras:** Para o laboratório de 46 computadores, a compra de hardware da solução é de **1 servidor dedicado, 1 roteador com firewall, 1 switch de 48 portas, os componentes de fibra óptica, 1 nobreak, 1 rack com acessórios, 1 ponto de Wi-Fi e 1 disco de backup**. O cabeamento de 47 pontos e a reforma da sala seguem o edital da obra. **Os computadores, monitores e periféricos não fazem parte do edital** e precisam de compra separada, caso o laboratório ainda não os tenha. Se o laboratório já tiver cabeamento certificado e rack, o investimento se reduz ao servidor, firewall, switch, componentes de fibra, nobreak, Wi-Fi e backup.

---

## 4. Acesso à Versão de Demonstração na Nuvem (Test Drive)

Antes de adquirir os equipamentos ou agendar a instalação local, você pode testar todas as funcionalidades do sistema através do nosso ambiente de demonstração hospedado na nuvem:

* **Link de Acesso (Nuvem):** https://ec2-184-73-160-136.compute-1.amazonaws.com/
* **Usuário:** `demo`
* **Senha:** `nextcloudufs12345_`

> **Aviso do navegador:** a demonstração usa um certificado de segurança de teste. Ao abrir o link, o navegador vai exibir um alerta. Clique em **Avançado** e depois em **Continuar para o site**. Na instalação definitiva, o laboratório recebe um certificado válido e esse alerta não aparece.

### Roteiro de Avaliação Rápida (3 minutos):
1. **Painel Principal:** Ao entrar, observe a tela **Arquivos**, com as pastas do grupo (por exemplo, "Artigos", "Bibliografia" e "Códigos"), o que foi compartilhado com você e os arquivos recentes.
2. **Simulação Prática:** Clique no botão **+** e envie um documento de exemplo, como um artigo em LaTeX. Clique nos três pontos ao lado dele, escolha **Compartilhar** e dê acesso a um colega. Edite o arquivo e abra o **histórico de versões** para ver cada alteração e restaurar uma versão anterior.
3. **Biblioteca Compartilhada:** Abra a pasta **Bibliografia** para ver como os arquivos de referências do grupo (`.bib`) ficam disponíveis para todos os pesquisadores, e confirme em outro navegador ou no celular que o mesmo arquivo aparece atualizado.

**Link de vídeos exemplo:** https://www.youtube.com/playlist?list=PLGpZIYbgq_os **(ATIVAR LEGENDA EM TODOS OS VÍDEOS)**

*(Nota: Este ambiente na nuvem utiliza dados fictícios apenas para demonstração e pode ser apagado ou ficar temporariamente fora do ar. Não envie dados reais de pesquisa.)*

---

## 5. Suporte e Implantação

* **Empresa Responsável:** Iago Lucas Santos Marques de Souza
* **Consultor Técnico:** Iago Lucas Santos Marques de Souza
* **Contato:** eolukas@academico.ufs.br
* **Prazo de Instalação Local:** 2 a 3 dias úteis após a entrega dos equipamentos e a conclusão do cabeamento da sala
* **Garantia:** mínima de 5 anos para materiais e serviços de cabeamento, conforme o edital da instituição
* **Treinamento:** manual de primeiros passos e vídeos de treinamento para os usuários (ver `landing-page/index.md`)
* **Após a instalação:**
  * **Nossa equipe:** aplica as atualizações de segurança do sistema, verifica mensalmente se os backups estão sendo feitos e podem ser restaurados, e dá suporte remoto em caso de falha.
  * **Administrador do laboratório (professor responsável):** cadastra e remove usuários, cria os grupos e pastas de pesquisa e define as permissões de acesso, pelo próprio painel do sistema, sem precisar de conhecimento técnico.
