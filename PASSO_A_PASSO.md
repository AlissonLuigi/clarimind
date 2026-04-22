# Passo a Passo — Publicar no GitHub Pages

## Pré-requisitos (instalar uma vez)

1. Instale o **Git**: https://git-scm.com/download
   - Windows: baixe e instale com as opções padrão
   - Ao finalizar, abra o terminal e confirme: `git --version`

2. Crie uma conta gratuita em: https://github.com

---

## Parte 1 — Criar o repositório no GitHub

1. Acesse https://github.com e faça login
2. Clique no botão verde **"New"** (canto superior esquerdo)
3. Preencha:
   - **Repository name:** `clarimind`
   - **Visibility:** marque **Public**
   - NÃO marque nenhum checkbox extra
4. Clique em **"Create repository"**
5. **Copie a URL** que aparecer (ex: `https://github.com/seunome/clarimind.git`)

---

## Parte 2 — Abrir a pasta no VS Code

1. Abra o **VS Code**
2. Menu **File → Open Folder**
3. Navegue até a pasta `clarimind_site` que você baixou
4. Clique em **Selecionar Pasta**
5. Abra o terminal integrado: menu **Terminal → New Terminal**

---

## Parte 3 — Comandos no terminal do VS Code

Cole estes comandos **um por vez**, pressionando Enter após cada um:

```bash
git init
```
```bash
git add .
```
```bash
git commit -m "primeiro commit"
```
```bash
git branch -M main
```
```bash
git remote add origin https://github.com/SEU_USUARIO/clarimind.git
```
> ⚠️ Substitua `SEU_USUARIO` pelo seu nome de usuário do GitHub

```bash
git push -u origin main
```
> O VS Code pode pedir para você fazer login no GitHub — clique em **Sign in with browser** e autorize

---

## Parte 4 — Ativar o GitHub Pages

1. No GitHub, abra o repositório `clarimind`
2. Clique em **Settings** (aba superior)
3. No menu lateral esquerdo clique em **Pages**
4. Em **"Branch"** selecione **main** e clique **Save**
5. Aguarde 2 a 3 minutos
6. Sua URL estará disponível no topo da mesma página:

```
https://SEU_USUARIO.github.io/clarimind
```

---

## Resultado

Esta URL é o link da sua landing page.
Cole ela diretamente no campo **"URL de destino"** do seu anúncio no Meta Ads.

---

## Como atualizar a página no futuro

Quando quiser alterar algo no `index.html`, abra a pasta no VS Code e rode:

```bash
git add .
git commit -m "atualização"
git push
```

A página atualiza automaticamente em 1 a 2 minutos.
