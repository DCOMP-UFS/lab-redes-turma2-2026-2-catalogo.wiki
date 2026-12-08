Solução local de governança e automação de dados para o LABES (DCOMP / Departamento de Estatística — UFS Campus Lagarto, Sala 201 do Prédio CT-12, 72,63 m²).

- **Consultoria:** [Caio Aloisio Andrade Silva]
- **Implantação:** Local, na infraestrutura física da sala.

## 1. O que é e o que resolve

O Sturi roda direto na rede do laboratório para centralizar, padronizar e automatizar a coleta e o tratamento de dados. Em um laboratório de saúde pública, o maior gargalo é baixar e limpar manualmente bases como internações, nascimentos e mortalidade. O sistema automatiza essa etapa (descompactação, checagem de consistência e carga) e entrega os dados prontos para as turmas de graduação e pós-graduação.

Na prática, isso garante quatro coisas:
- **Dados sensíveis ficam na sala:** todos os microdados residem apenas nos servidores físicos da Sala 201, evitando exposição em nuvem externa ou pendrives pessoais e atendendo à LGPD.
- **Reprodutibilidade:** as rotinas rodam em horários programados e deixam histórico auditável para artigos e pesquisas.
- **Zero mensalidade:** usa software livre sem assinatura recorrente e não depende de link externo rápido para processar terabytes na rede interna.
- **Isolamento para 48 alunos:** as turmas consultam os dados tratados simultaneamente sem travar e sem risco de apagar ou alterar a base principal.

## 2. Como funciona a implantação

A solução aproveita o que já está coberto no Termo de Referência da reforma da Sala 201 (rack de parede de 24U x 570 mm, 49 pontos Cat.6, circuito elétrico B12 e calhas de tomadas) e exige apenas a compra dos ativos complementares (2 servidores 1U compactos, 1 nobreak 3 kVA e os equipamentos de rede).

A equipe da CAAS faz a montagem física no rack, configura o ambiente, aplica as regras de proteção e isolamento de redes e integra as 48 bancadas. No dia a dia, os 48 PCs usam o próprio processamento local (R/Python) para rodar as análises estatísticas, enquanto os servidores cuidam só da orquestração e do banco, então, professores e gestores acompanham tudo pelo navegador.

## 3. Lista de compras (infraestrutura local)

**Servidor local para a plataforma**
- Modelo de referência: HPE ProLiant DL20 (chassi compacto 1U — 382 mm de profundidade)
- Especificação mínima: 6 núcleos / 12 threads a 3.4 GHz, 32 GB RAM ECC, discos em RAID espelhado, 2 portas GbE e 3 anos de garantia on-site
- Obrigatório: Sim
- Papel: central de orquestração do laboratório; agenda e roda a coleta, validação e entrega dos dados. A profundidade de 382 mm é o que garante o encaixe no rack de 570 mm.

**Servidor local de armazenamento**
- Modelo de referência: Servidor Corporativo Rack 1U padrão 19"
- Especificação mínima: 6 núcleos / 12 threads a 3.1 GHz, 32 GB DDR5 ECC, SSD Enterprise 4 TB (operação 24/7), 2 portas GbE e 3 anos de garantia on-site
- Obrigatório: Sim
- Papel: guarda todas as séries históricas e responde às consultas simultâneas dos 48 alunos sem lentidão.

**Roteador e Gateway de Borda**
- Modelo de referência: MikroTik RB4011iGS+RM
- Especificação mínima: 10 portas Gigabit + 1 porta óptica 10G, processador Quad-Core 1.4 GHz, 1 GB RAM, firewall integrado, isolamento de redes, suporte a múltiplos links de internet, Rack 1U, homologado ANATEL
- Obrigatório: Sim
- Papel: controla a saída externa e isola a rede dos servidores do tráfego comum dos alunos.

**Switch de Distribuição Gerenciável (48 portas)**
- Modelo de referência: HPE Aruba Instant On 1930 JL686B (ou JL686A)
- Especificação mínima: 48 portas Gigabit com alimentação elétrica pelo cabo (370W totais) + 4 portas ópticas 1G/10G, 176 Gbps, gerenciamento local com segmentação de rede, proteção contra ataques e monitoramento, Rack 1U (32,26 cm de profundidade), sem licença
- Obrigatório: Sim
- Papel: interliga todas as 48 bancadas, a mesa do professor, os servidores e o Access Point em 1 Gbps sem gargalo.

**Ponto de Acesso Wi-Fi 6 de Teto**
- Modelo de referência: HPE Aruba Instant On AP22 (R4W02A) [ou AP25 / R9B28A]
- Especificação mínima: Wi-Fi 6, velocidade até 1,77 Gbps, até 75 dispositivos simultâneos, alimentação pelo cabo de rede, sem licença, fixado a 3 metros de altura
- Obrigatório: Recomendado
- Papel: dá cobertura sem fio para notebooks de docentes e pesquisadores sem misturar com o tráfego cabeado.

**Proteção Elétrica e Autonomia (Nobreak)**
- Modelo de referência: Nobreak Corporativo 3.000 VA (3 kVA) Senoidal Puro
- Especificação mínima: 3 kVA, onda senoidal pura, True RMS e conector para expansão de baterias externas
- Obrigatório: Sim
- Papel: segura servidores e rede contra quedas de energia e oscilações em Lagarto, evitando corrupção do banco.

## 4. Test Drive na nuvem

Antes da compra física, dá para testar o painel no ambiente de demonstração (dados fictícios):
- **URL:** `http://44.208.199.161:8080` 
- **Administrador:** `adminLabes` | Senha: `labredes1`
- **Docente / Operador:** `labesDocentes` | Senha: `docente`
- **Pesquisador / Aluno:** `labesPesquisa` | Senha: `aluno`

**Teste rápido (3 minutos):**
1. Ao logar, localize a DAG `probabilidade_diagnostico_labes` na tela inicial.
2. Clique nela e aperte **Trigger DAG** para rodar as 3 etapas (`1_carregar_pacientes_do_csv` -> `2_calcular_probabilidades` -> `3_salvar_no_banco`) sobre os 2.000 prontuários.
3. Abra os **Logs** da etapa `2_calcular_probabilidades` para conferir os resultados: **41,6%** de diagnóstico positivo e **18,9%** de probabilidade de internação.

Videos tutorial:

- [Como entrar](https://drive.google.com/file/d/1WWUwK18u4tSgFVi-PDBbvus9cQdMy13V/view?usp=drive_link).
- [Como rodar a pipeline](https://drive.google.com/file/d/1tBQC0D955gOfeE23vk2iD2wibH4DFg1y/view?usp=drive_link).
- [Como ver os resultados](https://drive.google.com/file/d/1hl_42jbsRmrAQFxLeA6XPF4cPKWeXrxN/view?usp=drive_link).

## 5. Implantação e suporte

- **Responsável técnico:** Caio — CAAS (Arquitetura de Infraestrutura e Redes)
- **Prazo de montagem e homologação local:** 2 a 3 dias úteis após a entrega dos equipamentos no CT-12 (UFS Campus Lagarto)
- **Acompanhamento:** presença nas primeiras aulas práticas e suporte operacional contínuo.

