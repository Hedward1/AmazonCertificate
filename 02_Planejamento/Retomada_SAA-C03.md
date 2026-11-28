# Retomada SAA-C03 | Estudo por decisão de arquitetura

O [cronograma original](Cronograma_Diario_SAA-C03.md) conserva a ordem e a
distribuição do material. Suas datas de julho/agosto são históricas. Use como
dia zero a próxima sessão que você realmente fizer, sem recomeçar só porque
a agenda original passou.

## Primeira sessão: IAM e EC2, 45–60 min

1. **5 min, sem consulta:** explique quem assume uma role, quem define o que ela
   pode fazer e como uma EC2 recebe as credenciais. Se faltar uma peça, revise
   só esse trecho do [B02](../03_Guia_do_Estudante/Capitulos/B02_IAM_Aplicado_CLI_EC2_e_Security_Groups.md).
2. **15–20 min:** retome pelo primeiro item pendente do [roteiro B02](Roteiro_de_Aulas_por_Dia_SAA-C03.md#b02).
   Se a aula 026 estiver concluída, siga de 027. Não marque estudo anterior sem evidência.
3. **15–20 min:** faça a validação de identidade do [LAB B02](../05_Laboratorios/LAB_B02_CLI_Roles_e_Auditoria_IAM.md)
   e desenhe o caminho EC2 → S3 com role e policy de prefixo. Não lance instância
   nesta sessão. Se não tiver ambiente disponível, desenhe e registre a parte
   prática como pendente. CloudShell serve como terminal opcional com sessão
   não root; ele está fora do escopo da prova e não substitui treinar a CLI local.
4. **10–15 min:** faça Q01 e Q04 no [questionário aplicado](../04_Questoes_e_Revisoes/Casos/Questionario.md),
   sem abrir o gabarito. Nas demais sessões, siga o checklist, faça as dez
   questões do B02 e marque D+2 e D+7 a partir da data real do estudo inicial.

## Como estudar os blocos restantes

| Parte da prova | Peso oficial | Blocos para consultar primeiro se errar |
|---|---:|---|
| Segurança | 30% | B01–B03, B11–B12, B20–B22 |
| Resiliência | 26% | B05–B08, B14, B17, B24 |
| Desempenho | 24% | B04–B08, B12, B17–B19, B22–B23 |
| Custo | 20% | B03, B05, B11, B19, B22, B24–B25 |

Os links da [matriz](Matriz_Competencias_Oficiais_SAA-C03.csv) vão além dos
exemplos da tabela. Use as lacunas para escolher o que revisar, sem cortar
domínios. Em cada questão, separe requisito obrigatório de preferência, descarte
a alternativa que viola o requisito e explique o custo operacional da escolha.
Quando errar com alta confiança, escreva uma regra com a exceção e refaça um
cenário mudando só uma condição. Exemplo: troque “relatório tolera atraso” por
“leitura deve ver a própria escrita” e reavalie o destino da consulta.

Faça os dois desafios abertos após B08/B12 e B14/B19, respectivamente. Se já tiver
feito as primeiras duas questões da sessão de retomada, não conte a pontuação
delas como inédita ao usar o questionário completo.

## Pronto para marcar?

- Use dois [simulados](../04_Questoes_e_Revisoes/Simulados/README.md) que você
  ainda não viu (por exemplo, SIM-A e SIM-C), 65 questões em até 130 minutos,
  sem banco, material ou gabarito.
- Meta de treino do projeto: pelo menos 80% em duas tentativas inéditas
  consecutivas e pelo menos 75% em cada domínio em ambas. Revise erros e chutes
  em D+2/D+7. Repetir um simulado mede correção, não prontidão.
- Feche os labs ou diagramas previstos e defenda suas decisões nos casos
  abertos. Com conta AWS, faça os labs pequenos só após confirmar conta,
  Região, permissões e custo; orçamento alerta, não limita a despesa.
- A nota mínima oficial é **720 em escala de 100 a 1.000**, não 72% de acertos.
  A AWS descreve 50 questões pontuadas e 15 não pontuadas, sem distingui-las
  na tela. Responda a todas.

## Referências vigentes consultadas em 28/11/2026

- [Guia oficial e pesos](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/solutions-architect-associate-03.html)
- [Formato, duração e preparação](https://aws.amazon.com/certification/certified-solutions-architect-associate/)
- [Histórico de revisões](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/saa-03-revisions.html):
  a versão 1.1 publicada em 29/10/2026 retirou Amazon Elastic Transcoder da
  lista de serviços em escopo. Retirado da prioridade ativa de estudo.
- [Serviços fora do escopo](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/saa-03-out-of-scope-services.html):
  CloudShell continua listado aqui.
