# Manual da Solução — eLabFTW

## 1. Apresentação

O eLabFTW é uma plataforma web de código aberto desenvolvida para o gerenciamento de atividades laboratoriais, permitindo organizar experimentos, protocolos, amostras e arquivos em um ambiente centralizado.

A solução foi implantada para atender ao Grupo de Pesquisa em Imunologia e Imunogenética da Universidade Federal de Sergipe (UFS), com o objetivo de melhorar a organização, a rastreabilidade e o gerenciamento das atividades científicas.

## 2. Acesso à solução

A plataforma está hospedada em uma instância Amazon EC2, utilizando Ubuntu Server 24.04 LTS e Docker para execução dos serviços.

O acesso é realizado por meio de um navegador web, mediante autenticação individual.

**Serviço eLabFTW:** https://44.213.45.250

**Email:** visitante@email.com

**Senha:** visitante123

## 3. Funcionalidades

A plataforma disponibiliza os seguintes recursos:

- Cadastro e gerenciamento de experimentos;
- Organização de protocolos laboratoriais;
- Cadastro e rastreabilidade de amostras;
- Armazenamento de documentos e anexos;
- Gerenciamento de usuários e permissões;
- Histórico de registros e alterações;
- [`Entenda melhor`](https://guia-elabftw.netlify.app/).

## 4. Infraestrutura utilizada

| Recurso | Tecnologia |
|---|---|
| Hospedagem | Amazon EC2 |
| Sistema operacional | Ubuntu Server 24.04 LTS |
| Contêineres | Docker e Docker Compose |
| Aplicação | eLabFTW |
| Servidor web | Nginx |
| Banco de dados | MySQL 8.4 |
| Armazenamento | Amazon EBS |
| Segurança | HTTPS e autenticação 2FA |
| Gerenciamento | SSH |

## 5. Segurança e backup

A solução prevê autenticação individual, segundo fator de autenticação (2FA), isolamento do banco de dados e comunicação protegida por HTTPS.

Também está previsto backup diário do banco de dados, com retenção de sete dias, além de snapshots semanais do volume EBS.

Por envolver atividades de pesquisa que podem conter dados sensíveis, recomenda-se utilizar informações pseudonimizadas e observar as diretrizes da LGPD.

## 6. Considerações sobre a disponibilidade

A hospedagem na AWS tem como finalidade a implantação e validação da solução em ambiente de prova de conceito.

A disponibilidade do serviço depende do funcionamento da instância EC2 e da manutenção de seu endereço IP público.

Para utilização em produção, recomenda-se validar segurança, desempenho, backup externo, monitoramento e disponibilidade da infraestrutura.

**Projeto de Redes — 2026.2**

**Manual da Solução — eLabFTW.**