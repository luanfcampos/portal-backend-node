# 📰 TechGame News — Backend

Backend em Node.js de um portal de notícias sobre tecnologia e jogos. Ele busca as notícias na [NewsAPI](https://newsapi.org/), filtra só o que é de tecnologia e games e entrega o resultado para o frontend em React. O mesmo servidor também serve o build do React.

## 🛠️ Tecnologias

- **Node.js** + **Express**
- **Axios** para consumir a NewsAPI
- **dotenv** e **CORS**
- Frontend: **React** + **Vite**, **Tailwind CSS**, **shadcn/ui** e **Lucide**, servido pelo Express a partir de `build/`

## ✨ Destaques

- **Cache em memória (10 min):** evita gastar a cota da NewsAPI a cada acesso. A resposta informa se veio do cache e quanto tempo falta para expirar.
- **Filtro de relevância próprio:** a NewsAPI devolve muito resultado fora do tema. Por isso o servidor pede 50 notícias e aplica listas de palavras-chave para incluir (tecnologia, empresas de tech, jogos, hardware) e excluir assuntos que não têm relação.
- **Busca com contexto:** o termo pesquisado é combinado com termos de tecnologia e games, para a busca não fugir do tema do portal.
- **Tolerância a falhas:** se a NewsAPI cair, a API responde com o último cache disponível. Sem cache, devolve notícias de exemplo, e o site nunca fica vazio.
- **SPA fallback:** qualquer rota fora de `/api` devolve o `index.html` do React.

## 📡 Endpoints

| Método | Rota | Descrição |
|---|---|---|
| GET | `/api/news` | Últimas notícias de tecnologia e jogos (aceita `q`, `category`, `language`, `page`, `pageSize`) |
| GET | `/api/news/search?q=` | Busca por termo, restrita ao tema do portal |
| GET | `/api/news/categories` | Categorias disponíveis (tecnologia, jogos, negócios, ciência) |

## ▶️ Como rodar

```bash
npm install
echo "NEWS_API_KEY=sua_chave" > .env   # chave gratuita em newsapi.org
npm start                              # porta 5000
```

Para servir o site junto, coloque o build do frontend React na pasta `build/`.
