# jbraganca_www_v1

Landing page pessoal de *João Bragança*, em `www.jbraganca.com.br`.

Site estático de uma página, sem build. Visual em preto, cinzas e branco, com os verdes do hubdoespec nos cartões de Atuação,
com tipografia leve (Host Grotesk), sem foto.

## Estrutura (dez/2026)

```
index.html                # página única, para clientes e prospects
CNAME                     # www.jbraganca.com.br
shared/site.css           # visual da página
shared/assets/og.jpg      # imagem de compartilhamento
assinatura-email.html     # assinatura de e-mail
favicon.svg, favicon-180.png   # ícone "jb."
```

## Conteúdo

1. Abertura: nome em destaque, apresentação e números (10 anos, 190 famílias, R$ 850 MM)
2. Sobre
3. Atuação: construir, proteger, transmitir
4. Projeto: hubdoespec (hubdoespec.com.br, antigo Invest Analysis)
5. Trajetória, formação e certificações
6. Contato: e-mail e LinkedIn

Os números aparecem também no site hubdoespec (páginas Sobre e Conheça): ao mudar um, mudar o outro.

## Publicação

GitHub Pages a partir da branch main deste repositório: o push publica.
Mudou o `site.css`: troque o `?v=` dele no `index.html`, senão o cache mistura a página nova com o visual antigo.
