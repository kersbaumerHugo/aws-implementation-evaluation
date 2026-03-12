# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

**Data:** 11/03/2026  
**Empresa:** Abstergo Industries  
**Responsável:** Hugo Kersbaumer Knupp

---

## Introdução

Este relatório apresenta o processo de implementação de três serviços AWS na Abstergo Industries, conduzido por Hugo Kersbaumer Knupp. O objetivo principal foi identificar e adotar soluções em nuvem que proporcionem redução imediata de custos operacionais, aumento de eficiência e escalabilidade, sem comprometer a segurança e a disponibilidade dos dados.

---

## Descrição do Projeto

O projeto foi estruturado em três etapas, cada uma focada em um serviço AWS com potencial comprovado de otimização de custos. A seguir, detalho cada etapa, o caso de uso, a estimativa de economia e exemplos práticos.

---

### Etapa 1: Amazon S3

- **Foco:** Armazenamento escalável e econômico de arquivos
- **Caso de uso:**  
  Substituição dos servidores locais de arquivos por buckets do Amazon S3 para armazenamento de documentos, backups e arquivos estáticos.

#### Cenário Anterior

- Manutenção de servidores físicos para armazenamento de arquivos (compra de hardware, energia, refrigeração, espaço físico, suporte técnico).
- Custos médios anuais estimados:  
  - Hardware e manutenção: **R$ 20.000**  
  - Energia e refrigeração: **R$ 3.000**  
  - Suporte técnico: **R$ 5.000**  
  - **Total anual:** **R$ 28.000**

#### Cenário com Amazon S3

- Custo do armazenamento S3 (estimativa para 2 TB):  
  - R$ 0,10/GB/mês x 2.000 GB x 12 meses ≈ **R$ 2.400/ano**  
  - Custos variáveis de transferência e requisições (estimados): **R$ 600/ano**  
  - **Total anual:** **R$ 3.000**

#### Economia estimada

**Redução de até 89%** nos custos de armazenamento, com eliminação de despesas de hardware, energia e suporte.

#### Exemplo prático

Empresas de médio porte que migraram para S3 relatam economia de até 80% em custos de armazenamento, além de maior segurança e disponibilidade dos dados.

---

### Etapa 2: AWS Lambda

- **Foco:** Execução de código sob demanda, sem necessidade de servidores dedicados
- **Caso de uso:**  
  Automatização do processamento de arquivos enviados ao S3 (ex: redimensionamento de imagens, validação de dados) por meio de funções Lambda.

#### Cenário Anterior

- Servidores dedicados rodando scripts 24/7 para processar arquivos.
- Custos médios anuais estimados:  
  - Servidor virtual dedicado: **R$ 2.400/ano**  
  - Energia e manutenção: **R$ 1.200/ano**  
  - **Total anual:** **R$ 3.600**

#### Cenário com AWS Lambda

- Lambda cobra apenas pelo tempo de execução.  
- Estimativa para 100.000 execuções/mês (funções simples):  
  - Gratuito até 1 milhão de execuções/mês  
  - Custo adicional: R$ 0,20 por 1 milhão de execuções  
  - **Total anual:** Praticamente zero para o volume estimado

#### Economia estimada

**Redução de até 100%** nos custos de processamento automatizado para o volume atual, além de escalabilidade automática sem necessidade de manutenção.

#### Exemplo prático

Startups e empresas de tecnologia que migraram para Lambda eliminaram custos com servidores ociosos e ganharam agilidade para escalar processos conforme a demanda.

---

### Etapa 3: Amazon RDS

- **Foco:** Gerenciamento de banco de dados relacional na nuvem
- **Caso de uso:**  
  Migração do banco de dados local para o Amazon RDS, aproveitando backup automático, alta disponibilidade e escalabilidade.

#### Cenário Anterior

- Servidor físico dedicado para banco de dados, licenças de software, backup manual.
- Custos médios anuais estimados:  
  - Hardware e manutenção: **R$ 15.000**  
  - Licença de banco de dados: **R$ 5.000**  
  - Backup e suporte: **R$ 3.000**  
  - **Total anual:** **R$ 23.000**

#### Cenário com Amazon RDS

- Instância db.t3.medium (2 vCPU, 4GB RAM) + 100GB de armazenamento:  
  - R$ 400/mês x 12 = **R$ 4.800**  
  - Backup incluso  
  - **Total anual:** **R$ 4.800**

#### Economia estimada

**Redução de até 79%** nos custos de banco de dados, com ganhos em segurança, backup automatizado e alta disponibilidade.

#### Exemplo prático

Empresas que migraram para RDS relatam redução significativa de custos e maior tranquilidade com backups automáticos e failover.

---

## Conclusão

A implementação dos serviços AWS na **Abstergo Industries** proporcionou uma redução significativa dos custos operacionais, eliminando despesas com hardware, energia, licenças e manutenção. Além da economia, a empresa ganhou em escalabilidade, segurança, automação e disponibilidade dos dados.

**Resumo da economia estimada:**
- Armazenamento: de **R$ 28.000** para **R$ 3.000/ano**
- Processamento automatizado: de **R$ 3.600** para praticamente zero
- Banco de dados: de **R$ 23.000** para **R$ 4.800/ano**

**Economia total potencial:**  
De **R$ 54.600** para **R$ 7.800/ano** (**redução de até 86%** nos custos diretos analisados)

Recomenda-se a continuidade da utilização das ferramentas implementadas e a avaliação periódica de novas soluções em nuvem para manter a empresa competitiva e eficiente.

---

## Anexos

- Manual de uso do Amazon S3
- Documentação das funções AWS Lambda implementadas
- Relatório de migração para Amazon RDS
- Planilha comparativa de custos (antes x depois)

---

**Assinatura do Responsável pelo Projeto:**

Hugo Kersbaumer Knupp