# Planejador de Feed — MVP gratuito

Primeira versão vendável do planejador visual de Instagram, construída com custo de infraestrutura zero.

## O que já funciona na demo

- Perfil personalizável para qualquer conta: usuário, nome, bio, contadores, destaques e foto.
- Prévia em grade de 3 colunas.
- Adição de capas e novos conteúdos.
- Título, data, tipo e legenda.
- Status de aprovação: Ideia, Rascunho, Em revisão, Aguardando aprovação, Aprovado, Ajustes solicitados, Agendado e Publicado.
- Reordenação manual.
- Calendário de conteúdos.
- Exportação e importação em JSON.
- Salvamento local no navegador, sem enviar dados para servidor.

## Arquitetura gratuita planejada

- Cloudflare Workers/Pages Free para site e API.
- Cloudflare D1 Free para usuários, perfis e planejamentos.
- Endereço gratuito da plataforma, sem domínio comprado.
- Login com Google.
- Conexão oficial com Instagram pela Meta, após aprovação do aplicativo.
- Pagamento sem mensalidade para a dona do produto; taxa somente quando houver venda.

## Arquivos

- `public/index.html` — demo funcional.
- `src/worker.js` — esqueleto inicial da API.
- `schema.sql` — tabelas do banco D1.
- `wrangler.toml` — configuração da Cloudflare.

## Próximos passos para virar SaaS

1. Conectar uma conta gratuita da Cloudflare.
2. Criar o banco D1 gratuito e aplicar `schema.sql`.
3. Publicar Worker + assets no endereço gratuito.
4. Implementar login real com Google e sessões seguras.
5. Conectar o aplicativo da Meta e solicitar revisão das permissões do Instagram.
6. Adicionar cobrança recorrente e página de planos.
7. Publicar termos de uso, privacidade e canal de suporte.
8. Testar com poucos perfis antes de abrir vendas.

## Limites do custo zero

Planos gratuitos têm limites de uso e podem mudar. O MVP deve limitar tamanho/quantidade de imagens, evitar vídeos pesados e monitorar consumo. Se os limites forem atingidos, a decisão de pagar uma estrutura maior só deve acontecer depois que houver receita.
