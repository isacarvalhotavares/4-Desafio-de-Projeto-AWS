# 📌 Desafio de Projeto 4 - AWS

Este repositório faz parte do **4º Desafio de Projeto** do **Santander Code Girls 2025**, realizado em parceria com a **DIO**.

👩‍💻 Meu nome é **Isadora Carvalho Tavares** e aqui compartilho meus estudos e práticas sobre **implementar uma infraestrutura automatizada com AWS CloudFormation**.

---

## 🌟 Sobre o Projeto

O objetivo deste projeto é demonstrar como criar **infraestrutura totalmente automatizada** na AWS usando CloudFormation. O repositório contém templates práticos, casos de uso e boas práticas de automação para provisionamento rápido, seguro e replicável de ambientes completos.

---

## 🧩 O que é AWS CloudFormation?

O **AWS CloudFormation** é um serviço de **Infraestrutura como Código (IaC)** que permite automatizar o provisionamento de recursos AWS. Você define tudo em um **template JSON ou YAML**, incluindo interdependências entre recursos, parâmetros configuráveis e outputs úteis.

**Principais benefícios:**

* **Provisionamento automatizado:** todos os recursos são criados em sequência, sem intervenção manual.
* **Consistência entre ambientes:** permite criar múltiplos ambientes idênticos (desenvolvimento, homologação, produção).
* **Controle e versionamento:** templates podem ser versionados via Git, garantindo rastreabilidade.
* **Eficiência e escalabilidade:** facilita replicar stacks complexas em minutos.

---

## 🌟 Benefícios de uma Infraestrutura Automatizada com CloudFormation

Automatizar a criação e gerenciamento de recursos na AWS oferece vantagens significativas:

* **Consistência e Reprodutibilidade:** todos os ambientes podem ser replicados exatamente da mesma forma.
* **Redução de Erros Humanos:** elimina configuração manual, prevenindo inconsistências.
* **Escalabilidade:** permite criar stacks complexas rapidamente, com múltiplos recursos interdependentes.
* **Versionamento e Auditoria:** templates podem ser versionados via Git, garantindo histórico de alterações.
* **Monitoramento e Observabilidade:** recursos como CloudWatch e Logs podem ser configurados automaticamente.
* **Rollback automático:** em caso de falha, o CloudFormation reverte alterações, evitando recursos órfãos.

---

## 📄 Formatos de Templates CloudFormation

O CloudFormation suporta dois principais formatos para definição de templates:

1. **JSON (JavaScript Object Notation):**

   * Estrutura rígida e detalhada, com chaves e valores explícitos.
   * Ideal para quem prefere validação estrita de sintaxe.

2. **YAML (YAML Ain’t Markup Language):**

   * Mais legível e conciso, ideal para templates complexos.
   * Suporta ancoragem e reutilização de trechos de código, tornando manutenção mais fácil.

**Dica:** escolha o formato de acordo com a complexidade do projeto e preferências da equipe. YAML é geralmente mais legível e fácil de versionar.

---

# 🚀 Implementando a Infraestrutura Automatizada

### 1️⃣ Planejamento da Stack

* Liste os recursos necessários e suas **dependências**.
* Defina **parâmetros configuráveis** (nomes de buckets, tipo de instância, endpoints de banco).
* Configure **roles IAM com permissões mínimas**.
* Planeje **outputs úteis** para monitoramento e integração.

---

### 2️⃣ Validando o Template

```bash
aws cloudformation validate-template --template-body file://templates/infra-automated.json
```

---

### 3️⃣ Criando a Stack

```bash
aws cloudformation create-stack \
  --stack-name infra-automatizada \
  --template-body file://templates/infra-automated.json \
  --parameters ParameterKey=Environment,ParameterValue=dev \
  --capabilities CAPABILITY_NAMED_IAM
```

---

### 4️⃣ Monitorando a Criação

* Pelo Console: CloudFormation → Stacks → clique na stack → Events
* Pelo CLI:

```bash
aws cloudformation describe-stacks --stack-name infra-automatizada
```

---

### 5️⃣ Atualizando ou Excluindo a Stack

* Atualizar:

```bash
aws cloudformation update-stack \
  --stack-name infra-automatizada \
  --template-body file://templates/infra-automated.json \
  --parameters ParameterKey=Environment,ParameterValue=dev \
  --capabilities CAPABILITY_NAMED_IAM
```

* Excluir:

```bash
aws cloudformation delete-stack --stack-name infra-automatizada
```

> 💡 Sempre valide templates antes de atualizar para evitar inconsistências ou recursos órfãos.

---

## ⚙️ Casos de Uso Práticos com Infraestrutura Automatizada

### **Caso 1 — "AutoLogistics" : Plataforma de Logística Inteligente**

**Empresa fictícia:** AutoLogistics, startup que gerencia entregas e rastreamento em tempo real.

**Cenário:** Provisionar infraestrutura automatizada para coleta de dados de veículos, armazenamento e processamento de eventos em tempo real.

**Recursos da stack:**

* **Kinesis Stream:** ingestão de eventos de GPS.
* **Lambda Function:** processa e transforma dados em tempo real.
* **DynamoDB:** armazena dados de rastreamento processados.
* **CloudWatch Metrics:** monitora throughput e latência do pipeline.

**Explicação:** Todos os recursos são criados e conectados automaticamente via CloudFormation, garantindo funcionamento sem intervenção manual e replicação para múltiplas regiões.

**Template completo em:** `templates/case1-autologistics.json`

---

### **Caso 2 — "AutoNotify" : Sistema Automatizado de Notificações**

**Empresa fictícia:** AutoNotify, plataforma de envio automático de alertas para clientes.

**Cenário:** Automatizar criação de recursos para enviar notificações push e e-mails, com integração entre S3, Lambda e SNS.

**Recursos da stack:**

* **S3 Bucket:** armazena mensagens e conteúdos multimídia para notificações.
* **Lambda Function:** envia notificações para usuários e sistemas externos.
* **SNS Topic e Subscriptions:** garante entrega confiável e escalável.
* **CloudWatch Logs:** monitora falhas e sucesso de notificações.

**Explicação:** A stack provisiona todos os recursos interconectados automaticamente, criando um fluxo de notificações escalável e seguro.

**Template completo em:** `templates/case2-autonotify.json`

---

## ⚖️ CloudFormation vs Terraform

Embora ambos sejam ferramentas de **Infraestrutura como Código (IaC)**, existem diferenças importantes:

| Aspecto                      | AWS CloudFormation                    | Terraform                               |
| ---------------------------- | ------------------------------------- | --------------------------------------- |
| **Provedor**                 | Exclusivo da AWS                      | Multi-cloud (AWS, Azure, GCP, etc.)     |
| **Linguagem**                | JSON ou YAML                          | HCL (HashiCorp Configuration Language)  |
| **Automação**                | Totalmente integrado à AWS            | Precisa de provedores e plugins         |
| **Versionamento e Rollback** | Nativo, rollback automático em falhas | Rollback depende de execução manual     |
| **Modularidade**             | Suporta nested stacks e macros        | Suporta módulos e reutilização avançada |
| **Comunidade e Recursos**    | AWS Docs, menor comunidade externa    | Grande comunidade, exemplos multi-cloud |

**Insights para escolher:**

* Use **CloudFormation** quando o foco é AWS e integração nativa com serviços e políticas IAM.
* Use **Terraform** para multi-cloud ou preferir HCL mais legível para projetos complexos.
* CloudFormation oferece rollback nativo e rastreabilidade direta na AWS.

---

## 🛠 Boas práticas de implementação

1. Modularize templates por função ou serviço.
2. Use **Parameters** e **Outputs** para flexibilidade e integração.
3. Implemente **roles IAM com menor privilégio**.
4. Ative **rollback automático**.
5. Documente recursos, parâmetros e outputs de forma clara.

---

## 🧾 Checklist rápido

* [ ] Template validado
* [ ] IAM Roles configuradas corretamente
* [ ] Logs e monitoramento configurados
* [ ] Teste completo do pipeline ou fluxo automatizado
