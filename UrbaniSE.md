# Manual Executivo — urbaniSE

**Nome comercial:** urbaniSE  
**Solução:** Mapa Territórios — Sistema de Informações Geográficas  
**Empresa fornecedora:** Equipe do projeto de Redes de Computadores — UFS  
**Responsável técnico:** André Conceição da Silva Filho  
**Cliente:** Grupo de Pesquisa Territórios Urbanos — UFS  
**Categoria:** Sistema web de informações geográficas  
**Modelo de implantação:** Instalação local na infraestrutura do cliente

## 1. O que é e para que serve?

O **urbaniSE** é uma solução baseada no TRIP que permite cadastrar, organizar e visualizar pontos geográficos em um mapa digital, utilizando categorias e descrições.

O sistema auxilia o grupo Territórios Urbanos na organização de informações relacionadas à mobilidade urbana, aos espaços públicos e a outros elementos da cidade.

**Principais benefícios:**

- **Organização:** reúne informações geográficas em um único sistema.
- **Compartilhamento:** permite que pesquisadores utilizem contas individuais para consultar e cadastrar informações em um mapa compartilhado.
- **Facilidade de acesso:** funciona diretamente pelo navegador, sem necessidade de instalar programas nos computadores.
- **Controle das informações:** utiliza autenticação e permissões para gerenciar os registros cadastrados.

## 2. Como funciona a implantação local

A instalação do urbaniSE na infraestrutura do cliente segue estas etapas:

1. Instalação dos equipamentos de rede e do cabeamento estruturado.
2. Configuração das VLANs de gerência, servidores e usuários.
3. Instalação do servidor Ubuntu com Docker.
4. Configuração do TRIP e das regras de segurança.
5. Testes de funcionamento e orientação dos usuários.

A infraestrutura foi dimensionada para **10 computadores e 1 servidor local**. Os computadores foram considerados já disponíveis no cenário proposto, mas essa disponibilidade não foi confirmada com o cliente.

## 3. Equipamentos necessários e investimento

| Equipamento | Especificação | Obrigatório? | Finalidade |
|---|---|---|---|
| Servidor | NTC Mini ITX II, Intel i3-10100, 16 GB RAM, SSD NVMe 512 GB | Sim | Executar e armazenar os dados do sistema |
| Roteador | TP-Link Omada ER7206 | Sim | Gerenciar a comunicação e as redes |
| Switch de distribuição | TP-Link Omada SG3428, 24 portas | Sim | Interligar os equipamentos da rede |
| Switch de acesso | TP-Link Omada SG2218, 16 portas | Sim | Conectar os computadores |
| Rack 20U | Rack de piso, 19 polegadas | Sim | Organizar os equipamentos |
| Cabeamento Cat6 | Cabos, patch panel, conectores e acessórios | Sim | Realizar as conexões da rede |
| Nobreak | Ragtech NEP 1200 VA | Recomendado | Proteger contra interrupções de energia |
| Computadores | 10 estações consideradas existentes | Sim | Acesso dos pesquisadores ao sistema |

**Investimento total estimado: R$ 15.542,42.**

O valor inclui os equipamentos, materiais e serviços previstos no orçamento (BOM). Não inclui a aquisição dos 10 computadores, considerados disponíveis na proposta.

## 4. Demonstração na nuvem

O urbaniSE foi implantado na **AWS EC2**, utilizando Ubuntu Server, Docker e Caddy, com acesso por HTTPS.

### Dados de acesso

- **Site:** http://54.83.250.172
- **Usuário:** `aluno1`
- **Senha:** `alunoufs`
- **Protocolo:** HTTPS (porta 443)

### Como utilizar o sistema

1. Acessar o site e realizar o login.
2. Visualizar o mapa e os pontos cadastrados.
3. Explorar as categorias disponíveis.
4. Selecionar um ponto para consultar suas informações.
5. Para cadastrar um ponto, abra o Google Maps, encontre o local desejado e copie o link completo da localização. No urbaniSE, escolha a opção de adicionar um ponto, cole o link no campo de localização, selecione uma categoria, adicione uma descrição e salve.

### Manual de utilização

[📘 Acessar o tutorial interativo do urbaniSE](https://agent-6b18b6abfdc7e88e881--majestic-melba-776dc5.netlify.app/)

## 5. Suporte e implantação

**Responsável técnico:** André Conceição da Silva Filho — Projeto de Redes de Computadores, UFS.

**Utilização:** acesso pelo navegador para consultar, cadastrar e organizar informações geográficas.

**Manutenção:** verificação do servidor, atualizações da aplicação e realização de backups periódicos.

**Segurança:** comunicação protegida por HTTPS, autenticação de usuários e acesso administrativo restrito.

**Prazo estimado de implantação local:** 2 a 3 dias úteis após a disponibilização dos equipamentos, sujeito às condições da infraestrutura.

**Suporte:** equipe responsável pelo projeto durante a demonstração acadêmica.

A aplicação está implantada na AWS para demonstração. A infraestrutura local permanece como proposta de instalação no cliente.