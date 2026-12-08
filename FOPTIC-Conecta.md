# Manual Executivo: FOPTIC Conecta

> **Empresa Fornecedora:** Ariel Santos Souza

> **Categoria do Serviço:** Plataforma de Documentação Colaborativa e Gestão do Conhecimento  

> **Modelo de Implantação:** Instalação Local (na infraestrutura do cliente) realizada pela nossa equipe

- **Tutorial de Uso:** [Clique para ter acesso ao vídeo de tutorial](https://drive.google.com/file/d/18864yMlAW7Twgx7Qd7N2Gao0rZlcK43L/view?usp=sharing)

---

## 1. O que é e para que serve?

O **FOPTIC Conecta** é uma plataforma de documentação colaborativa instalada diretamente na infraestrutura do laboratório, permitindo que os integrantes do Grupo de Estudos e Pesquisas em Formação de Professores e Tecnologias da Informação e Comunicação criem, organizem, editem e compartilhem documentos e conhecimentos de forma centralizada.

**Principais benefícios para a organização:**
* **Organização do Conhecimento:** Permite centralizar documentos, anotações, registros de pesquisas e materiais acadêmicos em um único ambiente.
* **Colaboração entre Integrantes:** Facilita a produção conjunta de documentos e o compartilhamento de informações entre os membros do grupo de pesquisa.
* **Controle e Privacidade:** Os documentos ficam armazenados na infraestrutura local da organização, proporcionando maior controle sobre os dados e o ambiente de utilização.

---

## 2. Como funciona a contratação e implantação local

O **FOPTIC Conecta** será implantado dentro da infraestrutura do laboratório de informática do FOPTIC, permitindo que os integrantes utilizem a plataforma por meio da rede local:

1. **Aquisição dos Equipamentos:** A organização disponibiliza o servidor local e os equipamentos de rede necessários para a implantação do serviço.
2. **Instalação Chave na Mão:** A equipe técnica realiza a instalação do sistema, configuração dos serviços necessários, armazenamento e integração com a rede do laboratório.
3. **Acesso Interno Simplificado:** Após a instalação, os integrantes acessam a plataforma por meio de um navegador web, utilizando os computadores conectados à rede cabeada ou Wi-Fi do laboratório.

---

## 3. Lista de Compras: Equipamentos Necessários (Infraestrutura Local)

Para que nossa equipe realize a implantação e o serviço opere adequadamente, será necessária a seguinte infraestrutura física:

| Equipamento | Especificação Mínima (Para Cotação) | Obrigatório? | Para que serve na solução? |
| :--- | :--- | :---: | :--- |
| **Servidor Local** | Computador ou servidor dedicado, com processador de pelo menos 4 núcleos, 8 GB de RAM e SSD de 120 GB ou superior (configuração sugerida para cotação) | Sim | Equipamento principal onde a plataforma será instalada e os documentos serão armazenados. |
| **Firewall / Roteador** | Equipamento com suporte a gerenciamento de rede, VLANs, DHCP e regras de controle de tráfego | Sim | Controla o acesso à rede, distribui endereços IP e permite a segmentação e proteção da infraestrutura. |
| **Switch de Rede** | Switch gerenciável Gigabit Ethernet de 52 portas (48 Gigabit + 4 SFP, com módulos SFP 1000BASE-T) | Sim | Distribui as conexões cabeadas das 48 estações (47 alunos e 1 docente) e permite a segmentação da rede em diferentes grupos. |
| **Access Point Wi-Fi** | Access Point compatível com redes sem fio e VLANs | Sim | Permite que os integrantes acessem a rede por dispositivos sem fio. |
| **Rack e Patch Panel** | Rack fechado de piso 19" 16U e 3 patch panels Cat6 de 24 portas | Sim | Organiza, acomoda e centraliza os equipamentos e as conexões da infraestrutura. |
| **Cabeamento Estruturado** | Cabos UTP Cat6, conectores RJ-45, patch cords e canaletas | Sim | Interliga os computadores, equipamentos e pontos de rede do laboratório. |
| **Nobreak** | Nobreak de 1,5 kVA, conforme dimensionamento elétrico | Recomendado | Protege os equipamentos contra interrupções elétricas de curta duração e permite desligamento seguro. |

> **Resumo para o Setor de Compras:** Será necessária a disponibilização de um servidor dedicado, switch gerenciável de 52 portas (48 Gigabit + 4 SFP), firewall/roteador, Access Point Wi-Fi, rack de piso 16U, 3 patch panels Cat6 de 24 portas, cabeamento estruturado e nobreak, caso esses equipamentos ainda não estejam disponíveis na infraestrutura da organização.

---

## 4. Acesso à Versão de Demonstração na Nuvem (Test Drive)

Antes da implantação definitiva no laboratório, será disponibilizado um ambiente temporário de demonstração hospedado na nuvem AWS, permitindo testar o funcionamento da plataforma e conhecer suas principais funcionalidades. O acesso será disponibilizado por nós por meio de um link para web ou por meio da implantação em uma instância da AWS, descrita [neste documento](https://github.com/DCOMP-UFS/lab-redes-turma2-2026-2-repo-arielsnts/blob/main/iac/README.md).

Esse ambiente será utilizado exclusivamente para validação e demonstração do serviço. A implantação definitiva do FOPTIC Conecta será realizada localmente, na infraestrutura física do laboratório.

### Roteiro de Avaliação Rápida (3 minutos):

- Antes, verifique o [tutorial em vídeo](https://drive.google.com/file/d/18864yMlAW7Twgx7Qd7N2Gao0rZlcK43L/view?usp=sharing)

- Link para teste de Avaliação: http://54.234.253.105:3000
- email: ariel520@academico.ufs.br
- senha: Ar896422? 

1. **Painel Principal:** Acesse o ambiente pelo endereço disponibilizado e observe a interface inicial da plataforma, conhecendo a organização dos espaços e documentos.
2. **Organização de Documentos:** Explore a criação e organização de páginas, observando como os materiais e registros podem ser estruturados para facilitar o acesso.
3. **Colaboração:** Conheça os recursos de edição e compartilhamento de documentos, verificando como os integrantes podem colaborar na produção e organização do conhecimento.

**Como o ambiente de demonstração será disponibilizado:**

O ambiente de teste será configurado em uma instância EC2 da AWS. Após a criação da instância, será instalado o sistema operacional e configurados os serviços necessários para executar a plataforma. A implantação será realizada utilizando Docker e Docker Compose, conforme o procedimento descrito [neste documento](https://github.com/DCOMP-UFS/lab-redes-turma2-2026-2-repo-arielsnts/blob/main/iac/README.md) do projeto.

Após a instalação e inicialização dos serviços, o acesso à demonstração será realizado por meio do endereço IP público da instância EC2, utilizando um navegador web. Esse ambiente permitirá validar o funcionamento da plataforma antes da implantação local no laboratório.

---

## 5. Suporte e Implantação

* **Empresa Responsável:** Ariel Santos Souza
* **Consultor Técnico:** Ariel Santos Souza
* **Prazo de Instalação Local:** 1 a 2 dias úteis após a disponibilização dos equipamentos e da infraestrutura necessária, sujeito à validação técnica.