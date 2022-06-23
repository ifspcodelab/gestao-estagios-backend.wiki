## Passos para realizar o rebase

```bash
git checkout develop #ir para a branch develop

git pull #atualizar localmente

git chekout feature/add-validity-to-curriculum #voltar para a branch de trabalho

git rebase develop #branch para qual quer fazer o rebase

		#resolver conflitos se houver

		#testar o código para ver se o funcionamento está correto

		git add . #para adicionar as modificações que resolvem o conflito

		git rebase --continue #continua o rebase até o fim ou encontrar outro conflito

git push --force #na entrega da tarefa numa branch não compartilhada

#após o rebase no github, fechar os issues e pull request, então deletar a branch

git checkout develop

git pull #para atualizar localmente com o rebase do github

#Esperar o merge rebase antes de apagar
git branch -D feature/add-validity-to-curriculum #para apagar a branch localmente
```