# Laboratório - Primeira Stack com AWS CloudFormation

## O que é AWS CloudFormation

O AWS CloudFormation é um serviço de Infraestrutura como Código (Infrastructure as Code - IaC) que permite criar, gerenciar e provisionar recursos da AWS por meio de arquivos de configuração (templates) escritos em YAML ou JSON.

Com ele, é possível automatizar a criação de ambientes inteiros, garantindo padronização, redução de erros manuais e facilidade para replicar infraestruturas.

### Principais benefícios

- Automação da infraestrutura.
- Padronização de ambientes.
- Facilidade de replicação.
- Controle de versão dos templates.
- Gerenciamento centralizado dos recursos.

---

## Criando Stacks no AWS CloudFormation

Uma **Stack** é um conjunto de recursos AWS criados a partir de um template.

### Etapas realizadas

1. Acessar o serviço **AWS CloudFormation**.
2. Selecionar **Create Stack**.
3. Fazer upload do template em YAML.
4. Informar o nome da Stack.
5. Confirmar as configurações.
6. Aguardar o status **CREATE_COMPLETE**.

Após a criação, todos os recursos definidos no template são provisionados automaticamente.

### Aprendizados

- Como funciona uma Stack.
- Diferença entre Template e Stack.
- Processo de criação e gerenciamento de recursos utilizando CloudFormation.
- Visualização de eventos e possíveis erros durante a implantação.

---

## Criando Stacks de Firewall no CloudFormation

Também foi realizada a criação de uma Stack para provisionamento de recursos relacionados à segurança da infraestrutura utilizando AWS CloudFormation.

Dependendo do laboratório, essa Stack pode incluir recursos como:

- Security Groups;
- AWS Network Firewall;
- Regras de entrada e saída;
- Políticas de segurança.

### Benefícios

- Padronização das configurações de segurança.
- Implantação rápida.
- Reutilização dos templates.
- Facilidade de manutenção.

### Conclusão

Durante o laboratório foi possível compreender como o AWS CloudFormation simplifica o gerenciamento de infraestrutura por meio de código, permitindo criar ambientes completos de forma automatizada, reproduzível e segura.
