# 📘 Manual Executivo: Pinoted

> **Empresa Fornecedora:** Eduardo Curcino Monteiro Filho  
> **Categoria do Serviço:** Redação Colaborativa e Documentação Científica  
> **Modelo de Implantação:** Serviço autogerenciado na nuvem integrado à infraestrutura do laboratório

---

## 1. O que é e para que serve?

O **Pinoted** é uma plataforma de escrita colaborativa voltada para equipes acadêmicas, laboratórios e grupos de pesquisa que precisam produzir artigos, relatórios técnicos e documentos científicos em conjunto diretamente pelo navegador.

**Principais benefícios para a instituição:**
* **Edição simultânea em tempo real:** Vários autores trabalham no mesmo documento ao mesmo tempo, visualizando a prévia formatada em PDF lado a lado sem conflitos de versão.
* **Acesso imediato sem burocracia:** Cada usuário entra direto na ferramenta com criação automática de sessão no navegador, sem precisar cadastrar e-mail ou gerenciar senhas para começar a produzir.
* **Controle institucional e exportação completa:** Os documentos e o histórico permanecem sob gestão da instituição, com download rápido do PDF final e do pacote completo de arquivos-fonte.

---

## 2. Como funciona a contratação e implantação

O **Pinoted** combina a praticidade de um servidor dedicado na nuvem com a infraestrutura de estações e conectividade do laboratório:

1. **Preparação da Infraestrutura Local:** A instituição disponibiliza as estações de trabalho com navegador atualizado e a rede interna do laboratório conforme a lista de compras abaixo.
2. **Implantação Chave na Mão:** A equipe técnica de **Eduardo Curcino Monteiro Filho** realiza toda a instalação do serviço, configuração de segurança, rotinas de cópia de segurança diária e testes de funcionamento.
3. **Acesso Simplificado pelo Navegador:** Após a ativação, professores, alunos e pesquisadores acessam o endereço da plataforma diretamente pelo navegador, criando sessões instantâneas e compartilhando projetos por link.

---

## 3. Lista de Compras: Equipamentos Necessários (Infraestrutura Local)

Para que os usuários utilizem o serviço com fluidez no laboratório, a instituição precisará disponibilizar a seguinte estrutura física:

| Equipamento | Especificação Mínima (Para Cotação) | Obrigatório? | Para que serve na solução? |
| :--- | :--- | :---: | :--- |
| **Estações de Trabalho e Periféricos (48 un.)** | Computador Quad-Core, 8 GB RAM, SSD 256 GB, placa de rede Gigabit, monitor, teclado e mouse | Sim | Postos de trabalho para redação colaborativa, visualização de PDFs e operação no laboratório. |
| **Switch de Acesso (48 portas)** | Switch Gigabit gerenciável de 48 portas | Sim | Interliga todos os 48 computadores do laboratório à rede institucional com desempenho estável. |
| **Switch PoE (8 portas) e Ponto de Acesso Wi-Fi** | Switch Gigabit PoE de 8 portas + 1 Access Point corporativo | Recomendado | Fornece conectividade sem fio para dispositivos móveis e notebooks visitantes no ambiente. |
| **Cabeamento Estruturado e Rack** | Rack 18U, 3 patch panels de 24 portas e 49 pontos de rede Cat6 certificados | Sim | Organiza e garante a qualidade física da conexão de cada estação e do ponto Wi-Fi. |
| **Nobreak** | Nobreak senoidal para proteção dos equipamentos do rack | Recomendado | Protege os ativos de rede contra quedas de energia e evita interrupções abruptas durante o uso. |

> **Resumo para o Setor de Compras:** Caso o laboratório já possua mobiliário, computadores e rede cabeada em funcionamento, basta validar o aproveitamento dos ativos existentes e manter a instância dedicada na nuvem para hospedar o serviço.

---

## 4. Acesso à Versão de Demonstração na Nuvem (Test Drive)

Antes de adquirir os equipamentos ou agendar a implantação completa, você pode testar todas as funcionalidades do **Pinoted** através do nosso portal e ambiente de demonstração na nuvem:

* **Portal / Landing Page:** [https://dcomp-ufs.github.io/lab-redes-turma2-2026-2-repo-Eduardo1Monteiro/](https://dcomp-ufs.github.io/lab-redes-turma2-2026-2-repo-Eduardo1Monteiro/)
* **Link de Acesso Direto (Nuvem):** [http://54.237.219.54/](http://54.237.219.54/)
* **Usuário e Senha:** **Não são necessários.** Ao abrir o link da aplicação, uma sessão individual é criada automaticamente para o seu navegador.

### Roteiro de Avaliação Rápida (3 minutos):
1. **Painel de Projetos:** Ao abrir o link na nuvem, sua sessão já entra diretamente na tela de projetos. Clique em **Create a new project → Blank project** e dê o nome `Relatorio de pesquisa`.
2. **Edição e Geração de PDF:** Edite o texto no editor à esquerda e clique em **Recompile** para ver o documento formatado em PDF atualizado na direita.
3. **Colaboração por Link:** Clique em **Share → Turn on link sharing**, copie o link gerado e abra em uma janela anônima (ou envie para um colega). Uma nova sessão será criada automaticamente para edição simultânea.
4. **Exportação:** Clique em **Download PDF** para baixar o documento final ou retorne à lista de projetos e clique em **Download .zip file** para salvar todos os arquivos-fonte.

### Vídeos de Demonstração Rápida
* [1. Criar um projeto e compilar o primeiro PDF](https://dcomp-ufs.github.io/lab-redes-turma2-2026-2-repo-Eduardo1Monteiro/videos/01-criar-e-compilar.webm)
* [2. Editar o mesmo documento em colaboração](https://dcomp-ufs.github.io/lab-redes-turma2-2026-2-repo-Eduardo1Monteiro/videos/02-colaborar.webm)
* [3. Baixar o PDF e os arquivos-fonte](https://dcomp-ufs.github.io/lab-redes-turma2-2026-2-repo-Eduardo1Monteiro/videos/03-exportar.webm)

*(Nota: Este ambiente na nuvem destina-se a demonstração e avaliação da plataforma com documentos fictícios).*

---

## 5. Suporte e Implantação

* **Empresa Responsável:** Eduardo Curcino Monteiro Filho
* **Consultor Técnico:** Eduardo Curcino Monteiro Filho
* **Prazo de Implantação:** 1 a 2 dias úteis após a disponibilização da infraestrutura local e liberação do acesso de rede
