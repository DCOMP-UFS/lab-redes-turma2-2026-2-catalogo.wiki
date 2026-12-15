# 📘 Manual Executivo: ÁlgebraHub

> **Empresa Fornecedora:** Maia Redes & Infraestrutura (Iuri Mauricio Maia Pereira)  
> **Categoria do Serviço:** Dados e BI — Computação Científica e Laboratório de Pesquisa  
> **Modelo de Implantação:** Instalação Local (na infraestrutura do cliente) realizada pela nossa equipe

---

## 1. O que é e para que serve?

O **ÁlgebraHub** é uma plataforma de computação matemática instalada diretamente na rede da sua instituição para permitir que pesquisadores, professores e alunos executem cálculos avançados e cadernos de pesquisa direto do navegador, com total privacidade e controle local.

**Principais benefícios para a instituição:**
* **Autonomia e Privacidade dos Dados:** Todos os cadernos de pesquisa, cálculos e contas de usuários ficam armazenados dentro do próprio laboratório, sem depender de mensalidades externas ou enviar resultados acadêmicos para serviços de terceiros.
* **Zero Instalação nos Computadores da Sala:** Basta abrir o navegador em qualquer computador da sala ou notebook conectado à rede sem fio do laboratório para trabalhar — eliminando o tempo gasto instalando e atualizando programas matemáticos em dezenas de máquinas.
* **Ambientes Individuais e Persistentes:** Cada pesquisador acessa com seu próprio usuário e senha, mantendo seus arquivos privados separados dos demais e sempre salvos entre uma aula ou sessão de pesquisa e outra.

---

## 2. Como funciona a contratação e implantação local

Diferente de sistemas que cobram assinaturas recorrentes por usuário na nuvem, o **ÁlgebraHub** é implantado **dentro da sua instituição**, aproveitando a velocidade máxima da rede interna:

1. **Aquisição dos Equipamentos:** Sua instituição providencia o servidor local dedicado e os itens de infraestrutura listados na tabela abaixo (ou disponibiliza equipamentos compatíveis já existentes).
2. **Instalação Chave na Mão:** A equipe técnica da **Maia Redes & Infraestrutura** executa toda a instalação da plataforma no servidor local, configura o acesso seguro, cria as contas iniciais e valida o funcionamento em conjunto com a coordenação do laboratório.
3. **Acesso Interno Simplificado:** Após a entrega, pesquisadores e alunos entram pelo navegador de qualquer estação do laboratório usando usuário e senha individuais, sem precisar configurar nada no computador pessoal.

---

## 3. Lista de Compras: Equipamentos Necessários (Infraestrutura Local)

Para que nossa equipe instale o **ÁlgebraHub** e o laboratório opere com fluidez e segurança de dados, sua instituição precisará disponibilizar a estrutura física abaixo:

| Equipamento | Especificação Mínima (Para Cotação) | Obrigatório? | Para que serve na solução? |
| :--- | :--- | :---: | :--- |
| **Servidor Local Dedicado** | Computador/servidor com processador de 8 núcleos, 32 GB de memória RAM, armazenamento rápido SSD de 1 TB com redundância e conexão de rede Gigabit | Sim | **Equipamento principal** onde o ÁlgebraHub é instalado, processa os cálculos dos pesquisadores e guarda os cadernos de trabalho. |
| **Unidade de Cópia de Segurança (Backup)** | Equipamento de armazenamento externo em rede com dois discos em espelhamento | Sim | Mantém cópias automáticas dos arquivos de pesquisa para recuperação rápida em caso de falha de disco. |
| **Nobreak (Proteção de Energia)** | Nobreak senoidal de 2200 VA compatível com rack | Recomendado | Protege o servidor e os equipamentos de rede contra quedas de energia, evitando perda de cálculos em andamento. |
| **Switches Gerenciáveis de Rede** | 1 switch de 48 portas Gigabit com alimentação elétrica integrada + 1 switch de 24 portas Gigabit | Opcional* | Interliga os 48 computadores da sala, pontos de reserva, servidor local e antenas sem fio com separação segura. |
| **Pontos de Acesso Wi-Fi Corporativos** | 2 antenas sem fio corporativas de teto | Opcional* | Garante cobertura estável para pesquisadores que utilizam notebooks próprios na sala. |
| **Rack de Piso e Cabeamento Estruturado** | 1 rack fechado de 24 unidades, painéis de distribuição e 56 pontos de rede cabeados certificados | Opcional* | Organiza todos os equipamentos, cabos e conexões da sala com padrão profissional e fácil manutenção. |

*\*Os itens marcados como "Opcional\*" são necessários apenas para implantação de um laboratório novo do zero; se a instituição já possuir rede cabeada e Wi-Fi em funcionamento, eles podem ser reaproveitados.*

> **Resumo para o Setor de Compras:** Caso a instituição já possua laboratório cabeado e rede interna operando, o único investimento imediato em equipamentos é a aquisição de **1 servidor local dedicado, 1 unidade de backup e 1 nobreak** (faixa de investimento **🟢 Baixo — cerca de R$ 14.500,00**). Para montar toda a infraestrutura de rede da sala do zero (switches, Wi-Fi, rack, cabeamento e instalação), o investimento estimado fica na faixa **🟡 Médio (cerca de R$ 56.500,00)**, sem contar os computadores dos usuários e o mobiliário.

---

## 4. Acesso à Versão de Demonstração na Nuvem (Test Drive)

Antes de adquirir os equipamentos ou agendar a instalação local, você pode testar a experiência completa do **ÁlgebraHub** através do nosso ambiente de demonstração hospedado na nuvem:

* **Link de Acesso (Nuvem — HTTPS com IP Fixo):** [https://13-216-201-14.nip.io](https://13-216-201-14.nip.io) *(IP público fixo: `13.216.201.14`)*
* **Usuário:** `demo`
* **Senha:** `AlgebraDemo2026!`

### Roteiro de Avaliação Rápida (3 minutos):
1. **Acesso Individual:** Entre com o usuário e senha acima na tela inicial do **ÁlgebraHub**. Em poucos segundos o sistema prepara automaticamente sua área de trabalho privada no navegador.
2. **Caderno de Demonstração:** Na lista de arquivos da sua área pessoal, clique em **`algebra.ipynb`** para abrir o caderno pronto de demonstração.
3. **Execução de Cálculos ao Vivo:** Selecione cada bloco de exemplo e pressione **Shift + Enter** para ver o cálculo imediato de:
   * Fatoração simbólica de polinômios;
   * Determinante e inversa de matrizes exatas;
   * Ordem e propriedades de grupos algébricos.
4. **Salvamento Persistente:** Crie um novo arquivo ou edite um texto no caderno e salve. Ao sair e entrar novamente, suas alterações continuam preservadas na sua conta sem interferir nos demais usuários.

*(Nota: Este ambiente na nuvem utiliza dados fictícios apenas para demonstração; na implantação local da sua instituição, o serviço opera continuamente na rede interna.)*

---

## 5. Suporte e Implantação

* **Empresa Responsável:** Maia Redes & Infraestrutura
* **Consultor Técnico:** Iuri Mauricio Maia Pereira
* **Prazo de Instalação Local:** 2 a 3 dias úteis após a entrega dos equipamentos e liberação do ponto de rede na instituição (para implantação completa de cabeamento de sala nova, prazo estimado de 10 a 15 dias úteis conforme vistoria)