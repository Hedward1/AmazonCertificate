# SAA-C03 | Questionário de arquitetura aplicada

**12 questões autorais em inglês · 30 minutos · sem consulta.** Não são questões oficiais.
Anote a letra, a confiança (alta/média/baixa) e o requisito que eliminou a
alternativa mais tentadora. Nas questões “Choose TWO”, conte um acerto somente se
escolher as duas sem marcar nenhuma extra.

O conjunto distribui as questões principais em segurança (4), resiliência (3),
desempenho (3) e custo (2). É um diagnóstico pequeno, não uma previsão da nota.
Depois da tentativa, abra o [gabarito comentado](Gabarito.md). Faça os desafios
abertos na sequência para treinar decisões que a múltipla escolha não mede.

## Q01 · Temporary access

An EC2 application reads objects under one prefix in an S3 bucket owned by the
same account. A security review requires that credentials rotate automatically and
that the application cannot read other prefixes. Which change meets both requirements
with the least operational overhead?

- A. Create a separate IAM user per instance and rotate its access keys monthly.
- B. Attach an EC2 role through an instance profile and grant GetObject only on the required object prefix.
- C. Add the access keys to encrypted EC2 user data and decrypt them at boot.
- D. Permit GetObject on the full bucket and enforce the prefix in application code.

## Q02 · Private origin

A company serves HTTPS product images through CloudFront from a regular S3 bucket
origin. Users must not be able to bypass CloudFront by fetching the objects directly
from S3. Which design meets the requirement? Choose TWO.

- A. Enable S3 website hosting and use the website endpoint as an OAC origin.
- B. Disable S3 Block Public Access so CloudFront can reach the objects.
- C. Configure CloudFront Origin Access Control (OAC) to sign origin requests.
- D. Keep S3 Block Public Access enabled and grant the CloudFront service principal access in the bucket policy, restricted to the intended distribution.
- E. Allow anonymous reads in S3 and use signed URLs only at CloudFront.

## Q03 · Logs or audit?

An on-call engineer needs an alarm when application latency exceeds its threshold
and an audit record identifying who called AuthorizeSecurityGroupIngress.
Which pair meets these needs? Choose TWO.

- A. Use a CloudWatch alarm on a latency metric published by the application or its load balancer.
- B. Use VPC Flow Logs to identify the IAM principal that changed the rule.
- C. Use AWS Budgets to alert on application latency.
- D. Use CloudTrail management events to identify the principal behind the change.
- E. Use CloudFront access logs to identify the security group administrator.

## Q04 · Private traffic and permissions

EC2 workers in private subnets must write reports to one S3 prefix in the same
Region. They require no general internet access. The team wants both a private
network path and narrowly scoped write permissions. What should it do?

- A. Add only an IAM policy for PutObject and keep the private route tables unchanged.
- B. Use an internet gateway and give workers public IP addresses.
- C. Add an S3 gateway endpoint to their route tables and limit the EC2 role to PutObject on the report prefix.
- D. Add an S3 gateway endpoint and rely on the route alone to restrict which objects workers can write.

## Q05 · An Availability Zone fails

A checkout API runs on one EC2 instance backed by an RDS PostgreSQL Single-AZ
DB instance. It must recover automatically from the loss of one AZ in the Region.
The application must keep its PostgreSQL write semantics. Which option meets
the requirement?

- A. Use a public ALB across two AZs and keep one application instance and the database in the original AZ.
- B. Place an Auto Scaling group with healthy targets in two AZs behind an ALB, and use an RDS Multi-AZ DB instance deployment.
- C. Keep the application as is and take RDS snapshots every five minutes.
- D. Add an asynchronous RDS read replica and promote it manually if the primary fails.

## Q06 · Duplicate delivery

An image-processing system receives bursty jobs. Processing can fail after a
result has been saved but before the message is deleted. Each job ID may yield
only one published result. What design handles this failure mode?

- A. Set the SQS visibility timeout to one second to ensure rapid redelivery.
- B. Assume SQS Standard delivers each message exactly once.
- C. Delete each message before starting work to prevent duplicates.
- D. Use SQS with an appropriate visibility timeout and DLQ, and make publication idempotent with a conditional write keyed by job ID.

## Q07 · Regional disaster

A transactional application requires recovery in another Region within 30 minutes,
with at most five minutes of data loss. A drill shows that asynchronous replication
usually lags by less than one minute and that target capacity provisioned after an
incident takes 45 minutes. Which design is the best starting point, subject to
testing and monitoring?

- A. Keep a scaled-down working stack in the secondary Region with continuous replication, monitor lag and test promotion, scaling, and traffic failover.
- B. Take nightly backups and restore them in the secondary Region after declaration.
- C. Use Multi-AZ only in the primary Region and assume that it covers regional failures.
- D. Deploy the secondary stack only after the outage and accept the usual 45-minute provisioning time.

## Q08 · Reporting saturates the writer

Read-only reporting puts sustained CPU pressure on an RDS PostgreSQL writer.
Reports tolerate replication lag; checkout needs the writer to remain available
during an AZ failure. The team already has an RDS Multi-AZ DB instance deployment
(not a Multi-AZ DB cluster). What should it change?

- A. Point reporting to the synchronous Multi-AZ standby.
- B. Replace the Multi-AZ standby with nightly backups and put reporting on the writer.
- C. Add an RDS read replica for reports, monitor replica lag, and keep the writer in Multi-AZ.
- D. Add RDS Proxy and expect it to move reporting queries off the writer.

## Q09 · Spiky key-value reads

A session-state service already uses DynamoDB on-demand capacity. Traffic peaks
are unpredictable, reads are highly repetitive, and the team needs microsecond
responses for cache hits with minimal application changes. Reads are eventually
consistent. Which change best fits?

- A. Migrate to an RDS PostgreSQL writer only.
- B. Put DynamoDB Accelerator (DAX) in front of the table and use the DAX client.
- C. Query DynamoDB with Scan for each read to increase parallelism.
- D. Move the sessions to S3 Glacier Flexible Retrieval.

## Q10 · Scanning too much data

An Athena workload on S3 scans years of CSV events even though almost every
query filters by day and selects four columns. The team must keep SQL access and
has no need for second-by-second ingestion. Which change most directly reduces
scanned bytes? Choose TWO.

- A. Convert CSV to compressed Parquet.
- B. Use larger EC2 worker instances to run the same Athena queries.
- C. Partition the dataset by event date and apply predicates to the partition key.
- D. Keep the CSV layout and add a NAT gateway.
- E. Increase the number of tiny CSV files per day.

## Q11 · NAT bill

Workers in a VPC send large amounts of traffic to S3 in the same Region. They
use a NAT gateway only for this S3 traffic. Which design removes the NAT
processing charge for this traffic and adds no hourly endpoint fee?

- A. Keep the NAT gateway and add more public subnets.
- B. Replace the NAT gateway with an S3 interface endpoint and expect no hourly charge.
- C. Assign public IP addresses to the private workers.
- D. Route traffic through an S3 gateway endpoint and remove the NAT gateway once no other workload needs it.

## Q12 · Baseline and interruptions

A fleet continuously runs a steady baseline of stateless services and also
runs large restartable batch jobs. Historic monitoring establishes the baseline;
the company is willing to commit for one year and batch jobs tolerate interruptions.
What combination is most cost-effective among these choices?

- A. Cover the measured baseline with a suitable Savings Plan and run restartable batch capacity on Spot.
- B. Use Spot for the whole baseline with no On-Demand fallback.
- C. Make a one-year commitment sized for the maximum observed peak.
- D. Use On-Demand for all capacity indefinitely despite the measured baseline and willingness to commit.

## Desafios abertos · 15 minutos por caso

### C1 · App de atendimento durante uma falha

Um app de atendimento usa PostgreSQL. A API precisa resistir à perda de uma AZ sem
intervenção manual. O relatório lê bastante e tolera 60 segundos de atraso;
checkout exige leitura consistente após a própria escrita. As imagens são privadas
na origem. A equipe tem orçamento para um banco de produção com standby;
aprovar uma réplica extra depende de medição.

Desenhe a primeira versão e diga: como o app atravessa a falha, para onde vão
as leituras de checkout e de relatório, como imagens são entregues e qual
métrica dispararia a compra de uma réplica. O que mudaria se a falha fosse
regional?

### C2 · Eventos de produto sem duplicar KPIs

Um aplicativo manda até 50 mil eventos/min no pico. A operação quer indicadores
a cada cinco minutos, mas aceita que uma falha temporária atrase o painel.
Eventos podem chegar repetidos ou fora de ordem. A equipe quer reprocessar
sete dias e não pode expor dados identificáveis em relatórios.

Desenhe ingestão, buffer, armazenamento bruto e publicação de KPIs. Especifique
chave e janela de deduplicação, como lida com atrasos, o que monitora e como
provaria que o replay não inflou totais. Compare fila com stream. Indique o que
mudaria se o requisito passasse para latência abaixo de dez segundos.
