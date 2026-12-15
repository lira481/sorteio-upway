# Sorteio UpWay

Sistema web de sorteio por QR Code que criei para a apresentação do meu TCC, o [UpWay](https://github.com/lira481/UpWay). O público escaneia o QR Code no telão e os **10 primeiros** ganham um brinde. Tudo acontece ao vivo, pelo celular, sem cadastro.

## Como funciona

- **Página do participante** (`/`): o celular recebe um identificador anônimo e entra no sorteio. A resposta aparece na hora: "Parabéns!" ou "Não foi dessa vez".
- **Painel do apresentador** (`/painel`): protegido por senha, abre o sorteio no momento certo, mostra participantes e ganhadores em tempo real e permite resetar.

## Destaques técnicos

- **Sem fraude por concorrência:** a decisão de quem ganha roda num script Lua atômico dentro do Redis. Mesmo com 100 pessoas no mesmo milissegundo, só 10 ganham.
- **Um resultado por aparelho:** quem recarrega a página vê o mesmo resultado, sem ganhar duas vezes.
- **Seguro por padrão:** senha do painel só em variável de ambiente, comparada com `timingSafeEqual`; participação só por POST (prévias de link no WhatsApp não gastam vaga); validação do identificador; páginas fora dos buscadores (`noindex`) e sem cache.
- **Serverless:** funções da Vercel + Upstash Redis, sem servidor para manter.

## Tecnologias

JavaScript (Node.js, ES Modules) · Vercel Serverless Functions · Upstash Redis · HTML e CSS

## Como rodar

1. Faça o deploy na [Vercel](https://vercel.com) e conecte um banco Upstash Redis pela aba Storage.
2. Cadastre as variáveis de `.env.example` (no mínimo `ADMIN_SENHA`) e faça Redeploy.
3. Gere um QR Code apontando para a URL do projeto e abra `/painel` no momento do sorteio.

## Autor

Felipe Mendonça de Lira · [LinkedIn](https://www.linkedin.com/in/felipe-lira-dev) · [GitHub](https://github.com/lira481)
