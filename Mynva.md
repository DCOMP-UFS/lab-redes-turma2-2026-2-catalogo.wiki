# 📘 Manual Executivo: Mynva

> **Empresa fornecedora:** [Davi Santos Do Nascimento]  
> **Categoria do serviço:** Biblioteca digital e gestão de acervo de livros eletrônicos  
> **Modelo de implantação:** Instalação local na infraestrutura do cliente, executada pela equipe técnica fornecedora  
> **Público-alvo:** Instituições de ensino, bibliotecas, setores administrativos e organizações que mantenham acervos digitais

---

## 1. O que é e para que serve?

A **Mynva** é uma solução de biblioteca digital que permite reunir livros eletrônicos em um catálogo centralizado, disponibilizado aos usuários autorizados por meio de um navegador de internet. O sistema facilita a localização, a organização e o acesso ao acervo, sem exigir que cada usuário mantenha cópias dispersas dos arquivos em seu computador.

**Principais benefícios para a organização:**

- **Acervo organizado e fácil de localizar:** pesquisa de livros por título, autor e informações de catalogação, com apresentação centralizada dos materiais disponíveis.
- **Acesso simplificado e controlado:** usuários autorizados podem consultar o catálogo e acessar os formatos de leitura e download permitidos pela política da instituição.
- **Autonomia sobre os dados:** a instalação local mantém a biblioteca e as informações de uso sob administração da própria organização, com acesso interno mesmo quando não houver dependência de serviços públicos de nuvem.
- **Operação centralizada:** gestores podem acompanhar o acervo, cadastrar materiais autorizados e administrar usuários e permissões.

O uso da Mynva deverá respeitar os direitos autorais e as condições de licenciamento dos livros disponibilizados.

---

## 2. Como funciona a contratação e implantação local

A **Mynva é instalada no ambiente do cliente**. O fornecimento da infraestrutura física pode ser feito pelo próprio cliente; a instalação, a configuração, os testes e a orientação dos usuários ficam sob responsabilidade da equipe técnica contratada.

1. **Disponibilização da infraestrutura:** o cliente providencia um servidor dedicado ou infraestrutura de virtualização compatível, capacidade de armazenamento, conectividade de rede e proteção elétrica.
2. **Instalação técnica:** a equipe fornecedora configura o sistema operacional, o serviço da biblioteca digital, os controles de acesso, o endereço de acesso e os procedimentos de cópia de segurança.
3. **Integração à rede:** o servidor passa a atender os computadores autorizados do cliente por meio de um endereço web interno, preferencialmente protegido por HTTPS.
4. **Entrega assistida:** são realizados testes de acesso, pesquisa, leitura, permissões e restauração de cópias de segurança, seguidos de treinamento dos responsáveis pelo acervo.

A versão demonstrativa em nuvem é destinada somente à avaliação. **A implantação contratada para produção será executada localmente**, com os dados armazenados e administrados na infraestrutura do cliente.

---

## 3. Lista de compras: equipamentos necessários (infraestrutura local)

### 3.1. Requisitos de hardware para produção

As especificações a seguir representam o **dimensionamento de referência adotado para uma biblioteca de pequeno a médio porte**. O tamanho final da biblioteca, a quantidade de acessos simultâneos e a frequência de importação ou conversão de livros determinarão eventuais ampliações.

| Equipamento | Especificação de referência para cotação | Obrigatório? | Finalidade |
|---|---|:---:|---|
| **Servidor físico ou máquina virtual dedicada** | Processador de 4 núcleos ou superior, **16 GB de RAM**, armazenamento **SSD de aproximadamente 1 TB**, rede Gigabit Ethernet e sistema Linux compatível | Sim | Hospedar a biblioteca, seu catálogo, contas e arquivos de livros |
| **Roteador e infraestrutura de rede** | Rede interna com roteamento e conectividade Gigabit; acesso seguro entre usuários e servidor | Sim (pode ser existente) | Permitir a comunicação das estações com o serviço |
| **Switch Ethernet gerenciável** | Portas Gigabit suficientes para o ambiente e segmentação de rede, quando aplicável | Conforme infraestrutura | Integrar o servidor à rede de dados |
| **Nobreak** | Referência de **1200 VA**, com tensão de saída compatível e potência suficiente para a carga efetiva | Recomendado | Dar tempo para desligamento seguro em falhas de energia |
| **Dispositivo de backup** | Unidade externa ou destino independente com capacidade mínima inicial de **2 TB** | Sim | Guardar cópias de segurança do catálogo, das configurações e dos livros |

**Observação de disponibilidade:** para ambientes que exigem continuidade de serviço, recomenda-se avaliar armazenamento redundante (por exemplo, dois SSDs compatíveis em espelhamento), cópia externa/off-site e política de restauração testada. A configuração comercial apresentada abaixo inclui apenas um SSD no servidor. A redundância deverá ser cotada à parte. RAID não substitui backup.

### 3.2. Investimento em hardware — estimativa para produção

**Data de referência da pesquisa:** 8 de dezembro de 2026. Preços de catálogo e ofertas públicas, sujeitos a alteração, impostos, frete e condições de faturamento.

| Item | Equipamento de referência | Qtd. | Preço unitário | Subtotal | Fornecedor |
|---|---|---:|---:|---:|---|
| 1 | Servidor **Lenovo ThinkSystem ST50 V3**, Xeon 4 núcleos, 16 GB RAM, SSD 960 GB, garantia anunciada de 3 anos | 1 | R$ 11.500,00 | **R$ 11.500,00** | [Trino Tecnologia](https://www.trinotecnologia.com.br/server/torre/lenovo/thinksystem-st50-v3) |
| 2 | Nobreak **APC BZ1200-BR**, 1200 VA / 600 W, entrada bivolt, saída 115 V | 1 | R$ 743,00 | **R$ 743,00** | [Atera Informática](https://www.atera.com.br/loja/APC) |
| 3 | HD externo **Seagate Expansion 2 TB**, USB 3.0, para cópias de segurança | 1 | R$ 1.484,00 | **R$ 1.484,00** | [Kalunga](https://www.kalunga.com.br/prod/hd-externo-expansion-portatil-2tb-usb-3-0-stgx200040-seagate-cx-1-un/230041) |
| | **Total de hardware pesquisado** | | | **R$ 13.727,00** | |
| | Reserva orçamentária sugerida de 15% | | | R$ 2.059,05 | |
| | **Valor para planejamento** | | | **R$ 15.786,05** | |

A reserva de 15% é uma **margem de planejamento**, não um orçamento já contratado. Os preços foram obtidos em ofertas públicas dos fornecedores e não constituem proposta vinculante para aquisição pública.

**Não estão incluídos:** instalação e configuração do serviço, frete, cabeamento e switches eventualmente necessários, ampliação da capacidade de armazenamento, segundo SSD para redundância, sistema independente de backup remoto e custos de operação e manutenção. A tensão e a potência real do nobreak precisam ser verificadas antes da compra.

> **Resumo para o setor de compras:** considerando a rede local já existente, reservar aproximadamente **R$ 15,8 mil** para adquirir um servidor de entrada, um nobreak e uma unidade de backup. Solicitar cotação formal atualizada com faturamento institucional, garantia, compatibilidade elétrica e prazo de entrega.

---

## 4. Acesso à versão de demonstração na nuvem (*Test Drive*)

Antes da contratação e da aquisição do servidor, a organização pode avaliar a **Mynva** no ambiente demonstrativo hospedado na AWS.

- **Link de acesso:** https://54-147-123-195.sslip.io/login?next=%2F
- **Usuário de demonstração:** [Admin]
- **Senha de demonstração:** [Admin123]
- **Tipo de ambiente:** demonstração independente da instalação local de produção

> **Segurança:** não publicar senhas reais ou documentos pessoais no repositório GitHub ou na Wiki. Utilizar apenas livros de demonstração cuja distribuição seja autorizada.

### Roteiro de avaliação rápida (3 minutos)

1. **Acesso à biblioteca:** abrir o link, autenticar-se com a conta de testes e observar o catálogo de livros disponíveis.
2. **Pesquisa e navegação:** pesquisar um título ou autor e abrir a página de informações de um livro para visualizar sua descrição e os formatos existentes.
3. **Leitura e acesso ao acervo:** testar a leitura pelo navegador ou o download, caso a conta tenha permissão. O responsável pelo acervo poderá demonstrar separadamente o cadastramento e a importação de um material autorizado.

A conta de demonstração e as funcionalidades visíveis dependem das permissões configuradas. O ambiente em nuvem não representa a localização definitiva dos dados do cliente.

---

## 5. Suporte e implantação

- **Empresa responsável pela implantação:** [nome da empresa/equipe]
- **Consultor técnico:** [Davi Santos Do Nascimento]
- **Canal de suporte:** [e-mail ou telefone institucional]
- **Prazo estimado para instalação local:** **2 a 3 dias úteis**, após disponibilização dos equipamentos, acesso técnico ao ambiente e definição dos requisitos de rede; não inclui aquisição ou obras de infraestrutura.
- **Escopo da entrega:** serviço configurado, perfis iniciais de usuário, biblioteca de testes, acesso HTTPS, rotina de backup documentada e orientação operacional.
- **Aceite:** validação de acesso, busca, visualização de livros autorizados, controle de permissões, backup e procedimento de restauração.

A instalação e a configuração poderão ser acompanhadas de proposta de suporte contínuo, com responsabilidades, periodicidade de manutenção e condições de atendimento definidas em instrumento próprio.

---

*Manual Executivo — Mynva. Material comercial e informativo. As especificações e estimativas financeiras deverão ser validadas para cada implantação.*
