# Manual Executivo: Anotiva -- Plataforma de Documentação Colaborativa do LCMEP

> **Empresa Fornecedora:** Nycolly Souza Sena\
> **Instituição:** Universidade Federal de Sergipe (UFS)\
> **Cliente:** Laboratório de Controle Motor e Equilíbrio Postural
> (LCMEP)\
> **Categoria do Serviço:** Documentação e Organização Colaborativa de
> Informações\
> **Modelo de Implantação:** Serviço hospedado em nuvem, utilizando
> Amazon Web Services (AWS) e Docker.

------------------------------------------------------------------------

## 1. O que é e para que serve?

O **Memos** é uma plataforma de documentação colaborativa que permite
registrar, organizar e consultar informações por meio de uma interface
web.

A solução foi disponibilizada para o Laboratório de Controle Motor e
Equilíbrio Postural (LCMEP), com o objetivo de facilitar a organização
de informações relacionadas às suas atividades acadêmicas, científicas e
administrativas.

**Principais benefícios para o laboratório:**

-   **Centralização das informações:** permite reunir anotações,
    registros de reuniões, informações sobre pesquisas e atividades do
    laboratório em um único ambiente.
-   **Organização e consulta:** facilita o armazenamento e a recuperação
    de informações importantes.
-   **Acesso simplificado:** permite utilizar a plataforma por meio de
    um navegador web.
-   **Autonomia:** oferece ao laboratório um ambiente próprio de
    documentação, com possibilidade de administração dos usuários e dos
    registros.

## 2. Como funciona a implantação

O Memos foi implantado em uma instância virtual Amazon EC2, utilizando o
sistema operacional Ubuntu Server e a tecnologia Docker.

A aplicação funciona dentro de um contêiner, utilizando SQLite para
armazenamento dos dados.

O acesso é realizado por meio do endereço IPv4 público da instância e da
porta disponibilizada para a aplicação.

A implantação contempla:

1.  Criação e configuração de uma instância EC2 na AWS.
2.  Instalação e configuração do Docker.
3.  Implantação da aplicação utilizando Docker Compose.
4.  Configuração das regras de segurança para permitir o acesso.
5.  Disponibilização do serviço para utilização pelo navegador.

## 3. Recursos necessários para implantação

Para reproduzir o ambiente de demonstração, são necessários os seguintes
recursos:

  Recurso               Especificação
  --------------------- -----------------------------------------------
  Conta na nuvem        Conta na Amazon Web Services (AWS)
  Servidor virtual      Amazon EC2
  Sistema operacional   Ubuntu Server
  Armazenamento         Disco de 8 GiB como referência da implantação
  Containerização       Docker e Docker Compose
  Aplicação             Memos (`neosmemo/memos:stable`)
  Banco de dados        SQLite
  Porta de acesso       TCP 5230

**Resumo para implantação:** é necessário possuir uma conta AWS, criar
uma instância EC2 com Ubuntu Server e utilizar o arquivo
`docker-compose.yml`, disponibilizado no repositório GitHub do projeto,
para executar a aplicação.

## 4. Acesso à versão de demonstração na nuvem (Test Drive)

O ambiente implantado pode ser acessado pelo navegador:

-   **Link de acesso:** http://IP_PUBLICO_DA_INSTANCIA:5230

O endereço utiliza o IPv4 público da instância EC2. Caso esse endereço
seja alterado pela AWS, será necessário atualizar o link.

As credenciais de acesso devem ser fornecidas separadamente aos
responsáveis autorizados.

### 4.1. Como reproduzir o ambiente de teste na AWS

Pessoas interessadas em testar o Memos em uma infraestrutura própria
podem seguir as etapas abaixo:

**1. Criar uma instância EC2**

-   Acessar o console da AWS.
-   Criar uma nova instância Amazon EC2.
-   Selecionar o sistema operacional Ubuntu Server.
-   Configurar uma instância com recursos compatíveis com a aplicação.
-   Configurar o armazenamento e criar ou selecionar um Security Group.

**2. Configurar o grupo de segurança (Security Group)**

Adicionar as seguintes regras de entrada:

  ----------------------------------------------------------------------------
  Tipo               Protocolo   Porta   Origem
  ------------------ ----------- ------- -------------------------------------
  SSH                TCP         22      Meu IP

  TCP personalizado  TCP         5230    IP do usuário que realizará o teste
  ----------------------------------------------------------------------------

Caso seja necessário permitir o acesso público à demonstração, a origem
da porta 5230 poderá ser configurada temporariamente como `0.0.0.0/0`.
Essa configuração permite acesso de qualquer endereço IPv4 e deve ser
utilizada somente quando necessária.

As portas 80 e 443 não são necessárias para o acesso direto à aplicação
nesta configuração.

**3. Acessar a instância e instalar o Docker**

Conectar-se à instância por SSH e executar:

    sudo apt update
    sudo apt install -y docker.io docker-compose-v2 git
    sudo systemctl enable --now docker

**4. Obter os arquivos do projeto**

Clonar o repositório GitHub do projeto:

    git clone [LINK_DO_REPOSITORIO]

Entrar na pasta `iac`, onde está localizado o arquivo Docker Compose:

    cd [NOME_DO_REPOSITORIO]/iac

**5. Executar a aplicação**

Iniciar a aplicação utilizando o arquivo disponibilizado:

    sudo docker compose up -d

Verificar se o contêiner está em execução:

    sudo docker compose ps

**6. Acessar o Memos**

Após a inicialização, acessar pelo navegador:

    http://IP_PUBLICO_DA_INSTANCIA:5230

Substituir `IP_PUBLICO_DA_INSTANCIA` pelo IPv4 público apresentado no
console da AWS.

Com isso, a aplicação estará disponível para utilização.

> **Observação:** a instância EC2 gera custos conforme os recursos e o
> período de utilização. Após finalizar os testes, recomenda-se
> interromper ou encerrar a instância, conforme a necessidade.

## 5. Suporte e implantação

-   **Empresa Responsável:** Nycolly Souza Sena 
-   **Consultor Técnico:** Nycolly Souza Sena 
-   **Prazo de Instalação Local:** 1 a 2 dias úteis após a entrega dos
    equipamentos na empresa

A documentação técnica, os arquivos de implantação e as instruções
complementares estão disponíveis no repositório GitHub do projeto.

------------------------------------------------------------------------

**Projeto desenvolvido para a disciplina de Laboratório de Redes --
Universidade Federal de Sergipe.**