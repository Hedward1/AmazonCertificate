# Gabarito comentado | Arquitetura aplicada

Abra só depois de [responder ao questionário](Questionario.md). Nas questões de
múltipla resposta, o treino usa correção integral. Registre também os acertos
com baixa confiança e cite a restrição que tornou sua resposta melhor.

| Questão | Resposta | Domínio principal | Revisar |
|---|---|---|---|
| Q01 | B | D1 · 1.1 | B02/B03: IAM roles e EC2 |
| Q02 | C + D | D1 · 1.3 | B12: S3 e CloudFront |
| Q03 | A + D | D1 · 1.2 | B20: observabilidade e auditoria |
| Q04 | C | D1 · 1.2 | B11/B22: S3 e VPC |
| Q05 | B | D2 · 2.2 | B06/B08: ALB e RDS |
| Q06 | D | D2 · 2.1 | B14/B17: filas e escritas condicionais |
| Q07 | A | D2 · 2.2 | B24: recuperação de desastre |
| Q08 | C | D3 · 3.3 | B08: desempenho de banco |
| Q09 | B | D3 · 3.3 | B17/B18: DynamoDB |
| Q10 | A + C | D3 · 3.5 | B19: analytics |
| Q11 | D | D4 · 4.4 | B22/B24: custo de rede |
| Q12 | A | D4 · 4.2 | B03/B25: opções de compra |

## Por que as alternativas caem

1. **B:** instance profile disponibiliza credenciais temporárias da role e a policy limita os objetos. A e C mantêm segredos de longo prazo e sua gestão; criptografar o armazenamento da chave não elimina a chave. D confia no aplicativo para conter uma permissão que a infraestrutura já poderia limitar.
2. **C + D:** OAC autentica o acesso do CloudFront ao bucket; a bucket policy vincula a permissão à distribuição. A usa website endpoint, que não aceita OAC. B não é necessária. E protege o caminho do CloudFront, mas deixa o S3 aberto por fora.
3. **A + D:** métrica responde “o sistema está lento?” e CloudTrail responde “quem fez a chamada?”. B vê fluxos de rede, não o autor da mudança de configuração. C trata custos. E registra requisições de distribuição, não a chamada de gerenciamento do EC2.
4. **C:** rota e autorização resolvem problemas independentes. A não cria caminho de rede. B viola a restrição. D confunde conectividade com permissão; uma endpoint policy pode complementar, mas não substitui a modelagem da identidade e da política do recurso.
5. **B:** redundância cobre tanto a API quanto o banco; a aplicação precisa reconectar após o failover. A mantém pontos únicos de falha. C requer restauração. D exige promoção manual e também não recupera a camada da API.
6. **D:** a escrita condicional é a fronteira da publicação e impede um segundo resultado para a mesma chave. A pode amplificar redelivery durante processamento normal. B ignora a entrega pelo menos uma vez do SQS Standard. C perde trabalho se o processamento falhar.
7. **A:** warm standby reduz o que resta no caminho crítico. A replicação assíncrona tem lag variável: monitore e teste, não declare RPO garantido. B viola o RPO. C não cobre falha regional. D já parte de 45 minutos para um RTO de 30. Meça também o tempo de promoção, reconexão e mudança de tráfego.
8. **C:** réplica assíncrona é adequada para leituras que toleram atraso, sem abrir mão do failover. A é impossível no tipo de implantação descrito. B sacrifica disponibilidade e mantém a carga. D pode reduzir pressão de conexões, mas não cria capacidade de leitura por si só.
9. **B:** DAX atende ao padrão de leitura repetitiva e eventualmente consistente. A muda a arquitetura sem atender ao requisito de cache. C piora o padrão de acesso. D é armazenamento de arquivos de acesso infrequente, não serviço de sessão.
10. **A + C:** Parquet permite ler as colunas usadas; a partição por data permite pular partições fora do intervalo. B não altera bytes lidos pelo Athena. D não muda o dataset. E tende a elevar o overhead e não remove colunas da leitura.
11. **D:** o gateway endpoint atende S3 na VPC sem cobrança adicional pelo endpoint; o próprio S3 continua sujeito a tarifas aplicáveis. A não remove o caminho pelo NAT. B tem cobrança de endpoint. C muda a postura de rede e não resolve a rota privada pedida.
12. **A:** compromisso cobre a parcela previsível, Spot cobre o lote tolerante à interrupção. B coloca a disponibilidade do baseline em risco. C compra compromisso para capacidade que não é contínua. D perde a oportunidade de desconto que o enunciado permite.

## C1 · Resposta de referência

```mermaid
flowchart LR
    U[Usuário] --> ALB[ALB Multi-AZ]
    ALB --> AZ1[API privada AZ A]
    ALB --> AZ2[API privada AZ B]
    AZ1 --> W[(RDS writer)]
    AZ2 --> W
    W -. replicação síncrona .-> S[(Standby em outra AZ)]
    W -. se a carga justificar .-> R[(Read replica assíncrona)]
    U --> CF[CloudFront]
    CF -->|OAC| S3[(S3 privado)]
```

Use o endpoint do writer para escrita e leitura de checkout que exige consistência.
O standby da implantação Multi-AZ de instância não serve consultas. No início,
limite relatórios e meça CPU, latência de checkout e tempo de consulta nos horários
de pico. Se a carga de leitura for o gargalo comprovado, avalie a réplica; meça
replica lag e deixe explícito como suspender ou sinalizar o relatório quando
ultrapassar 60 s. Teste falha da AZ com carga sintética, confirmando health checks,
reconexão de clientes e transações que possam ser repetidas com segurança. Para
falha regional, defina RTO/RPO antes de escolher backup/restore, warm standby ou
outra topologia. Multi-AZ, por si só, não cobre perda da Região.

## C2 · Resposta de referência

```mermaid
flowchart LR
    A[App] --> I[Ingestão autenticada]
    I --> K[Kinesis Data Streams]
    K --> W[Processador de janelas]
    K --> S[(S3 bruto privado)]
    W --> C[(KPIs agregados)]
    S -. replay controlado .-> R[Reprocessamento]
    R -. substitui janela validada .-> C
```

Escolha stream quando vários consumidores precisam ler os mesmos eventos e
reler dentro de uma janela de retenção. SQS atende bem a distribuição de trabalho
para consumidores concorrentes; se usar fila, mantenha o bruto no S3 para replay.
Dimensione por bytes/s e distribuição das chaves, não apenas eventos/min: sem
o tamanho dos eventos e o padrão de partição você não tem capacidade suficiente
para estimar.

Use um identificador estável por evento (por exemplo, produto fictício + event_id,
se o identificador não for global) e timestamp do evento para janelas. Defina uma
tolerância inicial para atraso, valide com distribuição observada e encaminhe
atrasos além dela para correção. Para replay, recompute em saída separada,
compare contagens por janela e substitua o agregado de forma idempotente; evitar
incrementar o total de novo é mais importante que “entregar uma única vez”.
Retenha o bruto pelo período requerido, com acesso restrito e dados sintéticos
nos testes. Publique somente agregados sem identificadores para o time de análise.

Monitore idade do evento no consumidor, throttling, duplicados, eventos tardios
e frescor do painel. Valide com dados sintéticos que incluam dois eventos de
mesma chave, atraso além da tolerância e nova entrega depois de publicar.
Para latência abaixo de 10 s, renegocie janelas e use processamento contínuo
com entrega incremental; meça p95 de ponta a ponta e diga quando haverá revisão
dos números após chegadas tardias.

## Como pontuar os casos abertos

Atribua 0, 1 ou 2 em cada critério: requisitos e hipóteses; escolha da arquitetura
e rejeição de alternativa; comportamento sob falha/replay; acesso e privacidade;
teste, métrica e custo. Total de 10 por caso. Considere domínio demonstrado com
pelo menos 8/10, sem zero em falha/replay nem acesso/privacidade. Se não atingir,
reconstrua só a etapa fraca, depois mude uma restrição e refaça o raciocínio.

## Documentação AWS

- [Exam Guide SAA-C03](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/solutions-architect-associate-03.html)
- [S3 com acesso restrito pelo CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- [RDS Multi-AZ DB instance](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZSingleStandby.html)
- [Gateway endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html)
- [Desempenho de consultas no Athena](https://docs.aws.amazon.com/athena/latest/ug/performance-tuning.html)
