# Biblioteca Web

Interface web de administração da biblioteca digital. Consome a [API Biblioteca](https://github.com/vinicincosta/API_biblioteca), a mesma usada pelo [app mobile](https://github.com/vinicincosta/app_biblioteca): gerenciamento de livros, usuários e empréstimos, com um dashboard de gráficos.

## Funcionalidades

- Login com e-mail e senha (autenticação feita pela API) e controle de sessão
- **Livros**: listagem, edição, exclusão com confirmação e filtros de livros disponíveis e emprestados
- **Usuários**: listagem e histórico de empréstimos por usuário
- **Empréstimos**: listagem com livro, usuário, datas e status
- **Dashboard**: gráficos de barras (Chart.js) com os livros mais emprestados e os usuários que mais emprestam
- Menu de navegação (Usuários, Livros, Empréstimos) exibido para o perfil `admin`

### Implementadas, em ajuste

- **Cadastrar livro**: o livro é gravado na API, mas a tela exibe mensagem de erro (o retorno da chamada é comparado ao código `200`, e a API responde `201`)
- **Editar usuário**: a chamada usa `/editar_usuario/<id>`, e a rota da API é `/editar_usuarios/<id>`
- **Livros emprestados**: os campos aparecem em branco (o template lê `titulo`, `autor`, etc.; a API devolve `livro_titulo`, `livro_autor`, etc.)

## Tecnologias

- Python 3 e Flask (templates Jinja2, sessão)
- Requests (comunicação com a API)
- Bootstrap 5.3 e Chart.js, carregados por CDN

## Estrutura

```
Biblioteca_Web/
├── app.py          # rotas Flask, login e controle de sessão
├── routes.py       # chamadas à API (requests); a URL vem de API_URL no .env
├── templates/      # páginas Jinja2: login, livros, usuários, empréstimos, histórico, dashboard
├── static/         # style.css e ícone do dashboard
├── requirements.txt
└── .env.example    # modelo das variáveis de ambiente
```

## Como rodar

1. Suba a [API Biblioteca](https://github.com/vinicincosta/API_biblioteca).

2. Instale as dependências do site:

```bash
git clone https://github.com/vinicincosta/Biblioteca_Web.git
cd Biblioteca_Web

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

3. Crie o arquivo de configuração. O `.env` está no `.gitignore` e **nunca** deve ir para o GitHub:

```bash
cp .env.example .env             # Windows: copy .env.example .env
python -c "import secrets; print(secrets.token_hex(32))"
```

Cole o valor gerado em `SECRET_KEY=` no `.env` e confira `API_URL` (endereço da API, visto de onde o site roda).

| Variável | Obrigatória | Descrição |
|---|---|---|
| `SECRET_KEY` | sim | Mínimo 32 caracteres. Assina o cookie de sessão |
| `API_URL` | não | Padrão `http://127.0.0.1:5000` |
| `COOKIE_SEGURO` | não | `1` só quando o site estiver em https |
| `FLASK_DEBUG` | não | `1` liga o modo debug, só em desenvolvimento |
| `PORT` | não | Porta do site, padrão `5001` |

4. Inicie o site (a API usa a porta 5000, então o site sobe na 5001):

```bash
python app.py
```

Acesse `http://localhost:5001` e entre com um usuário cadastrado na API. O primeiro usuário `admin` pode ser criado pela rota `POST /cadastro` da API (veja o README dela).

## Projetos relacionados

- [API_biblioteca](https://github.com/vinicincosta/API_biblioteca): backend REST em Flask
- [app_biblioteca](https://github.com/vinicincosta/app_biblioteca): app mobile em Flet
