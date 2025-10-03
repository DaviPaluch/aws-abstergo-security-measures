# RELATÓRIO DE IMPLEMENTAÇÃO DE MEDIDAS DE SEGURANÇA

**Data:** 02/10/2025

**Empresa:** Abstergo Industries

**Responsável:** Davi Paluch

---

## Introdução

Este relatório apresenta o processo de implementação de ferramentas na empresa **Abstergo Industries**, realizado por **Davi Paluch**. O objetivo do projeto foi elencar **medidas de segurança em conjunto com os serviços da AWS**, com a finalidade de aumentar a segurança cibernética e o gerenciamento financeiro da empresa, garantindo maior proteção, controle e eficiência.

---

## Descrição do Projeto

O projeto de implementação de ferramentas foi dividido em **4 medidas de segurança**. A seguir, serão descritas as etapas da implementação:

### Medida 1: Criptografia de Dados em Repouso com Amazon EBS e KMS

* Todos os volumes EBS foram configurados para criptografia nativa utilizando o **AWS Key Management Service (KMS)**.
* Com isso, qualquer dado gravado em disco permanece protegido contra acesso não autorizado, inclusive em backups e snapshots.

### Medida 2: Governança Multi-Conta com AWS Organizations

* A empresa adotou o uso do **AWS Organizations** para centralizar a gestão de múltiplas contas AWS.
* Foram criadas contas separadas para **ambientes de produção, desenvolvimento e testes**, permitindo maior isolamento e segurança entre os times.
* Além disso, políticas de serviço (SCPs) foram aplicadas para limitar o uso de determinados recursos e otimizar o **gerenciamento financeiro**, oferecendo visibilidade consolidada dos custos e facilitando a alocação por grupo de usuários.

### Medida 3: Gestão de Acessos com AWS IAM e MFA Obrigatório

* Foi estabelecida uma política de **Princípio do Menor Privilégio (Least Privilege)** utilizando o **AWS IAM**, de forma que cada colaborador tenha apenas as permissões estritamente necessárias para executar suas atividades.
* O uso de **Multi-Factor Authentication (MFA)** foi tornado obrigatório para todos os acessos ao console de gerenciamento da AWS.
* Para equipes externas e temporárias, foram criadas **credenciais de acesso temporário**, reduzindo riscos de comprometimento de contas permanentes.

### Medida 4: Auditoria e Rastreamento de Ações com AWS CloudTrail

* O **AWS CloudTrail** foi habilitado em todas as contas da organização, permitindo o registro detalhado de todas as chamadas de API e atividades executadas dentro do ambiente AWS.
* Os logs foram configurados para serem armazenados em um bucket do **Amazon S3** com criptografia habilitada, garantindo integridade e segurança das informações.
* Essa medida fortalece a **auditoria e conformidade regulatória**, além de fornecer rastreabilidade completa em caso de incidentes de segurança ou investigações internas.

---

## Conclusão

A implementação de ferramentas na empresa **Abstergo Industries** tem como esperado:

* **Proteção de dados sensíveis**, por meio da criptografia de volumes e snapshots.
* **Melhor governança e controle financeiro**, com a adoção do AWS Organizations e a separação de contas por grupos e ambientes.
* **Aumento da segurança no controle de acessos**, garantindo autenticação reforçada e políticas alinhadas ao princípio do menor privilégio.
* **Maior capacidade de auditoria e conformidade**, com rastreamento centralizado de todas as ações em nuvem via AWS CloudTrail.

Essas medidas, em conjunto, proporcionam maior robustez à infraestrutura em nuvem da empresa, ampliando tanto a **segurança cibernética** quanto a **eficiência no gerenciamento organizacional**.
