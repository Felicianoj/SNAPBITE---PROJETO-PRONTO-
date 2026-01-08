# Snapbite

Snapbite e uma rede social gastronomica para descobrir restaurantes, publicar experiencias e acompanhar amigos.

### `Ver o projeto funcionando:` https://www.snapbite.com.br/

## Visao geral

O app combina feed social com avaliacao de restaurantes, check-ins e um chat de recomendacao baseado em regras.
Usuarios podem seguir outros perfis, publicar posts com fotos e comentar avaliacoes.

## Funcionalidades

- Autenticacao e cadastro de usuarios (Devise)
- Perfis com foto (Active Storage)
- Cadastro de restaurantes por owners
- Timeline com posts e check-ins
- Avaliacoes com nota, comentario e criterios opcionais
- Reacoes em posts: recomendo / nao recomendo
- Comentarios em publicacoes
- Busca e filtros por categoria, texto e faixa de preco
- Sistema de seguidores/seguindo
- Chat de recomendacao (AiRecommendationService)

## Stack

- Ruby 3.3.5, Rails 7.1.6, PostgreSQL
- Hotwire (Turbo/Stimulus) + Importmap
- Bootstrap 5, Simple Form, Font Awesome
- Pundit para autorizacao
- Active Storage com suporte a Cloudinary (opcional)

## Setup local

1. Instale dependencias:

```bash
bundle install
```

2. Crie e prepare o banco:

```bash
bin/rails db:create db:migrate db:seed
```

3. Suba o servidor:

```bash
bin/rails s
```

Acesse `http://localhost:3000`. A tela inicial e o login do Devise.

## Seeds

As seeds criam usuarios e restaurantes de exemplo. Credenciais:

- Owners: `inventei_owner1@example.com`, `inventei_owner2@example.com`, `inventei_owner3@example.com`
- Customers: `inventei_customer1@example.com`, `inventei_customer2@example.com`, `inventei_customer3@example.com`
- Senha padrao: `123456`

## Modelo de dados (resumo)

- User: perfil, roles (owner/customer), seguidores
- Restaurant: categoria, faixa de preco, fotos
- Rating: avaliacao e criterios
- Post: publicacao no feed (com fotos e check-in)
- Comment e PostReaction: interacoes sociais
- Checkin: registro de visita

## Comandos uteis

```bash
bin/rails routes
bin/rails test
```

## Observacoes

- O armazenamento de arquivos usa Active Storage. Em desenvolvimento, o padrao e `local`.
- Para usar Cloudinary, configure o servico no `config/storage.yml` e credenciais de ambiente.
