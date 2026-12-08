# 📘 Manual Executivo: LinkVigia

> **Empresa Fornecedora:** Pedro Miguel Castro França  
> **Categoria do Serviço:** Monitoramento de Rede (qualidade da internet)  
> **Modelo de Implantação:** Instalação Local (na infraestrutura do cliente) realizada pela nossa equipe

---

## 1. O que é e para que serve?

O **LinkVigia** é uma solução instalada diretamente na rede da sua empresa para ajudar gestores a **acompanhar a qualidade da internet contratada e comprovar quando ela falha**, com total privacidade e controle local.

Em horários programados, o LinkVigia mede sozinho a velocidade de envio e de recebimento de dados, o tempo de resposta e a estabilidade da conexão. Tudo fica guardado em um histórico e é mostrado em um painel com gráficos fáceis de entender.

**Principais benefícios para a empresa:**
* **Provas para cobrar o provedor:** O histórico registra data, hora e resultado de cada medição. Quando a internet contratada não entrega o prometido, você tem evidências para reclamar.
* **Prevenção de surpresas:** Você define a velocidade mínima aceitável. Resultados abaixo do limite ficam sinalizados e podem gerar avisos, antes que os funcionários percebam o problema.
* **Relatórios para decisão:** Gráficos prontos mostram como a internet se comportou ao longo dos dias, ajudando a decidir se vale trocar de plano ou de provedor.
* **Autonomia e privacidade:** O histórico fica armazenado dentro da própria empresa. (Para medir a internet, o sistema precisa se conectar a servidores de teste externos, mas os seus resultados não são enviados a ninguém.)

---

## 2. Como funciona a contratação e implantação local

Diferente de sistemas que dependem de mensalidades em nuvem, o **LinkVigia** é implantado **dentro da sua empresa**, garantindo que o histórico fique sob o seu controle:

1. **Aquisição dos Equipamentos:** Sua empresa providencia o computador/servidor local e os itens básicos listados na tabela abaixo.
2. **Instalação Chave na Mão:** A equipe técnica da **Pedro Miguel Castro França** realiza toda a instalação do sistema, a configuração de segurança e a integração com os equipamentos da sua rede.
3. **Acesso Interno Simplificado:** Após a instalação, o gestor acessa o painel pelo navegador de qualquer computador conectado à rede da empresa.

> **Bom saber:** cada medição usa a internet da empresa por alguns segundos. Por isso, as medições são agendadas em horários de pouco uso, como a madrugada.

---

## 3. Lista de Compras: Equipamentos Necessários (Infraestrutura Local)

Para que nossa equipe instale o sistema e ele opere sem lentidão, sua empresa precisará disponibilizar a seguinte estrutura física local:

| Equipamento | Especificação Mínima (Para Cotação) | Obrigatório? | Para que serve na solução? |
| :--- | :--- | :---: | :--- |
| **Servidor Local / Mini PC Dedicado** | Processador de 2 núcleos ou mais, 4 GB de memória RAM (mínimo de 2 GB), SSD de 120 GB, 1 porta de rede Gigabit | Sim | **Equipamento principal** onde o sistema será instalado e onde o histórico ficará guardado. |
| **Roteador / Gateway Principal** | Roteador corporativo com porta Gigabit | Sim | Ponto de entrada da internet. É a conexão que será medida pelo sistema. |
| **Switch de Rede** | Switch Gigabit de 8 ou 24 portas | Opcional | Conecta o servidor à rede. Só é necessário se a empresa ainda não tiver um. |
| **Nobreak** | Nobreak de 600 VA a 1200 VA | Recomendado | Protege o servidor contra quedas de energia e evita perda do histórico ou desligamentos bruscos. |

> **Resumo para o Setor de Compras:** Caso a empresa já possua rede cabeada e roteador funcionando, o único investimento em hardware será a compra de **1 mini PC dedicado de porte básico e 1 nobreak**. Se a internet contratada for mais rápida que 1 Gbps, consulte nossa equipe para escolher um servidor com porta de rede mais rápida.

---

## 4. Acesso à Versão de Demonstração na Nuvem (Test Drive)

Antes de adquirir os equipamentos ou agendar a instalação local, você pode testar as funcionalidades do sistema através do nosso ambiente de demonstração hospedado na nuvem:

* **Link de Acesso (Nuvem):** [http://44.195.134.164:8080](http://44.195.134.164:8080)
* **Usuário:** `demonstracao@user.com`
* **Senha:** `senhas5`

### Roteiro de Avaliação Rápida (3 minutos):
1. **Painel Principal:** Ao entrar, observe o resumo com o último teste realizado: velocidade de recebimento (download), velocidade de envio (upload), tempo de resposta (ping) e falhas de entrega de dados (perda de pacotes).
2. **Histórico:** Clique no menu **Results** para ver a lista de todas as medições já feitas, com data, hora e resultado de cada uma.
3. **Gráficos para a diretoria:** Com o login feito, abra a tela de gráficos pelo ícone no topo da tela (ao lado do sino) para ver os gráficos prontos de velocidade, tempo de resposta e estabilidade ao longo do tempo.

*(Nota: este ambiente na nuvem utiliza dados de demonstração. Como o servidor de teste fica em um data center, as velocidades aparecem **muito mais altas** que as de uma internet comum de empresa. Na sua rede, os números refletirão a internet que você contratou.)*

---

## 5. Primeiros Passos: acessando o painel

1. Em qualquer computador da empresa, abra o navegador (Chrome, Edge ou Firefox).
2. Digite o endereço interno informado pela nossa equipe na instalação, por exemplo `http://10.20.20.10:8080`.
3. Entre com o usuário e a senha entregues pela nossa equipe. **Troque a senha no primeiro acesso.**
4. Use o painel principal para ver o último teste e o menu de histórico para consultar o passado.

### Como ler os números

| O que aparece | O que significa | O que é bom |
| :--- | :--- | :--- |
| **Download** | Velocidade de **recebimento** de dados (vídeos, páginas, arquivos) | Perto do valor contratado |
| **Upload** | Velocidade de **envio** de dados (e-mails com anexos, reuniões por vídeo) | Perto do valor contratado |
| **Ping** | Tempo de resposta da conexão, em milissegundos | Quanto **menor**, melhor |
| **Perda de pacotes** | Parte dos dados que se perde no caminho | Ideal: **0%** |
| **Jitter** | Variação do tempo de resposta (estabilidade) | Quanto **menor**, melhor para chamadas de vídeo |

> Velocidades são medidas em **Mbps** (megabits por segundo). 1 Gbps equivale a 1000 Mbps.

---

## 6. Vídeos de Treinamento Rápido

Pequenos tutoriais de até 2 minutos:

1. **Como entrar no painel e entender a tela inicial:** [1](https://youtu.be/dYmUSlcbF3k)
2. **Como consultar o histórico de medições:** [2](https://youtu.be/spfAmaGK920)
3. **Como ler os gráficos do painel:** [3](https://youtu.be/cMPO5ivQwQ4)

---

## 7. Suporte e Implantação

* **Empresa Responsável:** Pedro Miguel Castro França
* **Consultor Técnico:** Pedro Miguel Castro França
* **Prazo de Instalação Local:** 1 a 2 dias úteis após a entrega dos equipamentos na empresa
