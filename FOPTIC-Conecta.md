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

<html><head></head><body><h2>4. Acesso à Versão de Demonstração na Nuvem (Test Drive)</h2>
<p>Antes da implantação definitiva no laboratório, disponibilizamos um ambiente temporário de demonstração hospedado na nuvem AWS, para que você teste a plataforma e conheça suas principais funcionalidades. Ele é usado exclusivamente para validação e demonstração: a implantação definitiva do FOPTIC Conecta será feita localmente, na infraestrutura física do laboratório.</p>
<h3>Dados de acesso</h3>

Item | Informação
-- | --
Endereço (nuvem) | http://54.234.253.105:3000
E-mail | ariel520@academico.ufs.br
Senha | Ar896422?


<blockquote>
<p>O ambiente usa apenas dados fictícios. Não insira informações pessoais ou sigilosas.</p>
</blockquote>
<h3>Se o acesso for bloqueado pela rede (ex.: rede da universidade)</h3>
<p>Algumas redes institucionais bloqueiam endereços de IP direto e portas não padrão, e o navegador exibe a mensagem <em>"Application Blocked"</em>. Nesse caso, o ambiente continua funcionando e o acesso é liberado com a extensão <strong>Browsec</strong>, que encaminha o tráfego do navegador por um servidor externo:</p>
<ol>
<li><strong>Instale a extensão</strong> Browsec na loja do seu navegador (Chrome, Edge ou Firefox) e, se pedir, conclua o cadastro básico.</li>
<li><strong>Ative o Browsec:</strong> clique no ícone da extensão na barra do navegador, escolha um país de servidor e ligue a proteção.</li>
<li><strong>Abra o endereço</strong> da demonstração em uma aba nova (ou atualize a página com Ctrl+F5) e entre com o e-mail e a senha acima.</li>
<li><strong>Desative o Browsec</strong> ao terminar, para voltar à navegação normal.</li>
</ol>
<p>Alternativas, se a extensão não estiver disponível: acessar por outra rede (por exemplo, o roteador de internet do celular) ou assistir ao <a href="https://drive.google.com/file/d/18864yMlAW7Twgx7Qd7N2Gao0rZlcK43L/view?usp=sharing">tutorial em vídeo</a>, que mostra o sistema em funcionamento.</p>
<h3>Roteiro de Avaliação Rápida (3 minutos)</h3>
<p>Antes, assista ao <a href="https://drive.google.com/file/d/18864yMlAW7Twgx7Qd7N2Gao0rZlcK43L/view?usp=sharing">tutorial em vídeo</a>.</p>
<ol>
<li><strong>Painel Principal:</strong> ao entrar, observe a lista de <strong>Espaços</strong> e as páginas recentes, que mostram como o conhecimento do grupo está organizado.</li>
<li><strong>Organização de Documentos:</strong> crie uma <strong>Nova página</strong>, escreva um título e um texto (use <code>/</code> para inserir títulos, listas e tabelas) e organize-a dentro de um espaço.</li>
<li><strong>Colaboração:</strong> abra a mesma página em duas janelas para ver a edição em tempo real, deixe um comentário e use <strong>Compartilhar</strong> para gerar um link de leitura.</li>
</ol>
<h3>Como o ambiente de demonstração é disponibilizado</h3>
<p>O ambiente de teste roda em uma instância EC2 da AWS. Depois da criação da instância, instalamos o sistema operacional e configuramos os serviços necessários, usando Docker e Docker Compose, conforme o <a href="https://github.com/DCOMP-UFS/lab-redes-turma2-2026-2-repo-arielsnts/blob/main/iac/README.md">procedimento do projeto</a>. Depois que os serviços iniciam, o acesso é feito pelo endereço IP público da instância, em um navegador web, o que permite validar o funcionamento antes da implantação local.</p>
<hr></body></html>## 4. Acesso à Versão de Demonstração na Nuvem (Test Drive)

Antes da implantação definitiva no laboratório, disponibilizamos um ambiente temporário de demonstração hospedado na nuvem AWS, para que você teste a plataforma e conheça suas principais funcionalidades. Ele é usado exclusivamente para validação e demonstração: a implantação definitiva do FOPTIC Conecta será feita localmente, na infraestrutura física do laboratório.

### Dados de acesso

| Item | Informação |
| :--- | :--- |
| **Endereço (nuvem)** | http://54.234.253.105:3000 |
| **E-mail** | ariel520@academico.ufs.br |
| **Senha** | Ar896422? |

> O ambiente usa apenas dados fictícios. Não insira informações pessoais ou sigilosas.

### Se o acesso for bloqueado pela rede (ex.: rede da universidade)

Algumas redes institucionais bloqueiam endereços de IP direto e portas não padrão, e o navegador exibe a mensagem *"Application Blocked"*. Nesse caso, o ambiente continua funcionando e o acesso é liberado com a extensão **Browsec**, que encaminha o tráfego do navegador por um servidor externo:

1. **Instale a extensão** Browsec na loja do seu navegador (Chrome, Edge ou Firefox) e, se pedir, conclua o cadastro básico.
2. **Ative o Browsec:** clique no ícone da extensão na barra do navegador, escolha um país de servidor e ligue a proteção.
3. **Abra o endereço** da demonstração em uma aba nova (ou atualize a página com Ctrl+F5) e entre com o e-mail e a senha acima.
4. **Desative o Browsec** ao terminar, para voltar à navegação normal.

Alternativas, se a extensão não estiver disponível: acessar por outra rede (por exemplo, o roteador de internet do celular) ou assistir ao [[tutorial em vídeo](https://drive.google.com/file/d/18864yMlAW7Twgx7Qd7N2Gao0rZlcK43L/view?usp=sharing)](https://drive.google.com/file/d/18864yMlAW7Twgx7Qd7N2Gao0rZlcK43L/view?usp=sharing), que mostra o sistema em funcionamento.

### Roteiro de Avaliação Rápida (3 minutos)

Antes, assista ao [[tutorial em vídeo](https://drive.google.com/file/d/18864yMlAW7Twgx7Qd7N2Gao0rZlcK43L/view?usp=sharing)](https://drive.google.com/file/d/18864yMlAW7Twgx7Qd7N2Gao0rZlcK43L/view?usp=sharing).

1. **Painel Principal:** ao entrar, observe a lista de **Espaços** e as páginas recentes, que mostram como o conhecimento do grupo está organizado.
2. **Organização de Documentos:** crie uma **Nova página**, escreva um título e um texto (use `/` para inserir títulos, listas e tabelas) e organize-a dentro de um espaço.
3. **Colaboração:** abra a mesma página em duas janelas para ver a edição em tempo real, deixe um comentário e use **Compartilhar** para gerar um link de leitura.

### Como o ambiente de demonstração é disponibilizado

O ambiente de teste roda em uma instância EC2 da AWS. Depois da criação da instância, instalamos o sistema operacional e configuramos os serviços necessários, usando Docker e Docker Compose, conforme o [[procedimento do projeto](https://github.com/DCOMP-UFS/lab-redes-turma2-2026-2-repo-arielsnts/blob/main/iac/README.md)](https://github.com/DCOMP-UFS/lab-redes-turma2-2026-2-repo-arielsnts/blob/main/iac/README.md). Depois que os serviços iniciam, o acesso é feito pelo endereço IP público da instância, em um navegador web, o que permite validar o funcionamento antes da implantação local.

---
## 5. Suporte e Implantação

* **Empresa Responsável:** Ariel Santos Souza
* **Consultor Técnico:** Ariel Santos Souza
* **Prazo de Instalação Local:** 1 a 2 dias úteis após a disponibilização dos equipamentos e da infraestrutura necessária, sujeito à validação técnica.