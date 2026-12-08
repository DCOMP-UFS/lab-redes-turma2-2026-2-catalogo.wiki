# 📘 Manual Executivo: Mnevora

> **Empresa Fornecedora:** Maciele Ramos Teixeira — responsável pelo projeto acadêmico  
> **Categoria do Serviço:** Compartilhamento de Arquivos  
> **Modelo de Implantação:** Instalação local na infraestrutura do cliente, com demonstração na AWS EC2.

---

## 1. O que é e para que serve?

A **Mnevora** é uma solução de gestão de acervos digitais destinada ao **Grupo de Pesquisa Sociedade e Cultura, vinculado ao Centro de Educação e Ciências Humanas (CECH) da Universidade Federal de Sergipe (UFS)**.

A plataforma permite centralizar, organizar e disponibilizar publicações científicas e culturais, facilitando o acesso a materiais de pesquisa que, muitas vezes, encontram-se dispersos em diferentes computadores e pastas.

O acervo digital é organizado de acordo com as três linhas de pesquisa do grupo:

- Cultura e Ambiente;
- Práticas Festivas Tradicionais e Contemporâneas;
- Turismo, Sustentabilidade e Política Cultural.

Por meio de uma interface acessível pelo navegador, pesquisadores e estudantes podem localizar publicações, explorar categorias temáticas e realizar a leitura de documentos diretamente na plataforma.

**Principais benefícios:**

- **Centralização do conhecimento:** reúne as publicações em um único ambiente, facilitando a organização e a consulta ao acervo.
- **Facilidade de acesso:** permite pesquisar e ler documentos sem a necessidade de instalar aplicativos adicionais.
- **Organização temática:** possibilita a classificação das publicações conforme as linhas de pesquisa e os interesses do grupo.
- **Controle de acesso:** permite gerenciar usuários e permissões, diferenciando as atividades administrativas das atividades de consulta.
- **Autonomia e privacidade:** a implantação local permite que a instituição mantenha o controle sobre seus dados e sua infraestrutura.

---


## 2. Como funciona a contratação e implantação local

A **Mnevora** foi projetada para funcionar diretamente na infraestrutura do Grupo de Pesquisa Sociedade e Cultura, permitindo que a instituição mantenha o controle sobre seu acervo digital, seus usuários e seus dados, sem depender de serviços externos de hospedagem:

1. **Aquisição dos Equipamentos:** a instituição deverá adquirir ou disponibilizar o servidor local, os equipamentos de rede e os materiais previstos no projeto de infraestrutura dos laboratórios CT-09 e CT-12, conforme as especificações e o orçamento apresentados na seção seguinte.

2. **Instalação Chave na Mão:** nossa equipe será responsável pela instalação e configuração da Mnevora, integração à rede institucional, organização inicial do acervo, criação das contas de acesso e configuração dos mecanismos de segurança e backup. Também será disponibilizado material de treinamento para orientar gestores e pesquisadores na utilização da plataforma.

3. **Acesso Interno Simplificado:** após a implantação, os usuários autorizados poderão acessar a Mnevora diretamente pelo navegador dos computadores conectados à rede institucional, sem a necessidade de instalar aplicativos adicionais ou contratar serviços de hospedagem em nuvem.

A solução não prevê mensalidades de licenciamento, sendo os investimentos destinados à aquisição dos equipamentos, à implantação e à manutenção da infraestrutura local.

---


## 3. Lista de Compras: Equipamentos Necessários (Infraestrutura Local)

| Equipamento | Especificação mínima (para cotação) | Obrigatório? | Para que serve na solução? |
| --- | --- | :---: | --- |
| **Servidor local** | 2 vCPU, 4 GB de RAM e 500 GB a 1 TB de armazenamento inicial | Sim | Hospedar a plataforma e o acervo. |
| **Roteador/firewall e núcleo da rede** | Infraestrutura institucional existente | Sim | Interligar e proteger a rede. |
| **Switches** | 2 TP-Link SG3452P de 48 portas PoE+ e 2 TL-SG3210 de 8 portas para expansão (a validar) | Sim, no projeto | Conectar os equipamentos. |
| **Pontos de acesso Wi-Fi** | 2 TP-Link EAP650, Wi-Fi 6 | Sim, no projeto | Oferecer acesso sem fio. |
| **Racks e cabeamento** | 2 racks de parede 24U, cabeamento Cat6 e acessórios | Sim, no projeto | Organizar e distribuir as conexões. |
| **Nobreaks** | 3 unidades de 1.500 VA, capacidade a validar | Recomendado | Proteger os equipamentos críticos. |
| **NAS para backup** | 2 baias e 2 discos de 2 TB | Recomendado | Armazenar cópias de segurança. |
| **Estações e impressoras** | 94 computadores completos e 2 impressoras de rede | Conforme disponibilidade | Atender aos usuários dos laboratórios. |

> **Resumo para o Setor de Compras:** o orçamento acadêmico reúne **31 itens, totalizando R$ 456.372,42**, sendo **R$ 86.957,48** em infraestrutura e serviços de implantação e **R$ 369.414,94** em estações de trabalho e periféricos. O investimento poderá ser reduzido à primeira parcela caso os computadores e as impressoras existentes sejam compatíveis. Os valores são estimativos, fundamentados em atas de registro de preços, contratações públicas e referências comerciais.

---

## 4. Acesso à Versão de Demonstração na Nuvem (Test Drive)

- **Link de Acesso (Nuvem):** [mnevora.duckdns.org](https://mnevora.duckdns.org) IP: 52.201.203.127
- **Usuário:** `visitante`
- **Senha:** `visitante123`

### Roteiro de Avaliação Rápida (3 minutos)

1. **Acessar o acervo:** entre com a conta de demonstração.
2. **Explorar as categorias:** navegue pelas linhas de pesquisa e utilize a barra de pesquisa para localizar uma publicação.
3. **Consultar um documento:** abra uma publicação e navegue pelas páginas no leitor integrado.

**Vídeo tutorial:** [Mnevora | Demonstração e treinamento de usuários](https://youtu.be/CO9bZHBRksk)

*Nota: o acesso depende da disponibilidade do ambiente de demonstração na AWS.*

---

## 5. Suporte e Implantação

- **Empresa Responsável:** Maciele Ramos Teixeira.
- **Consultor Técnico:** Maciele Ramos.
- **Prazo de Instalação Local:** a definir após avaliação da infraestrutura e disponibilização dos equipamentos.