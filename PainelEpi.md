# 📘 Manual Executivo — PainelEpi

> **Empresa fornecedora** — Eduardo Ferreira Bomfim Filho  
> **Categoria do serviço** — Dados e BI  
> **Modelo de implantação** — Instalação na infraestrutura da instituição pela equipe responsável pelo PainelEpi.

---

## 1. O que é e para que serve?

O **PainelEpi** reúne indicadores públicos de saúde coletiva em um painel acessível pelo navegador. Gestores e pesquisadores podem acompanhar notificações de doenças, cobertura vacinal e indicadores de mortalidade, com consultas por município e período.

**Principais benefícios para a instituição**

- **Consultas em um só lugar** — A equipe encontra os indicadores em um painel compartilhado e reduz o tempo gasto procurando informações em planilhas.
- **Apoio à tomada de decisão** — Os gráficos ajudam a identificar tendências e a localizar municípios com cobertura vacinal abaixo da meta.
- **Dados para relatórios** — As tabelas filtradas podem ser exportadas para uso em pesquisas, reuniões e apresentações.

---

## 2. Como funciona a contratação e implantação local

1. **Preparação da infraestrutura.** A instituição disponibiliza a sala, os equipamentos e os pontos de rede necessários à instalação.
2. **Instalação pela equipe responsável.** A equipe monta e configura a rede, prepara o servidor, carrega as bases iniciais e testa o acesso e a rotina de cópias de segurança.
3. **Entrega e treinamento.** Gestores e pesquisadores aprendem a acessar o painel pelo navegador, consultar indicadores e exportar os resultados.

---

## 3. Lista de compras — Equipamentos necessários

A tabela considera a montagem do laboratório completo, com rede para 20 estações de trabalho. Equipamentos compatíveis que a instituição já possui podem ser reaproveitados.

| Equipamento | Especificação mínima para cotação | Obrigatório? | Finalidade |
| :--- | :--- | :---: | :--- |
| Servidor dedicado para instalação local | Processador de quatro núcleos, 8 GB de memória, 240 GB de armazenamento rápido e porta de rede de 1 gigabit por segundo | Sim, para instalação local | Hospeda o painel e as bases de dados. |
| Roteador corporativo | Controle de acesso e separação das redes internas | Sim | Conecta a sala à rede da instituição e controla o tráfego entre redes. |
| Switch de rede | 48 portas gerenciáveis de 1 gigabit por segundo | Sim | Conecta as estações e os demais equipamentos cabeados. |
| Pontos de acesso sem fio | 2 unidades corporativas com alimentação pelo cabo de rede | Sim | Conectam notebooks e outros dispositivos autorizados. |
| Gabinete e cabeamento | Gabinete de piso de 24 unidades, 2 painéis de distribuição de 24 posições e cabeamento para 26 pontos identificados | Sim | Organizam os equipamentos e distribuem as conexões pela sala. |
| Nobreak | Capacidade de 1.500 VA | Recomendado | Mantém os equipamentos essenciais ligados durante interrupções breves de energia. |

> **Resumo para o setor de compras** — Para uma sala sem infraestrutura prévia, a cotação inclui servidor para instalação local, roteador, switch, dois pontos de acesso sem fio, gabinete, cabeamento para 26 pontos e nobreak.

---

## 4. Acesso à versão de demonstração na nuvem

O ambiente de demonstração na **AWS** permite experimentar o painel com dados fictícios de municípios de Sergipe. O painel abre diretamente no navegador.

- **Demonstração na AWS** — [Abrir o PainelEpi](https://184.198.222.235/)
- **Portal de apresentação e treinamento** — [Conhecer o PainelEpi](https://painelepi.vercel.app/)
- **Usuário e senha** — Dispensados para o acesso direto à demonstração.

### Roteiro de avaliação rápida (3 minutos)

1. **Painel principal.** Veja os indicadores consolidados de 2026 e explore os gráficos de dengue e cobertura vacinal.
2. **Consulta prática.** Abra **Agravos**, filtre pelo ano **2026** e por **Dengue**. Use **Ver gráfico** para visualizar a consulta.
3. **Uso em relatórios.** Abra **Alertas Vacinais** para identificar municípios abaixo da meta e experimente **Exportar planilha**.

*Os dados da demonstração são fictícios e a base de exemplo é restaurada diariamente.*

---

## 5. Suporte e implantação

- **Empresa fornecedora e responsável técnico** — Eduardo Ferreira Bomfim Filho.
- **Prazo estimado de instalação local** — De 3 a 5 dias úteis após a entrega dos equipamentos e a liberação da sala, incluindo a instalação, os testes e o treinamento inicial.