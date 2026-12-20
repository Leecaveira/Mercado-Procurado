# Mercado Procurado

Site estático de um mercado, com páginas por categoria de produto (HTML + CSS).

## Páginas

- `Index.html` — página inicial (novidades e menu de categorias)
- `Todos os produtos.html` + categorias: `Bebidas`, `Carnes e Frango`, `Doces`,
  `Frutas`, `Grãos`, `Higiene e limpeza`, `Margarinas`, `Peixes e derivados`,
  `Temperos`, `Verduras e Legumes`
- `Contato.html` — contato

## Como abrir

Abra `Index.html` no navegador. Não precisa de servidor nem build.

## Estrutura

```
Mercado-Procurado/
├── *.html          (13 páginas)
├── Css/Estilo.css  (estilo usado por todas as páginas)
└── imagens/        (imagens dos produtos)
```

## Revisão de 20-12-2026

- Corrigido `Imagens/logoA.png` → `imagens/logoA.png` (no Linux o caminho diferencia maiúsculas; o logo não aparecia).
- `<title>` próprio em cada página (antes todas eram "index do projeto").
- `lang="pt-BR"` e `alt` no logo.
- Removido `Estilo.css` da raiz, que não era usado por nenhuma página (guardado em `~/IA/_quarentena/github-mercado-css-20-12-2026/`).
- Imagens convertidas de PNG para WebP (qualidade 85): **14 MB → 1,2 MB**; referências atualizadas. Originais em `~/IA/_quarentena/mercado-imagens-png-20-12-2026/`.
- `loading="lazy"` nas imagens e `meta description` por página.
