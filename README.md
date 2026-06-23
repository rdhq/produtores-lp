# MONOLITO — Landing page para produtores

Landing page estática (one-page) da frente de produção de eventos da equipe Sad Baile,
voltada a produtores. Foco em portfólio e autoridade.

## Stack

Site 100% estático, sem build step:

- HTML único (`index.html`)
- [Tailwind CSS](https://tailwindcss.com) via CDN
- [GSAP](https://gsap.com) + ScrollTrigger via CDN
- [Iconify](https://iconify.design) (ícones Solar) via CDN
- Fontes Google: Space Grotesk, Inter, Space Mono, Bebas Neue

## Estrutura

```
.
├── index.html        # a landing page (arquivo de deploy)
├── img/              # imagens otimizadas usadas na página
├── vercel.json       # config de deploy (cache de imagens, clean URLs)
└── assets/           # material de referência (ignorado no git)
```

> `assets/monolito.html` é a fonte de desenvolvimento; `index.html` na raiz é a
> versão publicada (mesmo conteúdo, com caminhos de imagem locais em `img/`).

## Deploy na Vercel

O projeto é detectado como **Other / Static**. Sem comando de build, sem output dir especial.

1. Importe o repositório `produtores-lp` na Vercel.
2. Framework Preset: **Other**.
3. Build Command: *(vazio)* · Output Directory: *(raiz / vazio)*.
4. Deploy.

Cada push na branch `main` dispara um novo deploy automático.

### Rodar localmente

Basta abrir `index.html` no navegador, ou servir a pasta:

```bash
python3 -m http.server 3000
```

## TODO de conteúdo

- [ ] Trocar o nome placeholder **MONOLITO** pelo nome real da marca.
- [ ] Substituir cases parceiros e depoimentos fictícios por reais.
- [ ] Conectar o formulário de briefing a um backend / WhatsApp.
- [ ] Trocar imagens de placeholder por fotos próprias dos eventos.
