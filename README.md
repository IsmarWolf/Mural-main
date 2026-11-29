# Mural de Mensagens

Um mural de mensagens em Django: cada pessoa cria uma conta, publica recados e vota nos recados dos outros. Foi o projeto final do curso de Técnico em Informática do Senac, na parte em que aprendemos Django.

*A Django message board where users sign up, post messages and upvote each other's. Final project of my Senac IT technician course.*

**Demonstração:** https://ismarwolf.github.io/Mural-main/ (versão estática: as mensagens ficam só no seu navegador, sem login nem servidor). O código da demo está em `index.html`.

## O que faz

- Cadastro, login e logout com o sistema de autenticação do Django
- Publicar mensagens (só com login) e apagar as próprias
- Upvote nas mensagens, uma vez por usuário
- Mural ordenado por data e por mais votados, com busca por texto ou nome

## Rodando localmente

```bash
python -m venv venv
venv\Scripts\activate          # Windows
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver     # http://127.0.0.1:8000
```

Sem `DATABASE_URL`, o app usa o `db.sqlite3` local. Com ela, usa o banco indicado (Postgres ou MySQL).

## Deploy

Defina a variável `DJANGO_SECRET_KEY` em produção. Sem ela, o app gera uma chave aleatória a cada início, o que desloga todo mundo.

O repositório tem `Dockerfile` e `fly.toml` para publicar no [Fly.io](https://fly.io) com gunicorn e whitenoise:

```bash
fly deploy
```

## Tecnologias

Python, Django 4.2, gunicorn, whitenoise, dj-database-url, Docker, Fly.io.

## Licença

[PolyForm Noncommercial 1.0.0](LICENSE.md): livre para usar, estudar e modificar para fins não comerciais. Uso comercial ou venda não é permitido sem autorização.
