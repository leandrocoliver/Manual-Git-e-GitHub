# 📦 Guia de Uso do Git e GitHub

Este repositório tem como objetivo servir como **guia prático de Git e GitHub**, reunindo comandos essenciais para versionamento de código e fluxo de trabalho no dia a dia.

Ideal para estudos, projetos pessoais e como referência inicial em ambientes profissionais.

---

## 🚀 Pré-requisitos

Antes de iniciar, certifique-se de que você possui:

- Git instalado na máquina
- Conta criada no GitHub
- Acesso ao terminal (Git Bash, CMD ou Terminal)

---

## 📂 Clonando ou Iniciando o Projeto

### Opção 1: Clonar este repositório

```bash
git clone https://github.com/seu-usuario/nome-do-repositorio.git
```

### Opção 2: Iniciar um novo repositório local

Acesse a pasta do projeto e execute:

```bash
git init
```

Verifique o status dos arquivos:

```bash
git status
```

---

## ➕ Adicionando Arquivos ao Versionamento

Adicionar um arquivo específico:

```bash
git add nome-do-arquivo
```

Adicionar todos os arquivos:

```bash
git add .
```

---

## 👤 Configuração do Usuário

Configuração necessária apenas uma vez na máquina:

```bash
git config --global user.email "seu-email@email.com"
git config --global user.name "Seu Nome"
```
 **Observação**

Durante a instalação do Git, foi selecionada a opção **"Override the default branch name for new repositories"**, definindo `main` como branch padrão para novos repositórios.

Caso essa opção não seja selecionada durante a instalação, o mesmo resultado pode ser obtido com o comando:

```bash
git config --global init.defaultBranch main
```

---

## 💾 Criando Commits

Crie um commit com uma mensagem clara:

```bash
git commit -m "commit inicial"
```

> Commits representam versões do projeto.

---

## 🌐 Conectando ao GitHub

Crie um repositório no GitHub e conecte ao projeto local:

```bash
git remote add origin https://github.com/usuario/nome-do-repositorio.git
```

Primeiro envio:

```bash
git push -u origin main
```

Envios seguintes:

```bash
git push
```

---

## 🔄 Fluxo de Trabalho Diário

Sempre que houver alterações:

```bash
git add .
git commit -m "descrição da alteração"
git push
```

---

## 🕒 Histórico de Alterações

Para visualizar ações recentes:

```bash
git reflog
```

---

## ⚠️ Retorno de Versões (Uso Avançado)

> **Atenção:** use com cautela, pois descarta alterações.

```bash
git reset --hard ID_DO_COMMIT
```

---

## 🌱 Trabalhando com Branches

Visualizar branches:

```bash
git branch
```

Criar uma branch:

```bash
git branch nome-da-branch
```

Trocar de branch:

```bash
git checkout nome-da-branch
```

Fluxo dentro da branch:

```bash
git add .
git commit -m "alterações na branch"
git push
```

---

## 🔄 Atualização Antes de Criar ou Unir Branches

Antes de criar uma nova branch ou realizar um merge, **sempre atualize o projeto** para evitar conflitos.

```bash
git pull
```

> Esse comando atualiza a branch atual com a versão mais recente do repositório remoto.

Fluxo recomendado:

1. Atualizar a branch principal
2. Unir a branch temporária na principal
3. Enviar as alterações

```bash
git merge nome-da-branch
git push
```

---

## 🔀 Merge de Branches

Volte para a branch principal:

```bash
git checkout master
git pull
```

Execute o merge:

```bash
git merge nome-da-branch
git push
```

---

## 🔁 Pull Request (PR)

O **Pull Request** é utilizado quando outra pessoa precisa revisar e aprovar as alterações.

Fluxo comum:

1. Criar uma branch
2. Realizar commits
3. Enviar a branch para o GitHub
4. Abrir um Pull Request pelo site do GitHub
5. Após aprovação, realizar o merge

---

## 🚫 Git Ignore (.gitignore)

Utilizado para ignorar arquivos ou pastas que **não devem ser enviados ao repositório**.

Criar o arquivo `.gitignore`:

```bash
touch .gitignore
```

Exemplos de uso:

```txt
node_modules/
.env
foto.png
```

- Use `/` para indicar pastas
- Use apenas o nome para arquivos específicos

---


## 📌 Boas Práticas

- Utilize mensagens de commit claras e objetivas
- Evite usar `git reset --hard` sem necessidade
- Trabalhe com branches para novas funcionalidades ou correções

---

## 📄 Licença

Este projeto é livre para estudo e uso pessoal.

---

## ✍️ Autor

Leandro Oliveira

---

⭐ Se este repositório te ajudou, considere deixar uma estrela!

