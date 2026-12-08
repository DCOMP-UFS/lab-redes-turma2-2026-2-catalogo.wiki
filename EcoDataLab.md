# Manual Executivo: EcoDataLab Studio

> **Empresa Fornecedora:** João Lucas Machado da Silva
> **Categoria do Serviço:** Dados e BI
> **Modelo de Implantação:** Instalação Local (na infraestrutura física do laboratório) realizada pela nossa equipe

---

## 1. O que é e para que serve?

O **EcoDataLab Studio** é uma plataforma computacional instalada diretamente na rede interna do seu laboratório para ajudar coordenadores e pesquisadores a **processar grandes bases de dados socioeconômicos, executar modelos estatísticos e compartilhar estudos interativos** com total privacidade, velocidade máxima e zero dependência de internet externa.

Em vez de cada pesquisador enfrentar lentidão ou travamentos ao abrir planilhas gigantes e bases públicas no próprio computador, todo o processamento pesado acontece em um servidor central dedicado dentro da própria sala, acessado diretamente pelo navegador de qualquer estação de trabalho.

**Principais benefícios para o grupo de pesquisa:**

* **Soberania e Privacidade dos Dados:** Todas as bases de microdados, códigos de pesquisa e resultados ficam armazenados fisicamente dentro do próprio laboratório, garantindo sigilo absoluto e funcionamento contínuo mesmo sem conexão com a internet.
* **Alto Desempenho sem Trocar os Computadores das Bancadas:** Pesquisadores utilizam o navegador web das estações comuns ou notebooks para rodar análises complexas, aproveitando toda a memória e poder de cálculo do servidor central.
* **Ambiente Padronizado e Colaborativo:** Todos os integrantes do grupo trabalham na mesma plataforma, sem perder tempo configurando programas diferentes em cada máquina, facilitando a revisão de estudos e a reprodutibilidade científica.

---

## 2. Como funciona a contratação e implantação local

Diferente de plataformas em nuvem que cobram mensalidades por usuário e limitam o volume de dados armazenados, o **EcoDataLab Studio** é implantado **dentro do seu laboratório**, oferecendo controle total à coordenação:

1. **Aquisição dos Equipamentos:** O laboratório providencia o servidor local e os equipamentos de rede listados na tabela de compras abaixo.
2. **Instalação Chave na Mão:** Nossa equipe técnica realiza toda a montagem física, instalação do sistema, configuração de segurança interna, proteção contra quedas de energia e organização das pastas compartilhadas do grupo.
3. **Acesso Interno Simplificado:** Após a entrega, pesquisadores e alunos acessam o ambiente imediatamente pelo navegador web de qualquer computador conectado à rede cabeada ou Wi-Fi do laboratório.

---

## 3. Lista de Compras: Equipamentos Necessários (Infraestrutura Local)

Para que nossa equipe instale o sistema e ele atenda simultaneamente até 48 pesquisadores sem lentidão, o laboratório precisará disponibilizar a seguinte estrutura física local:

| Equipamento | Especificação Mínima (Para Cotação) | Obrigatório? | Para que serve na solução? |
| :--- | :--- | :---: | :--- |
| **Servidor Local de Processamento** | Servidor de rack (2U) com 2 processadores de alto desempenho, 128GB de memória RAM e armazenamento rápido espelhado | Sim | **Equipamento principal** onde o sistema será instalado, realizando os cálculos estatísticos e guardando as bases de dados com segurança. |
| **Distribuidores de Rede (Switches)** | Equipamento principal de alta velocidade + distribuidor de 48 portas Gigabit com suporte a antenas sem fio | Sim | Conecta todos os computadores das bancadas ao servidor central com velocidade máxima e sem engasgos. |
| **Roteador / Proteção de Borda** | Roteador corporativo dedicado com controle de acesso | Sim | Protege a rede interna do laboratório contra acessos não autorizados e gerencia a saída para a internet. |
| **Antena Wi-Fi Corporativa** | Ponto de acesso sem fio de teto de alta densidade | Opcional | Permite que pesquisadores conectem notebooks pessoais ao sistema a partir de qualquer ponto da sala. |
| **Nobreak Profissional** | Nobreak senoidal online de 3kVA com autonomia mínima de 30 minutos | Recomendado | Protege o servidor contra quedas ou oscilações de energia, evitando perda de pesquisas em andamento. |

> **Resumo para o Setor de Compras:** Caso o laboratório já possua cabeamento e rede local operando, o investimento principal concentra-se na aquisição do **Servidor Local de Processamento** e do **Nobreak Profissional** para garantir estabilidade e velocidade às análises do grupo.

---

## 4. Acesso à Versão de Demonstração na Nuvem (Test Drive)

Antes de adquirir os equipamentos ou agendar a instalação local, a coordenação pode testar todas as funcionalidades da plataforma através do nosso ambiente de demonstração hospedado na nuvem:

* **Link de Acesso (Nuvem):** [http://100.49.212.0:8888](http://100.49.212.0:8888)
* **Chave / Token de Acesso:** jupyterlab

### Roteiro de Avaliação Rápida (3 minutos):

1. **Painel Inicial de Arquivos:** Ao entrar com a chave de acesso, observe no menu lateral esquerdo a organização das pastas de trabalho (`work/`) e da biblioteca compartilhada de bases de dados (`datasets/`).
2. **Execução de Análise Interativa:** Abra o caderno de exemplo **`analise_indicadores_sociais.ipynb`** e clique no botão **Executar (Play)** na barra superior para visualizar o processamento imediato de tabelas e gráficos interativos diretamente no navegador.
3. **Exportação de Resultados:** No menu superior **Arquivo (File) > Salvar e Exportar**, teste a geração automática de relatórios prontos em PDF ou HTML para apresentação à coordenação.

*(Nota: Este ambiente na nuvem utiliza dados fictícios apenas para demonstração ).*

---

## 5. Manual de Primeiros Passos (Pesquisadores e Alunos)

Após a implantação física no laboratório, siga os passos abaixo para utilizar o sistema no dia a dia:

1. **Conecte-se à Rede do Laboratório:** Utilize qualquer computador das bancadas cabeadas ou conecte seu notebook à rede sem fio exclusiva do grupo de pesquisa.
2. **Abra o Navegador Web:** Utilize Google Chrome, Mozilla Firefox ou Microsoft Edge.
3. **Acesse o Endereço Interno:** Digite na barra de endereços o link informado pela coordenação: `[INSERIR_LINK_INTERNO_DA_APLICACAO_AQUI]`.
4. **Insira sua Credencial:** Digite a chave de acesso fornecida pelo coordenador do laboratório e clique em **Entrar**.
5. **Inicie seu Projeto:** Clique em **Novo Caderno** no painel central para começar a escrever seus códigos de análise ou abra um arquivo existente na sua pasta de trabalho. Todo progresso é salvo automaticamente no servidor local.

---


## 6. Suporte e Implantação

* **Empresa Responsável:** AXE Soluções em Infraestrutura e Ciência de Dados
* **Consultor Técnico:** João Lucas Machado da Silva
* **Prazo de Instalação Local:** 2 a 3 dias úteis após a entrega dos equipamentos no laboratório