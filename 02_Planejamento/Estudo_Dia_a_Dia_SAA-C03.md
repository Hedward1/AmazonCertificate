# AWS SAA-C03 — Estudo dia a dia

A trilha prepara para o AWS Certified Solutions Architect – Associate. São **25 dias de conteúdo e 7 de consolidação**, em português com termos da prova em inglês. Comece pelo primeiro bloco pendente e use as datas reais de estudo para marcar as suas revisões. Quem já começou pode fazer a [sessão de retomada](Retomada_SAA-C03.md).

Cada dia reúne explicação inicial, capítulo completo com exemplos e checkpoint, prática, questões, gabarito e registro. As demonstrações da Udemy ficam disponíveis no [roteiro complementar](Roteiro_de_Aulas_por_Dia_SAA-C03.md).

## Como organizar uma sessão

| Etapa | Até 3 horas | Em sessões curtas |
|---|---:|---|
| Recuperar o conteúdo de D+2/D+7 e ler teoria | 60 min | Sessão 1. Leia a explicação do dia e o capítulo. Explique os termos sem consulta. |
| Tomar uma decisão e praticar | 60 min | Sessão 2. Resolva o checkpoint, abra a resposta e faça o laboratório ou diagrama. |
| Resolver, corrigir e registrar | 60 min | Sessão 3. Faça as dez questões, corrija e anote os erros. |

Os tempos são referências. Um laboratório maior pode ocupar uma sessão própria. Antes de criar recursos, confira conta, região, permissões e custo conforme o laboratório. Se a conta ou o orçamento estiver indisponível, faça a versão em papel abaixo e registre a execução prática como pendente quando o laboratório exigir validação na AWS.

**Prática em papel.** Desenhe a arquitetura ou liste os comandos que executaria. Para cada etapa, escreva o resultado esperado, a evidência que confirmaria o resultado e o que investigaria se falhasse. Finalize com a lista de cleanup. Nos laboratórios somente leitura, registre quais dados observaria e mantenha o ambiente intacto.

**Regra de avanço.** Defenda a decisão em voz alta, entregue a evidência do dia e busque ao menos 8/10 nas questões autorais, observando também os requisitos do checklist do bloco. Se ficar abaixo, reveja somente o conceito que causou o erro, explique uma variação do cenário e refaça as questões erradas em outra sessão. Registre acertos por palpite no [Caderno de Erros](../04_Questoes_e_Revisoes/Caderno_de_Erros_SAA-C03.md).

**Revisões.** Dois dias após concluir o estudo inicial, recupere a regra sem consulta. Sete dias depois, resolva o cenário do checklist sem ler previamente o capítulo. Exemplo de agenda. Se você concluiu o bloco em uma segunda-feira, faça D+2 na quarta e D+7 na segunda seguinte. Em cada revisão, marque o que acertou, a confiança e o que precisará revisar de novo.

**Leia questões em inglês pelo requisito.** Circule expressões como *must*, *least operational overhead*, *most cost-effective* e *near real time*. Primeiro descarte opções que violam a exigência. Depois compare custo e operação entre as opções restantes. Responda na mesma lógica mesmo que estude a teoria em português.

[Fundamentos e computação](#fundamentos-e-computação) · [Bancos e entrega](#bancos-armazenamento-e-entrega) · [Eventos e dados](#eventos-serverless-e-dados) · [Segurança e operações](#segurança-rede-e-operações) · [Consolidação](#consolidação)

## Fundamentos e computação

### Dia 01 — Infraestrutura global e IAM

**O que você vai entender.** Uma Region reúne zonas de disponibilidade. Uma AZ define um limite de falha para recursos como subnets e volumes EBS. Para tolerar a perda de uma AZ, distribua a aplicação e suas dependências por zonas diferentes. No IAM, autenticação identifica quem faz a chamada e autorização determina o que essa identidade pode fazer.

**Leitura.** Estude o [capítulo B01](../03_Guia_do_Estudante/Capitulos/B01_Infraestrutura_Global_Responsabilidade_e_IAM.md) e resolva o checkpoint antes de expandir a resposta.

**Prática.** Desenhe uma Region com duas AZs. Faça o laboratório da conta e registre as verificações de MFA, identidade diária e alertas de custo. Siga o [laboratório B01](../05_Laboratorios/LAB_B01_Seguranca_da_Conta_IAM.md).

**Entrega do dia.** Justifique as responsabilidades em uma EC2 e em um bucket S3. Mostre onde um Deny explícito mudaria o resultado.

[Questões](../04_Questoes_e_Revisoes/Blocos/B01_Questoes.md) · [Gabarito comentado](../04_Questoes_e_Revisoes/Blocos/B01_Gabarito.md) · [Checklist e D+2/D+7](../06_Progresso/B01_Checklist_e_Revisoes.md)

### Dia 02 — CLI, roles, EC2 e security groups

**O que você vai entender.** O profile da CLI seleciona as credenciais e a Region seleciona o endpoint regional. Uma aplicação em EC2 pode usar credenciais temporárias por instance profile. A trust policy determina quem pode assumir a role e a permissions policy define as ações autorizadas. Security groups controlam tráfego e acompanham o estado das conexões.

**Leitura.** Estude o [capítulo B02](../03_Guia_do_Estudante/Capitulos/B02_IAM_Aplicado_CLI_EC2_e_Security_Groups.md) e resolva o checkpoint antes de expandir a resposta.

**Prática.** Confira localmente a identidade com STS e desenhe o caminho de uma aplicação EC2 lendo um prefixo privado no S3. Indique quem assume a role, o ARN do objeto e a origem do tráfego que deve ser permitido. Siga o [laboratório B02](../05_Laboratorios/LAB_B02_CLI_Roles_e_Auditoria_IAM.md).

**Entrega do dia.** Explique por que uma conexão de rede bem-sucedida pode retornar AccessDenied. Distinga `iam:PassRole` de `sts:AssumeRole`.

[Questões](../04_Questoes_e_Revisoes/Blocos/B02_Questoes.md) · [Gabarito comentado](../04_Questoes_e_Revisoes/Blocos/B02_Gabarito.md) · [Checklist e D+2/D+7](../06_Progresso/B02_Checklist_e_Revisoes.md)

### Dia 03 — Acesso ao EC2 e opções de compra

**O que você vai entender.** Separe administração da máquina, identidade da aplicação e custo de capacidade. Session Manager permite operar sem abrir portas administrativas quando seus pré-requisitos estão presentes. Spot aceita interrupções. On-Demand acomoda demanda sem compromisso e Savings Plans dão desconto mediante compromisso de uso elegível.

**Leitura.** Estude o [capítulo B03](../03_Guia_do_Estudante/Capitulos/B03_Conexao_EC2_Roles_e_Modelos_de_Compra.md) e resolva o checkpoint antes de expandir a resposta.

**Prática.** Siga o laboratório da primeira EC2 dentro do limite indicado. Valide HTTP, identifique a role e registre o cleanup. Sem conta ou orçamento, desenhe os caminhos de acesso e descreva as verificações de remoção previstas no lab. Siga o [laboratório B03](../05_Laboratorios/LAB_B03_EC2_Web_Role_e_Cleanup.md).

**Entrega do dia.** Compare um lote com checkpoint e uma API crítica. Justifique a compra e registre como você verificaria volumes, IPv4 e outros resíduos após terminar a instância.

[Questões](../04_Questoes_e_Revisoes/Blocos/B03_Questoes.md) · [Gabarito comentado](../04_Questoes_e_Revisoes/Blocos/B03_Gabarito.md) · [Checklist e D+2/D+7](../06_Progresso/B03_Checklist_e_Revisoes.md)

### Dia 04 — IPs, ENI, snapshots e AMIs

**O que você vai entender.** ENI é a interface virtual da instância. EBS oferece armazenamento de bloco por AZ. Snapshot guarda um ponto de recuperação do volume, e uma AMI fornece os elementos para lançar instâncias com uma configuração pré-definida.

**Leitura.** Estude o [capítulo B04](../03_Guia_do_Estudante/Capitulos/B04_IPs_ENI_Placement_Hibernation_EBS_Snapshots_e_AMI.md) e resolva o checkpoint antes de expandir a resposta.

**Prática.** Faça o inventário somente leitura. Em uma tabela, anote o que acontece com IPv4 público automático, Elastic IP e EBS quando a instância para ou termina. Considere a configuração DeleteOnTermination. Siga o [laboratório B04](../05_Laboratorios/LAB_B04_Inventario_EC2_ENI_EBS_e_AMI.md).

**Entrega do dia.** Escreva o procedimento conceitual para restaurar o volume em outra AZ. Separe restauração de dados de criação de uma nova imagem da máquina.

[Questões](../04_Questoes_e_Revisoes/Blocos/B04_Questoes.md) · [Gabarito comentado](../04_Questoes_e_Revisoes/Blocos/B04_Gabarito.md) · [Checklist e D+2/D+7](../06_Progresso/B04_Checklist_e_Revisoes.md)

### Dia 05 — EBS, instance store e EFS

**O que você vai entender.** Comece pela interface. EBS apresenta blocos para a instância, instance store fornece espaço local efêmero e EFS Regional oferece um sistema de arquivos NFS compartilhável entre AZs.

**Leitura.** Estude o [capítulo B05](../03_Guia_do_Estudante/Capitulos/B05_EBS_Instance_Store_EFS_e_Fundamentos_de_HA.md) e resolva o checkpoint antes de expandir a resposta.

**Prática.** Siga o laboratório de snapshot e restauração dentro do orçamento, ou descreva a sequência com os estados esperados do volume e snapshot. Desenhe um sistema Linux que compartilha arquivos entre duas AZs. Siga o [laboratório B05](../05_Laboratorios/LAB_B05_EBS_Snapshot_Restore_e_Projeto_EFS.md).

**Entrega do dia.** Escolha armazenamento para um banco com disco por nó, um diretório POSIX compartilhado e arquivos temporários descartáveis. Justifique interface, escopo e persistência.

[Questões](../04_Questoes_e_Revisoes/Blocos/B05_Questoes.md) · [Gabarito comentado](../04_Questoes_e_Revisoes/Blocos/B05_Gabarito.md) · [Checklist e D+2/D+7](../06_Progresso/B05_Checklist_e_Revisoes.md)

### Dia 06 — ALB, NLB e GWLB

**O que você vai entender.** O ALB pode decidir o destino usando metadados HTTP. O NLB atende fluxos de transporte, como TCP, e requisitos de endereço estático. O GWLB integra appliances de rede ao caminho do tráfego.

**Leitura.** Estude o [capítulo B06](../03_Guia_do_Estudante/Capitulos/B06_ALB_NLB_GWLB_Target_Groups_e_Cross_Zone.md) e resolva o checkpoint antes de expandir a resposta.

**Prática.** Desenhe listeners, target groups, dois grupos de subnets e health checks para um frontend HTTP e um serviço TCP. Simule a perda de um target em uma AZ. Siga o [laboratório B06](../05_Laboratorios/LAB_B06_Projeto_ALB_NLB_GWLB_Multi_AZ.md).

**Entrega do dia.** Aponte onde se decide o roteamento por URL e explique como targets saudáveis e a configuração cross-zone afetam a distribuição.

[Questões](../04_Questoes_e_Revisoes/Blocos/B06_Questoes.md) · [Gabarito comentado](../04_Questoes_e_Revisoes/Blocos/B06_Gabarito.md) · [Checklist e D+2/D+7](../06_Progresso/B06_Checklist_e_Revisoes.md)

### Dia 07 — TLS, health checks e Auto Scaling

**O que você vai entender.** O listener HTTPS recebe o certificado. O target group verifica a saúde dos destinos. O Auto Scaling repõe e dimensiona capacidade, e o deregistration delay dá tempo para requisições em andamento terminarem dentro do limite configurado.

**Leitura.** Estude o [capítulo B07](../03_Guia_do_Estudante/Capitulos/B07_TLS_ACM_Deregistration_e_Auto_Scaling.md) e resolva o checkpoint antes de expandir a resposta.

**Prática.** Modele aumento de carga, perda de uma instância e scale-in como três eventos separados. Indique quando a instância fica pronta para receber tráfego e como a aplicação encerra requisições. Siga o [laboratório B07](../05_Laboratorios/LAB_B07_Simulacao_ALB_ASG_e_Eventos_de_Escala.md).

**Entrega do dia.** Escreva a ordem dos eventos e identifique a ação que corrige um falso health check e a que reduz perda de requisições no scale-in.

[Questões](../04_Questoes_e_Revisoes/Blocos/B07_Questoes.md) · [Gabarito comentado](../04_Questoes_e_Revisoes/Blocos/B07_Gabarito.md) · [Checklist e D+2/D+7](../06_Progresso/B07_Checklist_e_Revisoes.md)

## Bancos, armazenamento e entrega

### Dia 08 — RDS, Aurora, RDS Proxy e cache

**O que você vai entender.** Failover, escala de leitura, reutilização de conexões e cache atacam gargalos diferentes. Uma réplica de leitura pode atender relatórios que aceitam atraso. RDS Proxy gerencia o pool de conexões e um cache exige uma política de invalidação.

**Leitura.** Estude o [capítulo B08](../03_Guia_do_Estudante/Capitulos/B08_RDS_Aurora_RDS_Proxy_e_ElastiCache.md) e resolva o checkpoint antes de expandir a resposta.

**Prática.** Desenhe um PostgreSQL privado com consumo por API e BI. Marque o caminho da escrita e escolha onde executar consultas que toleram replicação assíncrona. Guarde o desenho para comparar com o caso aberto do dia 12. Siga o [laboratório B08](../05_Laboratorios/LAB_B08_Projeto_RDS_Privado_Aurora_Proxy_e_Cache.md).

**Entrega do dia.** Para cada sintoma, aponte qual recurso você avaliaria e o que mediria para verificar se resolveu o gargalo.

[Questões](../04_Questoes_e_Revisoes/Blocos/B08_Questoes.md) · [Gabarito comentado](../04_Questoes_e_Revisoes/Blocos/B08_Gabarito.md) · [Checklist e D+2/D+7](../06_Progresso/B08_Checklist_e_Revisoes.md)

### Dia 09 — DNS, Route 53 e TTL

**O que você vai entender.** O resolvedor pode reutilizar respostas até expirar seu TTL. As regras do Route 53 determinam as respostas às consultas DNS. Em uma migração ponderada, caches influenciam o tráfego observado na aplicação.

**Leitura.** Estude o [capítulo B09](../03_Guia_do_Estudante/Capitulos/B09_DNS_Route53_Records_TTL_e_Routing.md) e resolva o checkpoint antes de expandir a resposta.

**Prática.** Use a observação DNS do laboratório. Compare registros A/AAAA, CNAME e alias em uma tabela que inclua o domínio raiz. Desenhe a sequência desde o cliente até o endpoint. Siga o [laboratório B09](../05_Laboratorios/LAB_B09_Observacao_DNS_e_Cenarios_Route53.md).

**Entrega do dia.** Explique por que alterar um registro hoje pode levar algum tempo para afetar um cliente e como observar a transição.

[Questões](../04_Questoes_e_Revisoes/Blocos/B09_Questoes.md) · [Gabarito comentado](../04_Questoes_e_Revisoes/Blocos/B09_Gabarito.md) · [Checklist e D+2/D+7](../06_Progresso/B09_Checklist_e_Revisoes.md)

### Dia 10 — Failover DNS, DNS híbrido e Beanstalk

**O que você vai entender.** Failover DNS redireciona novas resoluções segundo a saúde configurada. A disponibilidade real depende também de o destino secundário ter aplicação e dados utilizáveis. No DNS híbrido, o sentido da consulta define o endpoint Resolver necessário.

**Leitura.** Estude o [capítulo B10](../03_Guia_do_Estudante/Capitulos/B10_Route53_Avancado_Arquiteturas_Classicas_e_Beanstalk.md) e resolva o checkpoint antes de expandir a resposta.

**Prática.** Modele a perda de um endpoint primário. Depois desenhe uma consulta do datacenter para um nome privado da VPC e uma consulta da VPC a um domínio corporativo. Siga o [laboratório B10](../05_Laboratorios/LAB_B10_Failover_DNS_Hibrido_e_Beanstalk.md).

**Entrega do dia.** Liste a evidência que comprova a recuperação do usuário final e compare Resolver inbound e outbound.

[Questões](../04_Questoes_e_Revisoes/Blocos/B10_Questoes.md) · [Gabarito comentado](../04_Questoes_e_Revisoes/Blocos/B10_Gabarito.md) · [Checklist e D+2/D+7](../06_Progresso/B10_Checklist_e_Revisoes.md)

### Dia 11 — S3, versionamento, replicação e lifecycle

**O que você vai entender.** O objeto é lido pela chave, e versões distinguem gravações anteriores. Lifecycle pode fazer transições ou expirar versões. Replicação atende requisitos de cópia, com pré-requisitos e comportamento próprios.

**Leitura.** Estude o [capítulo B11](../03_Guia_do_Estudante/Capitulos/B11_S3_Seguranca_Versioning_Replication_Classes_e_Eventos.md) e resolva o checkpoint antes de expandir a resposta.

**Prática.** No laboratório, acompanhe duas gravações com a mesma chave e, depois, o marcador de exclusão. Verifique como recuperar a versão desejada e como listar versões antes do cleanup. Siga o [laboratório B11](../05_Laboratorios/LAB_B11_S3_Versioning_Lifecycle_e_Cleanup.md).

**Entrega do dia.** Documente recuperação, retenção e custo em três linhas. Aponte o risco de uma regra de expiração que remove versões antes do prazo de recuperação.

[Questões](../04_Questoes_e_Revisoes/Blocos/B11_Questoes.md) · [Gabarito comentado](../04_Questoes_e_Revisoes/Blocos/B11_Gabarito.md) · [Checklist e D+2/D+7](../06_Progresso/B11_Checklist_e_Revisoes.md)

### Dia 12 — Segurança do S3 e entrega global

**O que você vai entender.** CloudFront distribui e pode cachear conteúdo HTTP. Global Accelerator usa IPs estáticos e encaminhamento pela rede global para endpoints compatíveis. No S3, o acesso à origem, o acesso do usuário e o controle de chaves são decisões distintas.

**Leitura.** Estude o [capítulo B12](../03_Guia_do_Estudante/Capitulos/B12_S3_Seguranca_CloudFront_e_Global_Accelerator.md) e resolva o checkpoint antes de expandir a resposta.

**Prática.** Desenhe leitura protegida e upload direto em fluxos separados. Na origem S3 privada, marque o papel do OAC, da bucket policy e da criptografia. Faça o primeiro caso aberto do questionário aplicado. Siga o [laboratório B12](../05_Laboratorios/LAB_B12_S3_Presigned_URL_CORS_e_Arquitetura_Global.md).

**Entrega do dia.** Explique quando usar URL pré-assinada do S3, controle de acesso do CloudFront e SSE-KMS.

[Questões](../04_Questoes_e_Revisoes/Blocos/B12_Questoes.md) · [Gabarito comentado](../04_Questoes_e_Revisoes/Blocos/B12_Gabarito.md) · [Checklist e D+2/D+7](../06_Progresso/B12_Checklist_e_Revisoes.md)

### Dia 13 — Storage híbrido, FSx e transferência

**O que você vai entender.** A interface esperada pelo cliente restringe o destino. Para migração, converta capacidade de rede em volume útil dentro da janela e compare com o volume total. A partir daí avalie DataSync, Transfer Family, armazenamento híbrido e alternativas de transferência física disponíveis.

**Leitura.** Estude o [capítulo B13](../03_Guia_do_Estudante/Capitulos/B13_Storage_Hibrido_FSx_DataSync_Transfer_e_Snow.md) e resolva o checkpoint antes de expandir a resposta.

**Prática.** Estime o tempo de cópia do cenário do capítulo, deixando explícitas as unidades e uma margem de overhead. Esboce uma opção para acesso SMB e uma para transferência de objetos via SFTP. Siga o [laboratório B13](../05_Laboratorios/LAB_B13_Desenho_de_Migracao_e_Storage_Hibrido.md).

**Entrega do dia.** Entregue uma recomendação com destino, ferramenta de transferência, janela, validação de integridade e premissas.

[Questões](../04_Questoes_e_Revisoes/Blocos/B13_Questoes.md) · [Gabarito comentado](../04_Questoes_e_Revisoes/Blocos/B13_Gabarito.md) · [Checklist e D+2/D+7](../06_Progresso/B13_Checklist_e_Revisoes.md)

## Eventos, serverless e dados

### Dia 14 — SQS, SNS, fan-out e DLQ

**O que você vai entender.** A fila desacopla o ritmo do produtor do consumidor. SNS distribui uma publicação às assinaturas. Para trabalhos independentes, uma SQS por consumidor isola backlog, retentativas e falhas.

**Leitura.** Estude o [capítulo B14](../03_Guia_do_Estudante/Capitulos/B14_SQS_SNS_Desacoplamento_e_Fanout.md) e resolva o checkpoint antes de expandir a resposta.

**Prática.** Simule duas entregas da mesma mensagem, uma falha antes da exclusão e uma mensagem que chega à DLQ. Indique como o consumidor reconhece um pedido já processado. Siga o [laboratório B14](../05_Laboratorios/LAB_B14_SQS_SNS_Fanout_e_DLQ.md).

**Entrega do dia.** Mostre quando o visibility timeout volta a expor a mensagem e como evita duplicar efeitos no faturamento.

[Questões](../04_Questoes_e_Revisoes/Blocos/B14_Questoes.md) · [Gabarito comentado](../04_Questoes_e_Revisoes/Blocos/B14_Gabarito.md) · [Checklist e D+2/D+7](../06_Progresso/B14_Checklist_e_Revisoes.md)

### Dia 15 — Streaming, Amazon MQ e ECS

**O que você vai entender.** Streams retêm registros de acordo com a configuração e permitem que consumidores avancem em ritmos diferentes. Data Firehose facilita a entrega a destinos. Amazon MQ atende necessidades de compatibilidade com brokers suportados, e ECS organiza a execução de contêineres.

**Leitura.** Estude o [capítulo B15](../03_Guia_do_Estudante/Capitulos/B15_Streaming_Amazon_MQ_e_ECS.md) e resolva o checkpoint antes de expandir a resposta.

**Prática.** Modele entrada, retenção, consumidor e destino para dois fluxos, um com replay e outro com entrega periódica a um bucket. No cenário ECS, identifique task definition, task e service. Siga o [laboratório B15](../05_Laboratorios/LAB_B15_Streaming_e_Inspecao_ECS.md).

**Entrega do dia.** Explique onde fica o estado do processamento e quando a escolha muda se um produtor legado exigir compatibilidade com um broker.

[Questões](../04_Questoes_e_Revisoes/Blocos/B15_Questoes.md) · [Gabarito comentado](../04_Questoes_e_Revisoes/Blocos/B15_Gabarito.md) · [Checklist e D+2/D+7](../06_Progresso/B15_Checklist_e_Revisoes.md)

### Dia 16 — ECR, EKS, Lambda e concorrência

**O que você vai entender.** O ECR guarda imagens e o EKS gerencia Kubernetes. Para Lambda, reserved concurrency estabelece um limite e separa capacidade, enquanto provisioned concurrency e SnapStart tratam a inicialização com mecanismos e requisitos diferentes.

**Leitura.** Estude o [capítulo B16](../03_Guia_do_Estudante/Capitulos/B16_ECR_EKS_Lambda_Concurrency_SnapStart_e_Edge.md) e resolva o checkpoint antes de expandir a resposta.

**Prática.** No laboratório mínimo, invoque a função e relacione o identificador da execução aos logs. Em papel, dimensione duas funções que disputam a concorrência e indique o que acontece quando uma é limitada. Siga o [laboratório B16](../05_Laboratorios/LAB_B16_Lambda_Minima_Logs_e_Cleanup.md).

**Entrega do dia.** Explique como mediria throttling e latência de inicialização separadamente. Confira o cleanup do grupo de logs se o laboratório tiver sido executado.

[Questões](../04_Questoes_e_Revisoes/Blocos/B16_Questoes.md) · [Gabarito comentado](../04_Questoes_e_Revisoes/Blocos/B16_Gabarito.md) · [Checklist e D+2/D+7](../06_Progresso/B16_Checklist_e_Revisoes.md)

### Dia 17 — API serverless, DynamoDB e orquestração

**O que você vai entender.** Comece pelo contrato da API e pelos padrões de leitura e escrita. O DynamoDB depende de chaves adequadas para distribuir carga e consultar intervalos. Step Functions coordena estados e Cognito atende cenários de identidade dos usuários.

**Leitura.** Estude o [capítulo B17](../03_Guia_do_Estudante/Capitulos/B17_Serverless_VPC_DynamoDB_API_Gateway_Step_Functions_e_Cognito.md) e resolva o checkpoint antes de expandir a resposta.

**Prática.** Siga a mini-API ou desenhe request, autenticação, função e escrita. Modele a consulta por entidade e data. Repita a análise para uma entidade com tráfego desproporcional. Siga o [laboratório B17](../05_Laboratorios/LAB_B17_API_Serverless_Lambda_DynamoDB.md).

**Entrega do dia.** Entregue o desenho da chave e explique como uma gravação repetida é tratada. Indique quem autentica o usuário e qual role autoriza a função.

[Questões](../04_Questoes_e_Revisoes/Blocos/B17_Questoes.md) · [Gabarito comentado](../04_Questoes_e_Revisoes/Blocos/B17_Gabarito.md) · [Checklist e D+2/D+7](../06_Progresso/B17_Checklist_e_Revisoes.md)

### Dia 18 — Escolha de bancos e fundamentos de analytics

**O que você vai entender.** Modele consultas, latência, consistência e integridade antes de escolher o banco. Um banco relacional atende operações com relações e transações, enquanto Athena consulta arquivos no S3 sem manter um banco transacional para esse histórico.

**Leitura.** Estude o [capítulo B18](../03_Guia_do_Estudante/Capitulos/B18_Arquiteturas_Serverless_Bancos_e_Analytics.md) e resolva o checkpoint antes de expandir a resposta.

**Prática.** Crie uma matriz com pedidos, busca textual, cache e relatório sobre arquivos. Em cada linha, anote consulta principal, serviço considerado e trade-off. Siga o [laboratório B18](../05_Laboratorios/LAB_B18_Arquitetura_Serverless_e_Matriz_de_Bancos.md).

**Entrega do dia.** Defenda quatro escolhas com base nos acessos e diga qual requisito faria você mudar uma delas.

[Questões](../04_Questoes_e_Revisoes/Blocos/B18_Questoes.md) · [Gabarito comentado](../04_Questoes_e_Revisoes/Blocos/B18_Gabarito.md) · [Checklist e D+2/D+7](../06_Progresso/B18_Checklist_e_Revisoes.md)

### Dia 19 — Pipeline de analytics, streaming e ML

**O que você vai entender.** Em um fluxo de dados, ingestão recebe, transformação limpa, catálogo descreve, consulta lê e BI apresenta. Separar etapas ajuda a localizar gargalos. Para dados em Parquet, projeção de colunas e filtros em partições podem reduzir leitura em Athena.

**Leitura.** Estude o [capítulo B19](../03_Guia_do_Estudante/Capitulos/B19_Analytics_Streaming_e_Machine_Learning.md) e resolva o checkpoint antes de expandir a resposta.

**Prática.** Desenhe um pipeline de vendas com S3, Glue e Athena. Escolha uma partição a partir de um filtro real e compare um fluxo por lotes com outro mais próximo do tempo real. Faça o segundo caso aberto do questionário aplicado. Siga o [laboratório B19](../05_Laboratorios/LAB_B19_Pipeline_Analytics_e_ML_Read_Only.md).

**Entrega do dia.** Entregue um diagrama com SLA de atualização, ponto de reprocessamento e medida de custo. Explique onde entraria um modelo de ML, caso a previsão passe a ser requisito.

[Questões](../04_Questoes_e_Revisoes/Blocos/B19_Questoes.md) · [Gabarito comentado](../04_Questoes_e_Revisoes/Blocos/B19_Gabarito.md) · [Checklist e D+2/D+7](../06_Progresso/B19_Checklist_e_Revisoes.md)

## Segurança, rede e operações

### Dia 20 — CloudWatch, CloudTrail, Config e Organizations

**O que você vai entender.** CloudWatch ajuda a observar comportamento. CloudTrail registra eventos conforme a configuração aplicável. AWS Config acompanha configurações dos recursos gravados. Organizations organiza contas e ajuda a aplicar controles consistentes.

**Leitura.** Estude o [capítulo B20](../03_Guia_do_Estudante/Capitulos/B20_Observabilidade_Auditoria_Config_e_Organizations.md) e resolva o checkpoint antes de expandir a resposta.

**Prática.** Monte uma linha do tempo de incidente com métrica, chamada de API e mudança de configuração. Selecione que evidência obter em cada serviço e marque pontos cegos. Siga o [laboratório B20](../05_Laboratorios/LAB_B20_CloudWatch_CloudTrail_e_Config_Read_Only.md).

**Entrega do dia.** Explique como você investigaria uma alteração que ocorreu antes de habilitar a gravação no Config.

[Questões](../04_Questoes_e_Revisoes/Blocos/B20_Questoes.md) · [Gabarito comentado](../04_Questoes_e_Revisoes/Blocos/B20_Gabarito.md) · [Checklist e D+2/D+7](../06_Progresso/B20_Checklist_e_Revisoes.md)

### Dia 21 — SCP, KMS, policies e parâmetros

**O que você vai entender.** A autorização efetiva depende das policies aplicáveis à operação. SCP limita o que pode ser permitido na organização. Acesso a dados criptografados com uma KMS key exige avaliar separadamente a permissão sobre os dados e sobre a chave.

**Leitura.** Estude o [capítulo B21](../03_Guia_do_Estudante/Capitulos/B21_Organizations_IAM_Avancado_KMS_e_Parameter_Store.md) e resolva o checkpoint antes de expandir a resposta.

**Prática.** No laboratório, avalie três solicitações com Action, Resource e contexto. Use um exemplo de acesso S3 com SSE-KMS para identificar a camada que falhou. Siga o [laboratório B21](../05_Laboratorios/LAB_B21_Avaliacao_de_Politicas_KMS_e_Parameter_Store.md).

**Entrega do dia.** Entregue uma tabela com principal, política relevante e resultado. Explique quando usar parâmetro de configuração e quando o segredo precisa de rotação gerenciada.

[Questões](../04_Questoes_e_Revisoes/Blocos/B21_Questoes.md) · [Gabarito comentado](../04_Questoes_e_Revisoes/Blocos/B21_Gabarito.md) · [Checklist e D+2/D+7](../06_Progresso/B21_Checklist_e_Revisoes.md)

### Dia 22 — VPC, segredos e proteção de aplicação

**O que você vai entender.** Subnets pertencem a uma AZ e usam route tables. O caminho do pacote e a autorização do serviço são avaliados em camadas diferentes. WAF filtra requisições de aplicação em integrações suportadas e Secrets Manager armazena e pode rotacionar segredos.

**Leitura.** Estude o [capítulo B22](../03_Guia_do_Estudante/Capitulos/B22_Segredos_Protecao_de_Aplicacoes_e_Fundamentos_VPC.md) e resolva o checkpoint antes de expandir a resposta.

**Prática.** Desenhe VPC pública e privada conforme o laboratório. Trace cliente → ALB → aplicação → S3 e indique routes, security groups e autorização na API. Avalie o gateway endpoint do S3. Siga o [laboratório B22](../05_Laboratorios/LAB_B22_VPC_Publica_Privada_sem_NAT_Gateway.md).

**Entrega do dia.** Explique onde um WAF atuaria e como uma aplicação na subnet privada recuperaria um segredo sem colocá-lo no código.

[Questões](../04_Questoes_e_Revisoes/Blocos/B22_Questoes.md) · [Gabarito comentado](../04_Questoes_e_Revisoes/Blocos/B22_Gabarito.md) · [Checklist e D+2/D+7](../06_Progresso/B22_Checklist_e_Revisoes.md)

### Dia 23 — Conectividade híbrida e redes avançadas

**O que você vai entender.** Peering conecta duas VPCs sem transitividade. Transit Gateway agrega conexões com roteamento e segmentação. PrivateLink publica acesso a um serviço específico. VPN e Direct Connect respondem a requisitos distintos de conectividade híbrida.

**Leitura.** Estude o [capítulo B23](../03_Guia_do_Estudante/Capitulos/B23_Redes_Avancadas_e_Conectividade_Hibrida.md) e resolva o checkpoint antes de expandir a resposta.

**Prática.** Modele três VPCs, uma API a ser compartilhada e um datacenter. Marque CIDRs, destinos, conectividade de retorno e quais redes devem permanecer isoladas. Siga o [laboratório B23](../05_Laboratorios/LAB_B23_Roteamento_VPC_e_Hibrido_em_Diagrama.md).

**Entrega do dia.** Escolha um mecanismo para cada caminho. Identifique onde sobreposição de CIDR ou falta de uma rota de volta mudaria a decisão.

[Questões](../04_Questoes_e_Revisoes/Blocos/B23_Questoes.md) · [Gabarito comentado](../04_Questoes_e_Revisoes/Blocos/B23_Gabarito.md) · [Checklist e D+2/D+7](../06_Progresso/B23_Checklist_e_Revisoes.md)

### Dia 24 — Disaster recovery, migração e custo de rede

**O que você vai entender.** RPO expressa perda tolerada de dados e RTO expressa tempo tolerado para restaurar. Backups, replicação e capacidade de recuperação determinam o que é possível cumprir. O custo deve incluir infraestrutura em espera, transferência e tempo de operação.

**Leitura.** Estude o [capítulo B24](../03_Guia_do_Estudante/Capitulos/B24_Custos_de_Rede_DR_Migracao_e_Arquiteturas_Integradas.md) e resolva o checkpoint antes de expandir a resposta.

**Prática.** Monte uma linha do tempo de failover, restaure conceitualmente um ponto anterior e enumere as etapas de validação dos dados e do tráfego. Siga o [laboratório B24](../05_Laboratorios/LAB_B24_Estrategias_DR_e_Migracao_em_Diagrama.md).

**Entrega do dia.** Defenda uma estratégia para um RPO e RTO explícitos. Some detecção, recuperação e validação para verificar o RTO estimado.

[Questões](../04_Questoes_e_Revisoes/Blocos/B24_Questoes.md) · [Gabarito comentado](../04_Questoes_e_Revisoes/Blocos/B24_Gabarito.md) · [Checklist e D+2/D+7](../06_Progresso/B24_Checklist_e_Revisoes.md)

### Dia 25 — CloudFormation, custos e Well-Architected

**O que você vai entender.** CloudFormation descreve recursos e dependências da infraestrutura. Cost Explorer ajuda a localizar consumo e AWS Budgets emite alertas. Well-Architected orienta decisões entre segurança, confiabilidade, desempenho, custo, operação e sustentabilidade.

**Leitura.** Estude o [capítulo B25](../03_Guia_do_Estudante/Capitulos/B25_CloudFormation_Operacoes_Custos_e_Well_Architected.md) e resolva o checkpoint antes de expandir a resposta.

**Prática.** Faça a auditoria final de recursos do laboratório e relacione itens residuais ao respectivo tipo de uso faturado. Registre como uma mudança de infraestrutura, retenção ou alerta reduziria recorrência. Siga o [laboratório B25](../05_Laboratorios/LAB_B25_Auditoria_Final_de_Custos_e_Cleanup.md).

**Entrega do dia.** Apresente uma revisão em três colunas com evidência, ação e verificação. Termine agendando as revisões restantes e o primeiro simulado.

[Questões](../04_Questoes_e_Revisoes/Blocos/B25_Questoes.md) · [Gabarito comentado](../04_Questoes_e_Revisoes/Blocos/B25_Gabarito.md) · [Checklist e D+2/D+7](../06_Progresso/B25_Checklist_e_Revisoes.md)

## Consolidação

O formato padrão publicado pela AWS é de **65 questões em 130 minutos**, com escolha única e múltiplas respostas. Os relatórios autorais servem para medir evolução. A AWS usa escala de 100 a 1.000, com aprovação a partir de 720. Consulte o [formato oficial](https://aws.amazon.com/certification/certified-solutions-architect-associate/) e o [guia do exame](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/).

### Dia 26 — Diagnóstico pelos quatro domínios

1. Refaça as revisões vencidas e classifique erros em segurança (30%), resiliência (26%), desempenho (24%) ou custo (20%).
2. Retome os dois casos do [questionário aplicado](../04_Questoes_e_Revisoes/Casos/Questionario.md). Em cada um, indique o requisito que eliminou a alternativa mais próxima.
3. Entregue uma lista de lacunas com um bloco e uma ação por lacuna. Use a [matriz oficial do projeto](Matriz_Competencias_Oficiais_SAA-C03.csv) para localizar os tópicos.

### Dia 27 — SIM-A

1. Abra [SIM-A](../04_Questoes_e_Revisoes/Simulados/SIM-A/Questoes.md). Use até 130 minutos e resolva sem consulta.
2. Marque questões de baixa confiança, responda a todas e preencha o [relatório](../04_Questoes_e_Revisoes/Simulados/SIM-A/Relatorio.md).
3. Corrija com o [gabarito](../04_Questoes_e_Revisoes/Simulados/SIM-A/Gabarito.md) depois de registrar suas respostas. Entregue a pontuação geral, por domínio e a lista de chutes.

### Dia 28 — Corrigir o raciocínio do SIM-A

1. Revise erros e chutes. Para cada um, encontre a palavra decisiva em inglês e escreva a regra de escolha em uma frase.
2. Nos dois domínios mais fracos, consulte os capítulos ligados aos erros. Mude um requisito do enunciado e diga qual opção passaria a ser melhor.
3. Entregue três regras recuperadas sem consulta e feche as revisões D+2/D+7 pendentes.

### Dia 29 — SIM-B

1. Faça [SIM-B](../04_Questoes_e_Revisoes/Simulados/SIM-B/Questoes.md) com as mesmas condições do SIM-A. Controle o tempo em aproximadamente 35 minutos para a questão 20, 70 minutos para a 40 e 115 minutos para terminar a primeira passada.
2. Preencha o [relatório](../04_Questoes_e_Revisoes/Simulados/SIM-B/Relatorio.md), depois corrija com o [gabarito](../04_Questoes_e_Revisoes/Simulados/SIM-B/Gabarito.md).
3. Compare os resultados por domínio e procure erros do mesmo tipo em enunciados diferentes. Entregue as duas prioridades do dia 30.

### Dia 30 — Transferir para casos novos

1. Para cada uma das duas prioridades, desenhe a solução de memória com rede, identidade e fluxo de dados.
2. Em um desenho, introduza uma falha de AZ. No outro, imponha uma restrição de custo. Explique o que mudaria e como verificar.
3. Entregue duas decisões justificadas pelo requisito, uma métrica de validação por decisão e a correção dos erros ainda abertos.

### Dia 31 — SIM-C

1. Faça [SIM-C](../04_Questoes_e_Revisoes/Simulados/SIM-C/Questoes.md). Se a duração da sua prova estiver confirmada, reproduza suas condições de tempo.
2. Preencha o [relatório](../04_Questoes_e_Revisoes/Simulados/SIM-C/Relatorio.md) e abra o [gabarito](../04_Questoes_e_Revisoes/Simulados/SIM-C/Gabarito.md) após a tentativa.
3. Entregue a pontuação, desempenho por domínio e tempo da primeira passada. Separe acertos sustentados por uma justificativa de acertos por chute.

### Dia 32 — Prontidão e próximos blocos de revisão

1. Use como meta de treino **80% geral e 75% em cada domínio em duas tentativas inéditas consecutivas**. Considere também se consegue defender os casos e se tem erros críticos em aberto.
2. Se a meta faltar, priorize os domínios fracos, faça questões novas e valide novamente. Uma prova repetida mede a correção dos erros já conhecidos.
3. Revise idioma, ritmo e acomodação de exame na [trilha de retomada](Retomada_SAA-C03.md#idioma-e-ritmo-antes-de-agendar). Feche as revisões restantes nas datas reais e registre qual evidência sustentou sua decisão de agendar ou continuar praticando.
