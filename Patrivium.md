# 📘 Manual Executivo: Patrivium

> **Empresa Fornecedora:** Alberto Campos — Patrivium  
> **Categoria do Serviço:** Serviço Web — Gestão de Acervos Digitais  
> **Modelo de Implantação:** Hospedagem em nuvem AWS, com implantação e configuração realizadas pela equipe técnica.  
> **Cliente de referência:** NIHPEMAT — cenário acadêmico da disciplina Laboratório de Redes, UFS, 2026.2.

---

## 1. O que é e para que serve?

O **Patrivium** é uma solução web de gestão e divulgação de acervos digitais voltada a instituições de ensino, núcleos de pesquisa, bibliotecas, museus e centros de documentação. Seu objetivo é centralizar a organização de documentos, imagens e registros históricos, facilitando sua catalogação, localização e disponibilização ao público.

A solução disponibiliza dois ambientes complementares: uma área administrativa para os profissionais responsáveis pelo acervo e um portal de consulta pública para pesquisadores, estudantes e demais visitantes.

**Principais benefícios para a instituição:**

- **Organização e acesso à informação:** reúne registros e coleções em um ambiente centralizado, facilitando sua pesquisa e recuperação.
- **Preservação e continuidade:** permite organizar registros digitais e adotar procedimentos de cópia de segurança do banco de dados e das mídias, reduzindo o risco de perda de informações.
- **Democratização do conhecimento:** possibilita a consulta remota aos registros disponibilizados ao público, respeitando as permissões de acesso definidas pela instituição.
- **Reaproveitamento da infraestrutura:** utiliza computadores já existentes e dispensa a aquisição de um servidor físico dedicado nas instalações do cliente.

---

## 2. Como funciona a contratação e implantação em nuvem

O Patrivium é hospedado na Amazon Web Services (AWS). A instituição acessa a solução pelo navegador, sem necessidade de instalar o sistema individualmente em cada computador.

1. **Levantamento e planejamento:** identificação do acervo, dos perfis de usuários, das necessidades de acesso e das condições de conectividade da instituição.
2. **Disponibilização da infraestrutura:** contratação dos recursos de hospedagem em nuvem e disponibilização da rede local, aproveitando os equipamentos existentes que atendam aos requisitos do projeto.
3. **Implantação chave na mão:** a equipe técnica configura o ambiente em nuvem, o portal público, a área de catalogação, os controles de acesso e os procedimentos de backup.
4. **Validação e entrega:** verificação das funções de consulta e catalogação, orientação dos usuários responsáveis e entrega da documentação de operação.

A infraestrutura local dos laboratórios CT9 e CT12 foi dimensionada e simulada para o cenário acadêmico do NIHPEMAT. A aplicação foi implantada efetivamente na AWS; a instalação física dos equipamentos de rede nos laboratórios constitui proposta de projeto, não execução de obra.

---

## 3. Lista de Compras: Equipamentos Necessários (Infraestrutura Local e Nuvem)

Para o cenário proposto, considera-se que a instituição já dispõe de 94 estações de trabalho e seus periféricos, sendo 46 no CT9 e 48 no CT12. Não está prevista a aquisição de novos computadores.

| Equipamento ou serviço | Especificação mínima / referência para cotação | Obrigatório? | Para que serve na solução? |
| :--- | :--- | :---: | :--- |
| Hospedagem em nuvem | AWS EC2 t3.medium, 2 vCPUs, 4 GiB de RAM e armazenamento de 30 GB no cenário de demonstração | Sim | Hospeda o portal, a área administrativa e os dados da aplicação. |
| Estações de trabalho | 94 computadores existentes, com navegador atualizado e acesso à rede | Sim (existentes) | Permitem consulta ao acervo e atividades de catalogação. |
| Gateway | 1 TP-Link ER7206 ou equivalente compatível | Sim | Conecta a rede local à internet e organiza seu acesso. |
| Switch central | 1 TP-Link SG3428MP, gerenciável, 24 portas Gigabit PoE+ e 4 portas SFP | Sim | Distribui a conectividade entre os segmentos da rede. |
| Switches de acesso | 2 TP-Link SG3452P, gerenciáveis, 48 portas Gigabit PoE+ e 4 portas SFP cada | Sim | Conectam as estações e demais dispositivos dos laboratórios. |
| Pontos de acesso Wi-Fi | 3 TP-Link EAP610, Wi-Fi 6 | Sim, no projeto proposto | Disponibilizam conectividade sem fio aos usuários. |
| Módulos ópticos | 2 TP-Link SM311LS, monomodo, 1 Gbps | Sim, no projeto proposto | Viabilizam a conexão óptica entre os laboratórios. |
| Cabeamento e acessórios | Cabeamento Cat6, fibra monomodo, patch panels, conectores, distribuidores ópticos e acessórios | Sim | Viabilizam as conexões físicas e sua organização. |
| Racks e nobreaks | 2 racks de 19 polegadas e 24U; 2 nobreaks dimensionados conforme a carga | Sim, no projeto proposto | Acomodam os ativos e protegem a continuidade da rede contra interrupções breves de energia. |
| Serviços de instalação | Instalação, organização e certificação da infraestrutura de rede | Sim, quando necessária a adequação física | Asseguram a implantação e a verificação do cabeamento. |

**Resumo para o setor de compras:** não é necessária a compra de servidor local nem das 94 estações de trabalho. O investimento concentra-se na adequação da conectividade e na hospedagem em nuvem. A aquisição dos equipamentos locais dependerá da infraestrutura já disponível e da validação das condições físicas.

### Referência financeira do cenário NIHPEMAT

| Despesa | Valor estimado |
| :--- | ---: |
| Equipamentos ativos de rede | R$ 15.804,55 |
| Infraestrutura e materiais passivos | R$ 30.976,08 |
| Serviços de instalação | R$ 27.322,00 |
| Aquisição de estações de trabalho | R$ 0,00 |
| **Subtotal parcial do investimento inicial** | **R$ 74.102,63** |
| Hospedagem AWS mensal (730 horas) | US$ 36,56 (aprox. R$ 201,10) |
| Hospedagem AWS anual | R$ 2.413,22 |
| **Subtotal parcial no primeiro ano** | **R$ 76.515,85** |

Valores de referência da documentação orçamentária do projeto, com câmbio hipotético de R$ 5,50/US$. O orçamento permanece parcial: há materiais e serviços com quantidades ou preços pendentes de validação. A estimativa de nuvem não inclui eventuais impostos, tráfego excedente ou serviços adicionais. Não constitui proposta comercial definitiva nem compromisso de preço.

---
## 4. Acesso à Versão de Demonstração na Nuvem (Test Drive)

O ambiente de demonstração acadêmico do Patrivium utiliza uma instância AWS EC2 e disponibiliza dois ambientes de acesso: o portal público, destinado aos visitantes interessados em consultar os registros disponíveis, e a área administrativa (*backend*), destinada aos integrantes e colaboradores do projeto, onde é possível realizar o login e acessar as funcionalidades de gerenciamento e catalogação.

### 4.1. Portal Público (Visitantes)

- **Link de acesso:** https://3.219.127.40/
- **Autenticação:** não é necessário realizar login.
- **Finalidade:** permitir a consulta pública aos registros disponibilizados pelo Patrivium.

### 4.2. Área Administrativa (Integrantes do Projeto)

- **Link de acesso:** https://3.219.127.40/backend/
- **Usuário de teste:** `Demo`
- **Senha:** `1234567`
- **Autenticação:** necessária para acessar as funcionalidades administrativas.
- **Finalidade:** permitir que integrantes e colaboradores do projeto explorem as funcionalidades de gerenciamento, catalogação e administração do sistema.

As credenciais informadas destinam-se exclusivamente à utilização do ambiente de demonstração acadêmico. Não devem ser utilizadas em ambiente de produção ou para operações com dados institucionais reais.

A demonstração depende de a instância acadêmica estar ligada. O endereço público poderá mudar após a reinicialização, caso não haja endereço fixo configurado. O ambiente atual utiliza certificado autoassinado; por isso, recomenda-se a validação do endereço e do certificado junto ao responsável técnico antes do acesso. Para uso institucional em produção, deverá ser configurado um certificado confiável.

### Roteiro de Avaliação Rápida (3 minutos)

1. **Página inicial (0–1 min):** acesse o portal e observe a identidade visual do NIHPEMAT, a apresentação institucional e os atalhos de exploração do acervo.
2. **Consulta ao acervo (1–2 min):** selecione **Explorar o acervo** ou utilize o menu **Acervo** e a pesquisa. Observe as opções disponíveis para localizar registros publicados. Se não houver registros de demonstração cadastrados, apresente a interface de pesquisa sem simular resultados inexistentes.
3. **Coleções e administração (2–3 min):** consulte o menu **Coleções** ou **Galeria**, conforme os registros disponibilizados. Mediante acesso autorizado, apresente a área de catalogação em `/backend/`, explicando como os registros podem ser gerenciados antes de sua publicação.

*Nota: trata-se de um ambiente acadêmico de demonstração. Não há confirmação de reinicialização automática periódica dos dados nem de disponibilidade contínua. Nenhum dado pessoal ou registro restrito deverá ser utilizado para demonstração pública.*

---

## 5. Suporte e Implantação

- **Empresa responsável:** Patrivium — Alberto Campos.
- **Consultor técnico:** Alberto Campos.
- **Prazo de implantação:** a definir após levantamento de requisitos, disponibilidade dos recursos em nuvem, preparação do acervo e validação da conectividade. Não há prazo comercial contratado no cenário acadêmico.
- **Suporte proposto:** orientação de acesso, configuração do ambiente, investigação de falhas, manutenção e acompanhamento das cópias de segurança.
- **Continuidade:** o ambiente atual possui procedimento de backup local diário agendado e geração manual de cópias confirmada. A execução depende de a instância estar ligada no horário programado. A restauração integral, o armazenamento externo de backups e a validação do script revisado em uma nova instância ainda não foram testados ou implementados, conforme a documentação técnica.

**Documentação complementar:** [Repositório do projeto Patrivium](https://github.com/DCOMP-UFS/lab-redes-turma2-2026-2-repo-albertocampos2003), contendo análise de requisitos, projetos lógico e físico, orçamento, scripts de infraestrutura e procedimentos de operação e recuperação.
### Vídeo de demonstração e treinamento

Para facilitar a utilização da solução, foi disponibilizado um vídeo de demonstração e treinamento de usuários do Patrivium.

**Acesso ao vídeo:** [[Patrivium — Demonstração e Treinamento](https://youtu.be/7ZQEkmjczzw)](https://youtu.be/7ZQEkmjczzw)