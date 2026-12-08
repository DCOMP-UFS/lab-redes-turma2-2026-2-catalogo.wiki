# Manual Executivo: FundamentoDados

> **Responsável pelo projeto acadêmico:** Iasmin Victória Teixeira Barreto  
> **Instituição:** Universidade Federal de Sergipe (UFS) — DCOMP  
> **Cliente/beneficiário:** Grupo de pesquisa PROPEC  
> **Categoria do serviço:** Gestão de acervos e dados de pesquisa  
> **Modelo apresentado:** Simulação acadêmica de rede local e demonstração em laboratório AWS

> **Importante:** este projeto não prevê compra, obra, contratação ou implantação física na UFS. O cenário local descrito neste manual é conceitual. A demonstração da aplicação ocorre em um laboratório separado, sem disponibilidade permanente garantida.

---

## 1. O que é e para que serve?

O **FundamentoDados** é uma proposta de serviço para organizar e facilitar a consulta a dados econômicos de Sergipe, artigos, relatórios e outros materiais produzidos pelo grupo PROPEC.

Em um único ambiente, pesquisadores podem localizar registros, consultar informações sobre os materiais, baixar arquivos autorizados e preparar novos cadastros. O objetivo é apoiar a organização e o compartilhamento responsável dos resultados de pesquisa.

### Principais benefícios

* **Informação organizada:** os materiais podem ser descritos com título, autores, resumo, período e licença, facilitando sua identificação.
* **Busca e consulta:** pesquisadores podem encontrar registros e consultar os arquivos disponibilizados.
* **Acesso controlado:** o acesso às funções de cadastro e administração deve ser concedido somente a pessoas autorizadas.
* **Preservação planejada:** o projeto considera cópias de segurança e procedimentos de recuperação para proteger os registros e arquivos.

Esses benefícios descrevem a finalidade do serviço; não significam que uma infraestrutura local esteja instalada na UFS.

---

## 2. Como funciona o cenário e a demonstração

O projeto reúne dois componentes distintos:

1. **Cenário local simulado:** representa como uma rede de laboratório poderia atender pesquisadores e um servidor de acervo. Não há rede física instalada nem compra de equipamentos prevista.
2. **Demonstração de laboratório na AWS:** ambiente separado usado para homologação e apresentação da aplicação. É temporário, pode ficar indisponível e não tem disponibilidade 24 horas por dia garantida.

Quando houver uma demonstração autorizada, o acesso é feito pelo navegador e os dados vigentes de endereço e acesso devem ser solicitados à equipe por canal seguro. O endereço público pode mudar; este manual não publica URL, usuário, senha ou token.

---

## 3. Estrutura de referência do cenário local

Os equipamentos abaixo são premissas do exercício de dimensionamento. **Não constituem lista de compras, cotação, seleção de modelos ou recomendação para aquisição nesta entrega.**

| Equipamento | Especificação de referência do projeto | Obrigatório para a demonstração AWS? | Função no cenário simulado |
| :--- | :--- | :---: | :--- |
| **Servidor local** | Computador compacto com processador multicore, 32 GB de memória e SSD de 1 TB | Não | Representa o equipamento que poderia executar os serviços e guardar os dados em uma instalação local hipotética. |
| **Switch gerenciável** | Referência acadêmica de 28 interfaces (24 RJ45 e 4 SFP), com capacidade planejada para ao menos 25 conexões simultâneas | Não | Interligaria os 24 pontos planejados e uma conexão adicional do servidor. |
| **Roteador/firewall** | Equipamento de borda com controle de tráfego e suporte a redes separadas | Não | Representa a proteção e a comunicação entre a rede hipotética e outras redes. |
| **Ponto de acesso Wi-Fi** | Referência Wi-Fi 6 com alimentação pela rede | Não | Ofereceria acesso sem fio no cenário desenhado. |
| **Cabeamento e painel de conexão** | Cabeamento Cat6 e painel de 24 portas | Não | Interligaria os 21 computadores planejados e os pontos de Wi-Fi, câmera e telefone. |
| **Rack e proteção elétrica** | Rack de referência de 16U e nobreak senoidal de 1200 VA a 1500 VA | Não | Organizariam e protegeriam os equipamentos representados no projeto. |
| **Estações de trabalho** | 21 computadores: 20 para pesquisadores e 1 para professor/apresentação | Não | Representam os postos de trabalho previstos para o laboratório hipotético. |

O planejamento considera ainda um ponto para câmera IP e outro para telefone. Quantidades, especificações e valores estimados estão documentados no [projeto físico](../lab-redes-turma2-2026-2-repo-iasminbarreto-qa/docs/03-projeto-fisico.md) e na [BOM e orçamento](../lab-redes-turma2-2026-2-repo-iasminbarreto-qa/docs/04-bom-orcamento.md). Esses documentos descrevem uma simulação acadêmica, não uma infraestrutura instalada.

> **Resumo para compras:** não há compra a realizar para esta entrega acadêmica. A lista acima serve somente para ilustrar o cenário local hipotético; a demonstração AWS é independente dessa infraestrutura.

---

## 4. Acesso à demonstração (Test Drive)

O laboratório AWS não possui endereço fixo neste manual. Para agendar uma demonstração, solicite à equipe, por canal seguro e no momento do acesso, o endereço vigente e as credenciais autorizadas. Não compartilhe credenciais e não utilize dados pessoais ou confidenciais na demonstração.

* **Endereço:** fornecido pela equipe por canal seguro no momento da demonstração.
* **E-mail de acesso:** `admin@propec.br`.
* **Senha:** não registrada neste manual; forneça-a somente por um canal seguro aos participantes autorizados.
* **Disponibilidade:** laboratório temporário, sujeito a interrupções; não há garantia de operação contínua ou 24/7.

### Roteiro de avaliação

1. **Consultar registros:** no navegador, pesquise um tema de demonstração relacionado à economia de Sergipe e examine os resultados.
2. **Verificar um registro:** confira título, descrição, autoria, data, licença e arquivos disponíveis; use somente arquivos autorizados.
3. **Conhecer o cadastro:** com uma conta autorizada, acesse a área de novo cadastro e observe os campos de metadados. O fluxo depende do estado e da disponibilidade do laboratório no momento da demonstração.

O acesso ao cadastro requer autenticação. Sem sessão, a página de novo cadastro redireciona para a tela de entrada. As evidências de funcionamento registradas no projeto são da instância AWS observada e não garantem disponibilidade futura nem validam uma instalação local.

---

## 5. Suporte e implantação

* **Responsável pelo projeto acadêmico:** Iasmin Victória Teixeira Barreto
* **Instituição:** Universidade Federal de Sergipe — DCOMP
* **E-mail informado para acesso/contato:** `admin@propec.br`
* **Horário de atendimento:** não definido neste projeto; deve ser confirmado com a equipe responsável.
* **Implantação local:** não prevista. Este trabalho documenta uma simulação de rede local e uma demonstração separada em laboratório AWS.

Para relatar um problema durante uma demonstração, informe o horário, a página acessada e a mensagem exibida. Não envie senhas, tokens, cookies ou dados confidenciais junto ao relato.