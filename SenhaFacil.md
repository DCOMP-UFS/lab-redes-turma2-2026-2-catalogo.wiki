# 📘 Manual Executivo: Cofre de Senhas SenhaFacil

> **Empresa Fornecedora:** Yago Henner  
> **Categoria do Serviço:** Segurança da Informação / Gestão de Senhas e Acessos  
> **Modelo de Implantação:** Instalação Local (na infraestrutura do cliente) realizada pela nossa equipe

---

## 1. O que é e para que serve?

O **Cofre de Senhas SenhaFacil** é uma solução instalada diretamente na rede da sua instituição para ajudar gestores a **guardar, organizar e compartilhar com segurança as senhas de sistemas, equipamentos e serviços**, com total privacidade e controle local.

Senhas anotadas em papel, planilhas ou mensagens são uma das causas mais comuns de acessos indevidos. Quando um responsável sai da equipe, é comum que ninguém saiba onde estão as senhas dos equipamentos ou dos sistemas. O SenhaFacil reúne essas informações em um cofre protegido, acessível de qualquer computador do laboratório.

**Principais benefícios para a instituição:**

* **Autonomia e Privacidade:** Todas as senhas ficam guardadas em um servidor dentro da própria instituição. Elas são embaralhadas no computador do usuário antes de serem enviadas, de modo que nem o servidor nem a equipe técnica conseguem lê-las.
* **Acesso de qualquer lugar da rede:** O cofre pode ser aberto pelo navegador ou por uma extensão instalada no navegador, que preenche usuário e senha automaticamente nos sites cadastrados. Uma alteração feita em um computador aparece nos demais.
* **Senhas mais fortes, sem esforço:** O gerador integrado cria senhas longas e difíceis de adivinhar, e os relatórios apontam senhas fracas ou repetidas que precisam ser trocadas.
* **Continuidade:** O sistema conta com cópias de segurança e procedimento de recuperação testados. As senhas não se perdem com a troca de um computador ou a saída de um colaborador.

---

## 2. Como funciona a contratação e implantação local

Diferente de sistemas que dependem de mensalidades em nuvem, o **Cofre de Senhas SenhaFacil** é implantado **dentro da sua instituição**, garantindo velocidade máxima na rede interna:

1. **Aquisição dos Equipamentos:** Sua instituição providencia o servidor local e os itens listados na tabela abaixo.
2. **Instalação Chave na Mão:** A equipe técnica da **SenhaFacil (Yago Henner)** realiza toda a instalação do sistema, a configuração de segurança, as cópias de segurança automáticas e a integração com a rede do laboratório.
3. **Acesso Interno Simplificado:** Após a instalação, os usuários acessam o cofre pelo navegador de qualquer computador conectado à rede do laboratório, com usuário e senha próprios.
4. **Treinamento:** Os usuários recebem o Manual de Primeiros Passos e vídeos curtos com as principais funções.

---

## 3. Lista de Compras: Equipamentos Necessários (Infraestrutura Local)

Para que nossa equipe instale o sistema e ele opere sem lentidão, sua instituição precisará disponibilizar a seguinte estrutura física local:

| Equipamento | Especificação Mínima (Para Cotação) | Obrigatório? | Para que serve na solução? |
| :--- | :--- | :---: | :--- |
| **Servidor Local / Mini PC Dedicado** | Mini PC corporativo com processador Intel Core i5 (14ª geração) ou equivalente, 16 GB de memória, SSD de 512 GB e 1 porta de rede Gigabit. Referência cotada: Lenovo ThinkCentre M70q Gen 5 | Sim | **Equipamento principal**, onde o sistema é instalado e onde os dados do cofre ficam armazenados. |
| **Nobreak para rack** | Nobreak senoidal de 1500 VA para rack 19", com entrada em 127 V e porta de comunicação USB | Sim | Mantém o servidor e os equipamentos de rede funcionando durante quedas de energia e evita desligamentos bruscos que podem corromper os dados. |
| **Destino para cópias de segurança** | Espaço em armazenamento da instituição, fora da sala do servidor. Alternativa: disco externo dedicado | Sim | Guarda uma cópia diária do cofre fora do servidor. Permite recuperar as senhas mesmo em caso de perda do equipamento principal. |
| **Switch de Rede** | Switch gerenciável Gigabit com portas suficientes para os computadores do laboratório e o servidor | Sim (já previsto na rede do laboratório) | Conecta o servidor aos computadores da sala. |
| **Roteador / Firewall** | Roteador corporativo com separação de redes e regras de acesso | Sim (já previsto na rede do laboratório) | Controla quem pode acessar o servidor e protege o cofre de acessos externos. |

> **Resumo para o Setor de Compras:** Como a rede do laboratório já está prevista no projeto de infraestrutura, o investimento específico do cofre é **1 mini PC dedicado (cerca de R$ 5.400)** e **1 nobreak para rack (cerca de R$ 2.100)**, além da reserva de espaço para as cópias de segurança. Valores de referência pesquisados em lojas on-line em 23/11/2026, sujeitos a alteração.

---

## 4. Acesso à Versão de Demonstração na Nuvem (Test Drive)

Antes de adquirir os equipamentos ou agendar a instalação local, você pode testar as funcionalidades do sistema em nosso ambiente de demonstração hospedado na nuvem:

* **Link de Acesso (Nuvem):** `https://100-62-160-149.sslip.io`
* **Usuário:** `teste@example.org`
* **Senha:** `Teste@1234567890`

### Roteiro de Avaliação Rápida (3 minutos):

1. **Painel Principal:** Ao entrar, observe a lista de itens guardados no cofre. O item **"Portal de Pesquisa — Demonstração"** representa o acesso a um sistema da instituição, com usuário, senha e anotações.
2. **Simulação Prática:** Clique no item e use os botões ao lado de cada campo para **copiar o usuário** e **revelar ou copiar a senha**, sem precisar digitá-los. Depois, clique em **Editar**, altere a anotação e salve. A data da alteração aparece no histórico do item.
3. **Gerador de Senhas:** Acesse o menu **Gerador** (*Generator*) e crie uma senha forte, ajustando o tamanho e os tipos de caracteres.
4. **Relatórios Gerenciais:** Acesse o menu **Relatórios** (*Reports*) para ver a análise de senhas fracas e reutilizadas, útil para orientar a troca de senhas na equipe.

O idioma da interface pode ser alterado para português em **Configurações** → **Aparência** (*Settings* → *Appearance* → *Language*).

*(Nota: Este ambiente na nuvem utiliza apenas dados fictícios. Ele fica disponível durante as sessões do laboratório de nuvem da disciplina, e não de forma contínua. Os dados de demonstração são restaurados a partir de uma cópia de segurança sempre que necessário. Não cadastre senhas reais.)*

---

## 5. Suporte e Implantação

* **Empresa Responsável:** Yago Henner — SenhaFacil
* **Consultor Técnico:** Yago Henner
* **Prazo de Instalação Local:** 1 dia útil para a instalação e a configuração do cofre, após a entrega do servidor e com a rede do laboratório em funcionamento. A instalação da rede do laboratório (cabeamento, rack e equipamentos) segue cronograma próprio, definido no projeto de infraestrutura.

---

## 6. Treinamento dos Usuários

* **Manual de Primeiros Passos:** [Primeiros Passos](./SenhaFacil-Primeiros-Passos) — como acessar o cofre pelo navegador ou pela extensão, a partir dos computadores do laboratório.
* **Vídeos de Treinamento Rápido** (se o vídeo não abrir na página, baixe o arquivo):
  1. [Primeiro acesso e idioma em português](https://www.icloud.com/iclouddrive/057wixO9tnZNxu_2ORs_IZpGg)
  2. [Guardar, copiar e editar uma senha](https://www.icloud.com/iclouddrive/008qn5gTKDicum8QUKrMb65mA)
  3. [Gerador de senhas e relatórios](https://www.icloud.com/iclouddrive/013umYKyRKNRpJcLAMo6NQBYA)
  4. [Instalar e configurar a extensão](https://www.icloud.com/iclouddrive/051blUT8dsr1UaAimIApCwAGw)
  5. [Bloquear, sair e sincronizar](https://www.icloud.com/iclouddrive/036YU_qqgff6QPRwUbtSh3Eig)