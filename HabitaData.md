
# 📘 Manual Executivo: HabitaData

> **Empresa Fornecedora:** Thayla Almeida Figueiredo  
> **Categoria do Serviço:** Análise e visualização de dados habitacionais e urbanos  
> **Modelo de Implantação:** Instalação local na infraestrutura do cliente, realizada pela equipe responsável, com ambiente de demonstração na nuvem.

---

## 1. O que é e para que serve?

O **HabitaData** é uma solução de análise e visualização de dados destinada ao Núcleo de Pesquisa de Habitação e Ensino de Arquitetura da Universidade Federal de Sergipe (UFS).

Desenvolvida a partir da personalização do software livre Chartbrew, a plataforma permite conectar fontes de dados, organizar conjuntos de informações e criar gráficos e painéis interativos. Dessa forma, facilita a interpretação de resultados de pesquisas habitacionais e urbanas.

**Principais benefícios para a instituição:**

- **Organização das informações:** centraliza a visualização de dados provenientes de diferentes fontes de pesquisa.
- **Acompanhamento de indicadores:** facilita a comparação entre municípios, condições de moradia e características socioeconômicas.
- **Apoio à tomada de decisão:** permite elaborar painéis para reuniões, relatórios e acompanhamento de pesquisas.
- **Visualização interativa:** possibilita explorar gráficos e indicadores por meio de painéis acessíveis pelo navegador.
- **Controle local:** na implantação definitiva, a instituição administra o ambiente de hospedagem, as permissões e os dados de pesquisa.

---

## 2. Como funciona a contratação e implantação local

O HabitaData será instalado na infraestrutura física do cliente. O ambiente de demonstração em nuvem permite avaliar as funcionalidades antes da implantação definitiva.

**Etapas da implantação:**

1. **Levantamento da infraestrutura:** avaliação dos computadores, servidor, equipamentos de rede, cabeamento e condições elétricas disponíveis no laboratório.
2. **Aquisição dos materiais:** compra dos equipamentos e materiais que não puderem ser reaproveitados.
3. **Instalação da infraestrutura:** montagem do rack, organização dos equipamentos, instalação do cabeamento e configuração dos pontos de rede.
4. **Instalação do sistema:** configuração do servidor, banco de dados, aplicação e serviços necessários ao funcionamento do HabitaData.
5. **Configuração de acesso:** criação dos usuários, definição das permissões e configuração do acesso pela rede institucional.
6. **Testes e entrega:** verificação da conectividade, funcionamento da aplicação, acesso aos painéis e execução das rotinas de backup.

Após a implantação, pesquisadores e gestores poderão acessar a plataforma pelo navegador dos computadores autorizados na rede institucional.

---

## 3. Lista de Compras: Equipamentos Necessários (Infraestrutura Local)

As especificações abaixo consideram o laboratório CT-12, com capacidade para 47 estações de trabalho e um ponto de acesso sem fio.

Para manter o investimento abaixo de R$ 50.000,00, o orçamento considera o reaproveitamento dos computadores existentes, dos equipamentos centrais da rede institucional e de um servidor compatível disponibilizado pela UFS.

### 3.1. Equipamentos e materiais

| Equipamento | Especificação de referência | Quantidade | Obrigatório? | Finalidade |
|---|---|---:|---|---|
| Servidor local | Servidor institucional compatível com a aplicação, banco de dados e serviços necessários | 1 | Sim | Hospedar a aplicação e os dados localmente. |
| Estações de trabalho | Computadores existentes, com navegador atualizado e acesso à rede Gigabit | 47 | Sim | Acessar os painéis e realizar atividades de pesquisa. |
| Switches de acesso | TP-Link SG3428 e SG2428P, 24 portas Gigabit cada, com uplinks SFP e PoE+ em um dos equipamentos | 2 | Sim | Conectar as estações e o ponto de acesso. |
| Switches de Core e Distribuição | Equipamentos institucionais gerenciáveis de camada 3 | 2 | Reaproveitamento | Interligar os segmentos da rede. |
| Gateway/Firewall | Equipamento institucional compatível | 1 | Reaproveitamento | Controlar a comunicação entre redes e o acesso externo. |
| Access Point | TP-Link EAP610, Wi-Fi 6 | 1 | Sim | Disponibilizar conectividade sem fio. |
| Rack de acesso | Rack de piso 19 polegadas, 16U, com acessórios | 1 | Sim | Organizar os equipamentos de rede. |
| Cabeamento estruturado | Cabeamento Cat6, patch panels, keystones e patch cords | 48 pontos | Sim | Conectar as estações à rede. |
| NoBreak | Intelbras DNB 1,5 kVA RT ou equivalente | 1 | Sim | Proteger os equipamentos contra interrupções de energia. |
| Armazenamento de backup | Armazenamento externo dedicado, conforme disponibilidade institucional | 1 | Sim | Manter cópias de segurança dos dados e configurações. |

### 3.2. Resumo do investimento

O orçamento abaixo considera a infraestrutura de acesso, os materiais de cabeamento, os equipamentos previstos e os serviços de instalação e configuração descritos no BOM do projeto.

| Categoria | Valor estimado (R$) |
|---|---:|
| Switches de acesso, access point e componentes ópticos | 8.904,70 |
| Rack de acesso e acessórios | 3.127,10 |
| Cabeamento, conectores, eletrocalhas e materiais | 12.701,29 |
| Instalação, configuração e certificação | 9.010,00 |
| **Subtotal estimado** | **44.286,35** |
| Reserva financeira de 5% | 2.214,32 |
| **Investimento total estimado** | **46.500,67** |

> **Atenção:** o orçamento é uma estimativa preliminar, não uma proposta comercial vinculante. Os valores dependem de cotação atualizada, vistoria técnica e confirmação da infraestrutura já disponível na UFS.

### 3.3. Condições para manter o orçamento

O limite de R$ 50.000,00 é viável somente considerando o reaproveitamento de recursos institucionais.

**Itens considerados como reaproveitamento:**

- Os 47 computadores já disponíveis no laboratório.
- Os equipamentos de Core e Distribuição da rede institucional.
- O gateway/firewall institucional.
- Um servidor local compatível com a aplicação e com o banco de dados.
- A infraestrutura elétrica e o armazenamento de backup, caso já estejam disponíveis e adequados.

**Itens que precisam ser adquiridos ou disponibilizados conforme o levantamento:**

- Dois switches de acesso.
- Um access point.
- Rack de acesso e acessórios.
- Cabeamento estruturado e materiais de instalação.
- Componentes de conexão e proteção elétrica.
- Serviços de instalação, configuração e certificação.

Caso seja necessário adquirir um novo servidor, computadores, ativos centrais ou realizar adequações elétricas extensas, será preciso elaborar um orçamento complementar. Esses itens não estão contemplados no limite financeiro apresentado.

---

## 4. Acesso à Versão de Demonstração na Nuvem (Test Drive)

Antes da implantação local, é possível conhecer a solução pelo ambiente demonstrativo hospedado na AWS Academy.

**Informações de acesso:**

| Campo | Informação |
|---|---|
| Link de acesso | https://chartbrew-ufs.duckdns.org |
| Usuário | Credencial demonstrativa fornecida separadamente |
| Senha | Credencial demonstrativa fornecida separadamente |
| Permissão | Visualização dos painéis |

As credenciais devem ser encaminhadas por canal privado, evitando sua publicação em documentos ou repositórios públicos.

### 4.1. Roteiro de avaliação rápida (3 minutos)

1. **Painel principal (1 minuto):** abra o endereço pelo navegador, entre com a conta demonstrativa e acesse o painel disponível. Observe os indicadores e a organização das informações.
2. **Simulação prática (1 minuto):** explore os gráficos de habitações por município e compare os valores apresentados. Passe o cursor sobre os elementos para consultar os dados disponíveis.
3. **Visualização dos indicadores (1 minuto):** examine os gráficos relacionados à situação das moradias e às condições habitacionais. Observe como a plataforma facilita a interpretação e apresentação dos resultados.

> **Nota:** o ambiente demonstrativo utiliza dados fictícios, disponibilizados por uma fonte JSON via HTTPS. Os dados não representam estatísticas oficiais. A disponibilidade depende da instância da AWS Academy estar em execução. Não há rotina de reinicialização automática confirmada. Caso o navegador apresente um alerta de segurança, não prossiga com o login.

### 4.2. Vídeos de treinamento rápido

| Vídeo | Conteúdo | Link |
|---|---|---|
| 01 | Acesso à plataforma e navegação no dashboard | [Assistir ao vídeo](https://youtu.be/Z_r-COKtZl0) |
| 02 | Conexão com fonte de dados e criação de dataset | [Assistir ao vídeo](https://youtu.be/CC5xtBur7kc) |
| 03 | Criação de gráficos e organização do dashboard | [Assistir ao vídeo](https://youtu.be/AGxbIH6Z5RA) |

Para reproduzir as etapas de configuração dos vídeos 02 e 03, é necessário utilizar uma conta com permissões adequadas para configurar fontes de dados ou editar painéis. A conta demonstrativa é destinada à visualização.

---

## 5. Suporte e Implantação

| Responsabilidade | Informação |
|---|---|
| Empresa responsável | Thayla Almeida Figueiredo |
| Consultoria técnica | Thayla Almeida Figueiredo |
| Prazo estimado de instalação local | 2 a 3 dias úteis |
| Condição para início | Servidor e infraestrutura de rede disponibilizados e preparados |

O prazo de 2 a 3 dias úteis corresponde à instalação e configuração da aplicação, após a disponibilização do servidor e da rede já instalada e certificada.

O prazo para implantação física completa será definido após vistoria técnica, confirmação dos materiais necessários e disponibilidade da infraestrutura institucional.

**O suporte técnico contempla:**

- Instalação e configuração da aplicação.
- Configuração do banco de dados e dos serviços necessários.
- Orientação para criação e gerenciamento de usuários.
- Configuração das permissões de acesso.
- Orientação para conexão de fontes de dados.
- Testes de funcionamento e validação da instalação.
- Orientações básicas sobre backup e manutenção.

---

## 6. Considerações finais

O HabitaData oferece ao Núcleo de Pesquisa de Habitação e Ensino de Arquitetura da UFS uma ferramenta para organizar, visualizar e explorar informações de pesquisas habitacionais e urbanas.

A proposta de implantação local permite que a instituição mantenha o controle sobre a hospedagem e os dados utilizados na plataforma.

O investimento estimado de **R$ 46.500,67** depende do reaproveitamento dos computadores, dos equipamentos centrais da rede e de um servidor institucional compatível. A aquisição de novos equipamentos além do escopo previsto poderá exigir revisão do orçamento.

A implantação definitiva deverá ser precedida por vistoria técnica e validação dos requisitos de infraestrutura, segurança, armazenamento e disponibilidade dos serviços institucionais.
