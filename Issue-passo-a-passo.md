# Issue passo-a-passo

A seguinte wiki é dedicada aos colaboradores do projeto.

**Esta wiki está em documentação.**

## 🐱‍💻 Introdução
1. Inserir a MILESTONE referente ao marco do projeto 
2. Assinar a issue para si
3. Alterar a label **`To Dev`** para **`Developing`**

## 🐱‍💻 Acessando o repositório

```bash
# se for a primeira vez
git clone <link_do_repositório>

# se já possui o repositório e deseja obter a versão mais atual do projeto
git pull
```

## 🐱‍🐉 Finalizando a sua issue
### 🐱‍🚀 Criando o Pull Request
> O que é um **Pull Request**?<br/>
Permite criar uma solicitação de pull para propor e colaborar em alterações em um repositório.<br/>
Essas alterações são propostas em um branch, que garante que o _branch-padrão_ só contenha trabalho concluído e aprovado.

1. Atualizar a branch com a _**branch main**_ utilizando o seguinte comando:
```bash
git merge main
```
2. Criar uma nova branch referente as suas contribuições: 
```bash
# se for uma nova funcionalidade
git checkout -b feature/numerodaissue

# se for uma correção
git checkout -b fix/numerodaissue
```
3. Adicionar os arquivos modificados para _commit_ via terminal (`git add arquivos`) ou diretamente na IDE de sua preferência
4. Padrão de mensagem de _commit_: `<nome da Classe/Interface/arquivo>: descrição breve das alterações`
5. Subir o _commit_ utilizando o comando:
```bash
# se for uma nova funcionalidade
git push -u origin nome_branch
```

### 🐱‍🚀 Documentando seu merge request

### 🐱‍🚀 Inserindo evidências nos comentários da issue

## 🐱‍👓 É isto! 
![Sailor Moon cat pc](https://64.media.tumblr.com/tumblr_layocx33Y11qaz2p3o1_500.gif)