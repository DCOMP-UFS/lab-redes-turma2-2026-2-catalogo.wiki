# 📘 Manual Executivo: Miudário

> **Empresa Fornecedora:** Mutti Tecnologia (Ângelo Mutti)  
> **Categoria do Serviço:** Acervo digital e exposições de memória  
> **Modelo de Implantação:** Instalação Local (na infraestrutura do cliente) realizada pela nossa equipe

---

## 1. O que é e para que serve?

O **Miudário** é uma solução instalada diretamente na rede da sua instituição para organizar, preservar e publicar um acervo digital de memórias e culturas infantis, com exposições narradas no próprio navegador, total privacidade e controle local dos materiais.

A solução foi pensada para grupos de pesquisa, núcleos de extensão e espaços de formação docente que precisam guardar com cuidado fotografias, depoimentos, produções infantis, documentos escolares e relatos de práticas pedagógicas — e apresentá-los ao público de forma simples, respeitosa e bem descrita.

**Principais benefícios para a instituição:**
* **Autonomia e privacidade:** Fotografias, áudios, textos e metadados permanecem no servidor da própria instituição. Não é necessário enviar o acervo para uma plataforma comercial externa para consultar ou exibir o material.
* **Memória organizada e visível:** Cada item do acervo recebe descrição padronizada (título, data, autoria, origem, tema). Os curadores montam coleções e exposições com narrativa, adequados a linhas como história e culturas infantis, educação inclusiva, linguagens e práticas educativas, e formação docente.
* **Acesso simples para pesquisa, extensão e formação:** Pesquisadores, professoras e o público de atividades de extensão consultam o acervo pelo navegador, em qualquer computador da rede, sem instalar programa adicional.

---

## 2. Como funciona a contratação e implantação local

Diferente de sistemas que dependem de mensalidades em nuvem, o **Miudário** é implantado **dentro da sua instituição**, garantindo velocidade na rede interna e soberania sobre o acervo:

1. **Aquisição dos Equipamentos:** A instituição providencia o computador/servidor local e os itens básicos listados na tabela abaixo.
2. **Instalação Chave na Mão:** A equipe técnica da **Mutti Tecnologia** realiza toda a instalação do sistema, a configuração de segurança, a criação dos primeiros usuários (administração, curadoria e consulta) e a orientação para o cadastro dos primeiros itens e exposições.
3. **Acesso Interno Simplificado:** Após a instalação, a coordenação e a equipe de curadoria acessam o painel pelo navegador de qualquer computador conectado à rede da instituição (ou via acesso remoto seguro, quando solicitado).

---

## 3. Lista de Compras: Equipamentos Necessários (Infraestrutura Local)

Para que nossa equipe instale o sistema e o acervo opere sem lentidão — inclusive com imagens e, no futuro, áudios ou vídeos de depoimentos —, a instituição precisará disponibilizar a seguinte estrutura física local:

| Equipamento | Especificação Mínima (Para Cotação) | Obrigatório? | Para que serve na solução? |
| :--- | :--- | :---: | :--- |
| **Servidor local ou mini PC dedicado** | Processador de 4 núcleos (Intel N100, i5 ou equivalente), 8 GB de RAM (16 GB se o acervo tiver muitos arquivos de mídia), SSD de 512 GB ou mais, 1 porta de rede Gigabit. Valores de referência no varejo brasileiro, *estimativa*: mini PC na faixa de R$ 2.000 a R$ 4.500; workstation/servidor de entrada na faixa de R$ 5.000 a R$ 9.000 (dezembro/2026, sujeito a cotação). | Sim | **Equipamento principal** onde o sistema é instalado e onde o acervo digital fica armazenado. |
| **Roteador / ponto de rede estável** | Roteador já existente da instituição, com endereço fixo interno para o servidor (ou reserva no DHCP). | Sim | Garante que a equipe e o público interno alcancem o acervo pelo navegador na rede local. |
| **Disco ou NAS para cópia de segurança** | HD ou SSD externo de 1 TB ou mais, ou pasta em armazenamento da instituição. *Estimativa*: disco externo 1 TB na faixa de R$ 280 a R$ 500. | Recomendado | Cópia periódica do acervo (imagens, documentos e base descritiva), para não perder o trabalho de memória em caso de falha do servidor. |
| **Nobreak** | Nobreak de 600 VA a 1200 VA. *Estimativa*: R$ 350 a R$ 900. | Recomendado | Protege o servidor contra quedas de energia e evita corrupção de arquivos no momento de um desligamento brusco. |
| **Switch de rede** | Switch Gigabit não gerenciável de 8 a 16 portas, se o ponto de rede do servidor ainda não estiver disponível na sala. *Estimativa*: R$ 120 a R$ 350; sem custo se for reaproveitado um switch da instituição. | Opcional | Apenas se for necessário preparar o ponto de rede no espaço do grupo. |

> **Resumo para o Setor de Compras:** Se a instituição já possui rede cabeada (ou Wi-Fi estável) e um ponto de energia protegido, o investimento essencial é **1 mini PC ou servidor de porte básico com SSD** e, de preferência, **1 disco para cópia de segurança** e **1 nobreak**. Os valores acima são apenas referências de mercado e devem ser confirmados em cotação no momento da compra.

**Total estimado (referência de dezembro/2026, sujeito a cotação):**

| Cenário | Itens | Faixa estimada |
| :--- | :--- | :---: |
| **Essencial** | 1 mini PC + 1 disco de backup 1 TB + 1 nobreak | **R$ 2.630 a R$ 5.900** (≈ R$ 2,6 mil a R$ 5,9 mil) |
| **Com workstation** | 1 workstation/servidor de entrada + 1 disco de backup + 1 nobreak | **até ≈ R$ 10.400** |
| **Switch, se necessário** | 1 switch Gigabit de 8 a 16 portas | + R$ 120 a R$ 350 (ou R$ 0 se reaproveitado) |

O roteador, o Wi-Fi e as estações de trabalho já existem na instituição e não entram no orçamento. **Faixa no catálogo: 🟢 Baixo (até R$ 50.000).**

---

## 4. Acesso à Versão de Demonstração na Nuvem (Test Drive)

Antes de adquirir os equipamentos ou agendar a instalação local, a coordenação pode testar as funcionalidades do Miudário em nosso ambiente de demonstração hospedado na nuvem:

* **Link de Acesso (Nuvem):** [http://184.194.7.208:8080/](http://184.194.7.208:8080/) (painel em `/admin`)
* **Usuário:** `demo`
* **Senha:** `24f163a5ab0aa5d8`

Endereço fixo (Elastic IP): 184.194.7.208. Não muda quando o Learner Lab é reiniciado.

### Roteiro de Avaliação Rápida (3 minutos)

O ambiente de demonstração usa um acervo fictício inspirado nas linhas de pesquisa do **GEPCIE — Grupo de Estudos e Pesquisa Criança, Infância e Educação** (Centro de Educação e Ciências Humanas, Universidade Federal de Sergipe), sob a liderança da professora Ana Maria Lourenço de Azevedo. Os itens são exemplos; não se trata de documentação real de crianças ou famílias.

1. **Página inicial do acervo:** Ao abrir o link, observe a entrada pública do Miudário e a exposição em destaque **“Baú de memórias: infâncias, culturas e cotidianos”**. Percorra o texto de apresentação e as imagens de capa — o objetivo é ver como o grupo pode narrar história, memórias e culturas infantis para o público da extensão, sem expor dados sensíveis.
2. **Itens e coleções:** No menu **Itens** (ou **Items**) e em **Coleções**, abra a coleção **“Linguagens e práticas educativas”** (desenhos, cantigas, relatos de brincadeira) e, em seguida, um item da coleção **“Infância e educação inclusiva”**. Veja título, descrição, data aproximada e tags. Isso mostra como a curadoria descreve cada peça e como a consulta apoia a pesquisa do grupo.
3. **Exposição e formação docente:** Entre em **Exposições** e abra **“Práticas pedagógicas em diálogo”**. Avance por duas ou três páginas da exposição — depoimentos de professoras, registros de formação e materiais de extensão. Este é o percurso que a coordenação pode repetir em uma visita, em uma disciplina ou em um encontro de formação docente.

*(Nota: Este ambiente na nuvem utiliza dados fictícios apenas para demonstração e pode ser reiniciado após atualizações de manutenção. Não cadastre informações reais de crianças, responsáveis ou escolas nesta instância.)*

---

## 5. Suporte e Implantação

* **Empresa Responsável:** Mutti Tecnologia
* **Consultor Técnico:** Ângelo Mutti
* **Prazo de Instalação Local:** 1 a 2 dias úteis após a entrega dos equipamentos no espaço do grupo, já com ponto de rede e energia disponíveis.