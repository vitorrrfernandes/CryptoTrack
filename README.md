# CryptoTrack

Aplicação web para acompanhar o preço de criptomoedas, feita com React e TypeScript e com dados da API da [CoinCap](https://coincap.io/).

## Funcionalidades

- Lista de criptomoedas com preço, valor de mercado, volume e variação nas últimas 24 horas
- Carregamento de mais moedas em blocos de 10
- Busca pelo identificador da moeda (por exemplo, `bitcoin`)
- Página de detalhes de cada moeda
- Página 404 para rotas inexistentes

## Tecnologias

React 19 · TypeScript · React Router · CSS Modules · Vite

## Como executar

```bash
git clone https://github.com/vitorrrfernandes/CryptoTrack.git
cd CryptoTrack
npm install
npm run dev
```

## Estrutura

```
src/
├── components/   # cabeçalho e layout
├── pages/
│   ├── home/     # lista e busca
│   ├── detail/   # detalhes da moeda
│   └── notfound/ # página 404
└── router.tsx    # rotas
```

## Autor

[Vitor Fernandes](https://github.com/vitorrrfernandes), estudante de Sistemas de Informação na UFG.
