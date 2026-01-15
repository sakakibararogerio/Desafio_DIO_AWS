# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 15/01/2026
Empresa: Abstergo Industries 
Responsável: Rogério Sakakibara

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries, realizado por Rogério Sakakibara. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar diminuição de custos imediatos.

## Descrição do Projeto
O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas do projeto:

#### Etapa 1: 
- Amazon S3 (Simple Storage Service)
- Esta ferramenta será utilizada para armazenamento de dados escalável e de baixo custo.
- A Abstergo Industries mantém grandes volumes de documentos, como:
	- Notas fiscais eletrônicas
	- Relatórios de vendas
	- Arquivos de integração com parceiros
	- Backups de sistemas

Com a implementação do Amazon S3, esses dados passam a ser armazenados em um serviço altamente durável, eliminando a necessidade de servidores locais e soluçãoes de backups físicas.

Principal ganho da empresa é a redução de custos com servidores de arquivos, backup e manutenção de hardware.


#### Etapa 2: 
- Amazon EC2 com Auto Scaling
- Otimização de custos de processamento e escalabilidade sob demanda.
- Os sistemas da Abstergo apresentam picos de uso em períodos específicos, como:
	- Fechamento de pedidos
	- Promoções
	- Integrações com grandes redes de farmácias

Com a implementação do Amazon EC2 integrado ao Auto Scaling, a infraestrutura passa a:

Aumentar recursos automaticamente em períodos de alta demanda
Reduzir ou desligar instâncias em períodos de baixa utilização
Isso elimina o custo de manter servidores superdimensionados funcionando 24/7 sem necessidade.

Principal ganho, é que Pago apenas pelos recursos utilizados, reduzindo desperdício de capacidade computacional.

#### Etapa 3: 
- AWS Lambda
- Execução de código sem necessidade de servidores (serverless).
- A Abstergo possui diversos processos automatizados, como:
	- Validação de pedidos
	- Integração entre sistemas parceiros
	- Processamento de eventos e notificações

Com o AWS Lambda, essas rotinas passam a ser executadas somente quando acionadas, sem a necessidade de manter servidores ativos.

Principal ganho com esta fncionalidade será a eliminação total de custos com servidores ociosos, pagando apenas pelo tempo real de execução do código.


## Conclusão
A implementação das dos serviços Amazon S3, Amazon EC2 com Auto Scaling e AWS na empresa Abstergo Industries, tem como principal resultado esperado a redução imediata de custos operacionais, aliada à maior flexibilidade, escalabilidade e segurança da infraestrutura de TI. Além da redução de gastos com hardware, energia e manutenção, a empresa passa a contar com uma arquitetura moderna, preparada para crescimento e integração com múltiplos parceiros do setor farmacêutico. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias que possam melhorar ainda mais os processos da empresa.


Assinatura do Responsável pelo Projeto:

Rogério Sakakibara