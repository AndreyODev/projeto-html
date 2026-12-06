# Projeto HTML

Site institucional estático de três páginas de uma universidade chamada "Unes" no site, feito apenas com HTML como exercício de estrutura de páginas, listas, links e formulário.

## Páginas

| Arquivo | Conteúdo |
|---|---|
| `index.html` | Página principal: sobre a universidade e "5 motivos para estudar" |
| `quem_somos.html` | Quem somos e objetivos |
| `contato.html` | Formulário "Entre em contato" (assunto e e-mail) |

O menu (Home, Quem somos, Contato) liga as três páginas. O formulário não tem backend: não envia os dados a nenhum servidor.

## Estrutura

```text
.
├── index.html
├── quem_somos.html
├── contato.html
└── imagens/        # Capa, fundo e logo
```

Não há arquivos CSS externos nem JavaScript.

## Como executar

Não há dependências nem etapa de build. Abra `index.html` no navegador ou sirva a pasta:

```bash
python3 -m http.server 8000
```

Depois acesse `http://localhost:8000`.

## Tecnologias

HTML5.
