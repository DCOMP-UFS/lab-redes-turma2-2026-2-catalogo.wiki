# 📘 Manual Executivo: PesquisaAI — Assistente de Pesquisa SEnM

> **Empresa Fornecedora:** Michael Alves dos Santos  
> **Categoria do Serviço:** Assistência à Pesquisa e Consulta de Documentos Científicos  
> **Modelo de Implantação:** Instalação Local (na infraestrutura do cliente) realizada pela nossa equipe

---

## 1. O que é e para que serve?

O **PesquisaAI** é uma solução proposta para instalação diretamente na infraestrutura do **Grupo de Pesquisa em Sensores Eletroquímicos e (nano)Materiais — SEnM**, com o objetivo de ajudar os pesquisadores a consultar artigos e localizar informações relevantes em materiais selecionados pelo grupo.

A solução permite fazer perguntas em português sobre os documentos disponíveis e consultar os trechos usados na elaboração das respostas. O serviço é voltado aos estudos de materiais carbonáceos para adsorção de metais e pesticidas, materiais para sensores eletroquímicos e síntese de ligantes orgânicos. A abrangência das respostas depende dos documentos adicionados ao acervo.

**Principais benefícios para a empresa:**
* **Consulta orientada ao acervo científico:** Os pesquisadores podem fazer perguntas sobre os documentos selecionados pelo grupo em um único ambiente de consulta.
* **Apoio à leitura e comparação de resultados:** A assistente pode organizar informações e valores apresentados nos artigos, permitindo conferir as unidades e as condições dos estudos.
* **Respostas com evidências para verificação:** O usuário pode consultar os trechos recuperados para avaliar se sustentam a resposta. Quando não encontra evidências suficientes, a assistente deve informar essa limitação.

As respostas precisam de revisão dos pesquisadores. O serviço não substitui a leitura dos estudos originais nem a validação experimental. A versão de demonstração foi avaliada com um artigo sobre biochar e adsorção de metais; ainda não abrange todo o acervo ou todas as linhas de pesquisa do SEnM.

---

## 2. Como funciona a contratação e implantação local

A modalidade proposta do **PesquisaAI** é implantada **dentro da infraestrutura do grupo de pesquisa**, permitindo que o servidor e os documentos sejam administrados pela instituição. O trabalho técnico de instalação e configuração é realizado pela equipe responsável pelo projeto.

A implantação local descrita neste manual é uma proposta de fornecimento. O ambiente efetivamente instalado e testado neste projeto está na nuvem, para demonstração antes de uma eventual adoção institucional.

1. **Aquisição dos Equipamentos:** O grupo ou a instituição disponibiliza o computador/servidor local e os itens de infraestrutura necessários, aproveitando os equipamentos existentes quando adequados.
2. **Instalação Chave na Mão:** A equipe técnica de **Michael Alves dos Santos** realiza a instalação da assistente, a preparação do armazenamento, a configuração de segurança e a integração à rede, seguida da inclusão e avaliação dos documentos iniciais.
3. **Acesso Interno Simplificado:** Após a instalação e os testes de aceitação, os pesquisadores autorizados acessam a assistente pelo navegador dos computadores conectados à rede da instituição. O acesso remoto deve ser planejado e protegido separadamente.

O funcionamento local, a capacidade para vários usuários e os procedimentos de recuperação precisam ser validados antes da entrega institucional. Não há contratação ou instalação física concluída documentada no projeto.

---

## 3. Lista de Compras: Equipamentos Necessários (Infraestrutura Local)

Para a instalação local proposta, o grupo precisará disponibilizar a estrutura abaixo. As especificações são uma referência inicial para cotação; o dimensionamento definitivo depende do acervo, do modelo utilizado e da quantidade de usuários simultâneos.

| Equipamento | Especificação Mínima (Para Cotação) | Obrigatório? | Para que serve na solução? |
| :--- | :--- | :---: | :--- |
| **Servidor Local / Computador Dedicado** | Processador com pelo menos 4 núcleos, 8 GB de memória e SSD de 256 GB. Recomenda-se 16 GB de memória para folga inicial. O projeto físico prevê servidor de rack de 2 unidades de altura, com SSD de 256 GB e disco adicional de 1 TB. | Sim | **Equipamento principal** onde a assistente será instalada e os documentos ficarão armazenados. A configuração local ainda precisa de teste de aceitação. |
| **Roteador / Gateway Principal** | Conexão Gigabit e suporte a gerenciamento. Modelo previsto no projeto físico: ER7206. | Sim, existente ou a adquirir | Conecta a rede do laboratório ao restante da infraestrutura e ao acesso externo autorizado. |
| **Switch de Rede Principal** | Switch gerenciável de 48 portas Gigabit. Modelo previsto: SG3452. | Conforme a rede existente | Distribui as conexões cabeadas das estações e concentra o acesso ao servidor. |
| **Switch de Infraestrutura** | Switch de 10 portas Gigabit, com 8 portas capazes de alimentar equipamentos pela rede. Modelo previsto: SG2210MP. | Conforme a rede existente | Conecta dispositivos de infraestrutura e o ponto de acesso sem fio previsto no projeto. |
| **Ponto de Acesso Sem Fio** | Modelo previsto: EAP225, montagem em teto. | Se houver acesso por Wi-Fi | Disponibiliza acesso sem fio aos usuários autorizados no laboratório. |
| **Armazenamento para Cópias de Segurança** | Unidade separada do servidor, dimensionada conforme o volume e a frequência das cópias. | Recomendado | Permite recuperar documentos e configurações em caso de falha. O disco adicional dentro do próprio servidor não substitui uma cópia externa. |
| **Nobreak** | Modelo previsto no projeto físico: senoidal de 3 kVA, para rack, com dimensionamento elétrico a conferir. | Recomendado | Protege os equipamentos contra interrupções de energia e permite o desligamento controlado. |

> **Resumo para o Setor de Compras:** Caso o grupo já possua rede cabeada, gateway e conexões adequadas, priorizar um servidor dedicado, armazenamento separado para cópias de segurança e proteção elétrica. Os switches e o ponto de acesso devem ser adquiridos apenas se necessários à adequação da rede. A planta e o orçamento físico detalham também rack, cabeamento e acessórios.

O projeto físico contém estimativas, não comprovação de compra ou instalação. Os equipamentos locais não precisam ser adquiridos para acessar a demonstração na nuvem.

---

## 4. Acesso à Versão de Demonstração na Nuvem (Test Drive)

Antes de adquirir os equipamentos ou agendar a instalação local, o grupo pode avaliar as funcionalidades do piloto em um ambiente de demonstração hospedado na Amazon Web Services. A versão disponível utiliza um artigo científico de acesso aberto, com consulta a trechos e geração de respostas em português.

* **Link de Acesso (Nuvem):** [https://senm-chat.107-20-59-245.sslip.io/](https://senm-chat.107-20-59-245.sslip.io/)
* **Usuário:** Não se aplica ao modo de acesso compartilhado do piloto.
* **Senha:** Dispensada se a proteção da instância tiver sido desativada conforme o procedimento de demonstração; caso a tela ainda solicite senha, pedir acesso ao responsável. A remoção não foi confirmada no registro da elaboração deste manual.

### Roteiro de Avaliação Rápida (3 minutos):
1. **Painel Principal:** Ao entrar, selecione o espaço de pesquisa **SEnM** e identifique a área de perguntas. A base inicial contém o artigo “Biochar as Alternative Material for Heavy Metal Adsorption from Groundwaters: Lab-Scale (Column) Experiment Review”, publicado em *Materials*, 2024, 17, 809.
2. **Simulação Prática:** Envie: **“Segundo o artigo, como a vazão afetou a adsorção de chumbo no experimento que compara RCS e Mg-B? Apresente os valores em uma tabela, preserve as unidades e cite a fonte recuperada. /no_think”**. A resposta pode demorar enquanto o modelo é carregado.
3. **Relatórios Gerenciais:** Nesta solução, a avaliação ocorre pela resposta e suas evidências, sem um módulo de relatórios gerenciais implantado. Abra **Fontes / Sources** para conferir os trechos e verificar os valores apresentados. Em seguida, pergunte pelo limite de detecção de um sensor do SEnM para glifosato: a assistente deve reconhecer que essa informação não foi encontrada na base disponibilizada.

*(Nota: Este ambiente utiliza um artigo científico público, não dados fictícios. Não foi configurado reinício automático periódico. A demonstração depende de a instância estar ligada, do endereço público atual e da configuração de acesso. O link registra o último endereço informado e precisa ser conferido antes da apresentação. Não há validação de capacidade para muitos usuários simultâneos.)*

O acesso sem senha é destinado à demonstração temporária: no modo de usuário único, visitantes também podem acessar configurações e conversas. Não adicionar documentos confidenciais nesse ambiente. Para compartilhamento permanente, separar a consulta pública da administração protegida.

---

## 5. Suporte e Implantação

* **Empresa Responsável:** Michael Alves dos Santos — responsável pelo projeto acadêmico.
* **Consultor Técnico:** Michael Alves dos Santos.
* **Prazo de Instalação Local:** A definir após levantamento da infraestrutura, disponibilização dos equipamentos e validação dos requisitos. Não há prazo contratado ou instalação local concluída documentada.
