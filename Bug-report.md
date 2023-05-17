# Índice
[O que fazer antes de criar um bug report?](#O-que-fazer-antes-de-criar-um-bug-report)

[O que deve conter em um bug report?](#O-que-deve-conter-em-um-bug-report)

[Como criar uma issue no github?](#Como-criar-uma-issue-no-github)

[Referências](#referências)


## O que fazer antes de criar um bug report?
1. Reproduzir o bug no mínimo 3 vezes antes de criar uma issue
2. Verificar o ambiente de desenvolvimento e serviços terceirizados utilizados pela plataforma
3. Verificar se o problema já foi registrado

## O que deve conter em um bug report?
### Título
Deve ser curto e específico. 

Exemplo: CARRINHO - Novos itens adicionados ao carrinho não aparecem. 

Mostra onde o problema ocorre: _CARRINHO_

Mostra de forma simplificada o bug: _Novos itens adicionados ao carrinho não aparecem._

### Descrição
Um texto curto e objetivo com informações pertinentes, incluindo onde e como o bug ocorreu, além de keywords para facilitar a busca da issue. 

Evite ser repetitivo.

### Passos para reprodução		

Uma lista ordenada com os passos para a reprodução do bug:
1. Passo 1;
2. Passo 2;
3. Passo 3.

### Resultado esperado X Resultado obtido
É importante adicionar qual o resultado esperado e qual foi o resultado obtido durante o passo a passo. Assim é possível saber como o software se comporta e como ele se comportaria caso este bug não existisse. 

### Evidências

Imagens e gravações de tela que comprovam a existência do bug. Auxiliam o desenvolvedor a compreender de maneira rápida e fácil o problema.

Podem ser utilizadas como evidências:

* Prints de tela;
* Gravações de tela;
* Prints do console;
* Prints do Postman ou Insomnia;
* Logs;
* Path onde ocorre o problema.

### Informações adicionais 

 São informações que podem auxiliar na identificação do bug:

* Sistema Operacional (Ex: Windows 10 Home)
* Versão browser (Ex: google chrome: Versão 113.0.5672.93 (Versão oficial) 64 bits) 
* Ambiente (Ex: teste, produção, etc)
* Versão da aplicação (Ex: v1)
* Versão {nome IDE - modelo} (Ex: Intellij Ultimate: 2022.5)
* Versão {programa} (Ex: Postman for Windows: 10.13.5)
* Outras informações que forem pertinentes

### Prioridade e Severidade

- A prioridade mostra para o desenvolvedor qual bug deve ser resolvido primeiro.	

    **Alta**: deve ser resolvido o mais rápido possível

    **Média**: deve ser resolvido após todos os bugs com prioridade alta serem resolvidos

    **Baixa**: precisa ser corrigido, porém pode ser resolvido depois

- A severidade mostra o impacto que o bug causa na aplicação, podendo ser:

    **Alta**: afeta o funcionamento do sistema, impossibilitando o seu uso

    **Média**: afeta o funcionamento do sistema, mas o usuário consegue contornar a situação 

    **Baixa**: não afeta o funcionamento do sistema

### Justificativa de prioridade e severidade
Informações opcionais que justificam a prioridade e severidade do bug.


### Assignees e labels
**Assignees** são os membros da equipe que serão responsáveis pela issue.

**Labels** é o tipo de issue. (Ex: bug, refactor, enhancement).

## Como criar uma issue no github?

1) Dentro do repositório, selecione a opção issues

![Screenshot_1](https://github.com/ifspcodelab/gestao-estagios-backend/assets/69775625/6afa11b0-7693-46eb-9a35-70a0ce2595b8)

2) Clique em "New issue"

![Screenshot_2](https://github.com/ifspcodelab/gestao-estagios-backend/assets/69775625/2707c995-4cb4-48ff-9f20-833874e22035)

3) Clique em "Get started"

![Screenshot_3](https://github.com/ifspcodelab/gestao-estagios-backend/assets/69775625/59af929f-9f2c-409f-ae19-a2f860458a10)

4) Após preencher todas as informações necessárias, clique em "Submit new issue"

![Screenshot_4](https://github.com/ifspcodelab/gestao-estagios-backend/assets/69775625/857e733a-e297-403a-bff4-2b09d0644357)



## Referências
* https://medium.com/revista-tspi/boas-práticas-no-report-de-bugs-16991039b532

* https://marker.io/blog/how-to-write-bug-report