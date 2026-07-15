# 15/SECA — Landing page do ebook

Landing page estática (HTML/CSS/JS puros, sem build, sem dependências) para vender
o ebook "15 Exercícios para Secar a Barriga".

## Estrutura

```
index.html   página inteira (estilos e scripts embutidos no próprio arquivo)
```

## Antes de publicar

- [ ] Trocar os botões "Comprar" (hoje apontam para `#oferta`) pelo link real do
      seu checkout (Hotmart, Kiwify, Eduzz, Stripe Payment Link, etc.)
- [ ] Substituir os 3 depoimentos de exemplo (marcados como placeholder) por
      depoimentos reais de clientes
- [ ] Conferir preço, nome do produto e e-mail/contato de suporte

## Rodar localmente

Não precisa de servidor nem instalação — é só abrir o `index.html` no navegador.
Se preferir servir localmente:

```bash
python -m http.server 8080
# depois abra http://localhost:8080
```

## Publicar no GitHub

```bash
# dentro desta pasta (ebook-secar-barriga)
git init                     # já feito, pule se o repo já existir
git add .
git commit -m "Landing page do ebook 15/SECA"

# crie um repositório vazio em https://github.com/new (sem README/gitignore)
# depois conecte e envie:
git remote add origin https://github.com/SEU-USUARIO/NOME-DO-REPO.git
git branch -M main
git push -u origin main
```

## Publicar na Vercel

**Opção 1 — pelo site (recomendado, sem instalar nada):**
1. Acesse https://vercel.com/new
2. Clique em "Import" no repositório do GitHub que você acabou de criar
3. Framework Preset: "Other" (a Vercel detecta HTML estático automaticamente)
4. Clique em "Deploy" — pronto, sem configuração adicional necessária

**Opção 2 — pela CLI:**
```bash
npm install -g vercel
vercel        # segue o assistente, gera uma URL de preview
vercel --prod # publica em produção
```

## Domínio próprio

Depois do deploy, em **Vercel → seu projeto → Settings → Domains**, adicione seu
domínio e siga as instruções de DNS mostradas na tela.
