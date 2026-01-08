## ⚡ Cheat Sheet Git (Consulta Rápida)

Use este resumo para o dia a dia, quando precisar relembrar comandos rapidamente.

---

### 🔧 Configuração Inicial

```bash
git init
git config --global user.name "Seu Nome"
git config --global user.email "seu@email.com"
```

---

### 📂 Status e Versionamento

```bash
git status
git add nome-do-arquivo
git add .
git commit -m "mensagem"
```

---

### 🌐 Repositório Remoto

```bash
git remote add origin URL_DO_REPOSITORIO
git pull
git push
git push --set-upstream origin master
```

---

### 🌱 Branches

```bash
git branch
git branch nome-da-branch
git checkout nome-da-branch
git checkout master
git merge nome-da-branch
```

---

### 🔁 Pull Request (Resumo)

```text
1. Criar branch
2. Commitar alterações
3. Push da branch
4. Abrir Pull Request no GitHub
5. Após aprovação → Merge
```

---

### 🚫 .gitignore

```bash
touch .gitignore
```

```txt
node_modules/
.env
arquivo.log
```

---

### ⚠️ Comandos Perigosos (Use com Cuidado)

```bash
git reset --hard ID_DO_COMMIT
```

---
