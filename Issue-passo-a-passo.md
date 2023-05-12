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
#### 1. Abrindo Pull Request

No momento que você der `push` nas suas alterações, acesse a aba de Pull Requests. 

Você deve criar um novo Pull Request ao clicar no botão `Compare & pull request` ou em apenas `new pull request`.

![image](https://github.com/sammid37/MPS/assets/23618006/0fd33deb-ea7c-4433-aabf-28710456af60)

#### 2. Documentando

Ao criar uma novo **Pull Request**, você deve preencher:
* O corpo do Pull Request com o número da issue que ela se refere, por exemplo: `#10`
* Inserir a milestone (etapa que o projeto se encontra)
* Inserir um reviewer do trabalho feito (a decidir quem serão os _reviewers_)
* Inserir label de Pull Request

Feito isso, basta clicar no botão `Create Pull Request`.
![image](https://github.com/sammid37/MPS/assets/23618006/ffaeb1b5-6592-435b-809f-5e05a56a7752)

### 🐱‍🚀 Inserindo evidências nos comentários da issue
Evidências do que foi feito são importantes para que se possa ver o seu progresso na resolução da issue. 

E uma vez feita a resolução, altere a label de **`Developing`** para **`Pull Request`**. 

Quando as avaliações do Pull Request forem realizadas, a label passará a ser de: **`Pull Request`** para **`Review`** e de **`Review`** para **`Done`**. E aí a issue será fechada.

## 🐱‍👓 É isto! 
![Sailor Moon cat pc](https://64.media.tumblr.com/tumblr_layocx33Y11qaz2p3o1_500.gif)