# Lirea Rules Template

Repositório de teste para as **Fontes do usuário** do Lirea. O app não
distribui nenhum repositório além da fonte **Lirea Library**, que também pode ser
removida no modal de repositórios.

## Como importar

1. Abra o **Web Explorer** no Lirea.
2. Vá em **Fontes do usuário**.
3. Toque em **Adicionar fonte**.
4. Cole uma destas URLs:
   - `https://github.com/breno-777/lirea-rules-template`
   - `https://raw.githubusercontent.com/breno-777/lirea-rules-template/main/index.json`

A fonte **Lirea Library** aparece com um carrossel de obras. Tocar em “ver mais”
abre o catálogo completo da fonte, e um card abre a obra no Web Explorer.

## Formato v2

```json
{
  "schemaVersion": 2,
  "repository": { "name": "Minhas fontes", "author": "você", "updatedAt": "2026-11-29" },
  "sites": [
    {
      "name": "Lirea Library",
      "host": "lirea.me",
      "url": "https://lirea.me/library/",
      "icon": "https://lirea.me/media/app-icon.png",
      "listUrl": "https://lirea.me/library/",
      "workItemSelector": ".page-item-detail",
      "workLinkSelector": "h3.h5 a",
      "workTitleSelector": "h3.h5 a",
      "workCoverSelector": ".item-thumb img",
      "chapterSelector": ".wp-manga-chapter a",
      "titleSelector": ".wp-manga-chapter a",
      "dateSelector": ".chapter-release-date"
    }
  ]
}
```

| Campo | Obrigatório | Regra |
|---|---|---|
| `schemaVersion` | sim | `1` ou `2` (v1 usa `rules`) |
| `repository.name` | sim | até 120 caracteres |
| `sites` / `rules` | sim | 1 a 500 itens |
| `host` | sim | só o domínio: sem `https://`, caminho, porta ou `www.` |
| `name` | não | rótulo exibido no card |
| `url` | não | página inicial da fonte (HTTPS) |
| `icon` | não | ícone exibido na lista de fontes (HTTPS) |
| `listUrl` | não | página da lista de obras (HTTPS) |
| `workItemSelector` | com `listUrl` | um card de obra |
| `workLinkSelector` | com `listUrl` | link da obra dentro do card |
| `workTitleSelector` | não | título dentro do card |
| `workCoverSelector` | não | capa dentro do card |
| `chapterSelector` | sim | seletor CSS dos links de capítulo |
| `titleSelector` | não | título do capítulo |
| `dateSelector` | não | data do capítulo |

Regras práticas:

- o arquivo precisa ser servido por **HTTPS** e ficar abaixo de **512 KB**;
- seletores são texto declarativo: nada de `<script>`, `javascript:` ou `on*=`;
- host repetido é ignorado (o primeiro vence);
- um repositório inválido é rejeitado por inteiro — não há importação parcial.

## Fonte real de teste

A fonte `lirea.me` aponta para `https://lirea.me/library/`, uma página no layout
Madara com a obra **Mage & Blade**. O seletor de capítulos
`.wp-manga-chapter a` funciona na página da obra.

## Aviso

Use apenas fontes e conteúdo que você tem direito de acessar. Regras são
mantidas por terceiros; o Lirea não hospeda, espelha nem cacheia obras.
Denúncias: legal@lirea.me.
