# 📘 Manual Executivo: RotaRelevo

> **Responsável técnico:** Christian Will Silva Santos Nunes  
> **Categoria:** Dados e BI | Cartografia de campo  
> **Implantação:** Servidor local na infraestrutura do cliente, com instalação assistida

## 1. O que é e para que serve?

O **RotaRelevo** reúne os trajetos das atividades de campo do Grupo de Estudos Tectônicos da Universidade Federal de Sergipe. Pesquisadores podem importar arquivos de GPS no formato GPX e consultar pelo navegador o mapa do trajeto, a distância, a duração e o perfil de elevação.

O serviço mantém os percursos organizados em um histórico, facilita a revisão das atividades após a saída de campo e ajuda a equipe a comparar a distância e as variações de altitude entre trajetos.

## 2. Como funciona a implantação local

1. **Preparação:** a instituição disponibiliza uma máquina para hospedar o serviço e acesso à rede institucional. O projeto prevê o acesso a partir de dois laboratórios.
2. **Instalação:** a equipe técnica configura a aplicação, o banco de dados geográfico, os serviços de apoio e o acesso seguro pelo navegador.
3. **Entrega:** a equipe valida o acesso a partir dos laboratórios e importa um percurso de teste para conferir o mapa e os indicadores antes de usar dados reais.

## 3. Lista de compras: equipamentos necessários

| Equipamento | Referência inicial para cotação | Prioridade | Finalidade |
| --- | --- | --- | --- |
| Mini PC ou servidor existente | Processador x86-64 de 4 núcleos, 8 GB de RAM, SSD de 256 GB e rede Gigabit | Essencial | Hospedar o serviço e guardar os registros. |
| Ponto de rede cabeada | Ponto Gigabit e cabo Cat5e ou superior; aproveitar a estrutura institucional onde disponível | Essencial | Conectar o servidor e permitir o acesso a partir dos laboratórios. |
| Armazenamento para backup | Destino separado do disco do servidor; pode ser a solução institucional existente | Recomendado | Permitir a recuperação dos registros e dos arquivos importados. |
| Nobreak | Dimensionado conforme o consumo do servidor e a autonomia desejada | Recomendado | Proteger contra desligamentos bruscos. |

As especificações são uma referência para um piloto, não requisitos medidos. Se a instituição já tiver uma máquina e rede compatíveis, a implantação pode começar com a estrutura existente.

## 4. Apresentação e demonstração

**[Acessar a página de apresentação do RotaRelevo](https://fittrackee-em-campo.vercel.app/)**

A página apresenta o projeto, inclui um vídeo curto de treinamento e reúne os materiais da demonstração. Na seção **Demonstração**, você pode baixar o arquivo GPX de exemplo ou abrir a atividade pública para explorar o mapa e o perfil de elevação. O percurso fictício tem **774 m**, dura **8 min 35 s** e chega a **26 m de altitude máxima**.

A consulta da atividade pública dispensa login e funciona enquanto a sessão do AWS Academy Learner Lab estiver ativa. O vídeo e o GPX de exemplo ficam disponíveis na página de apresentação.

## 5. Suporte e implantação

O responsável técnico é **Christian Will Silva Santos Nunes**. A entrega inclui configuração do acesso, validação do primeiro percurso com a equipe e orientação para importar novos arquivos GPX.
