# Lirea Rules Template

Repositório de teste para as **Fontes do usuário** do Lirea. O app não
distribui nenhum repositório: este arquivo só existe para validar a importação.

## Como importar

1. Abra o **Web Explorer** no Lirea.
2. Vá em **Fontes do usuário**.
3. Toque em **Adicionar repositório**.
4. Cole uma destas URLs:
   - `https://github.com/breno-777/lirea-rules-template`
   - `https://raw.githubusercontent.com/breno-777/lirea-rules-template/main/index.json`

Os sites de exemplo (`example.com`, `example.org`, `example.net`) aparecem como
cards. Toque em um card para abrir o site no Web Explorer.

## Formato v1

```json
{
  "schemaVersion": 1,
  "repository": {
    "name": "Lirea Rules Template",
    "author": "breno-777",
    "updatedAt": "2026-11-28"
  },
  "rules": [
    {
      "name": "Exemplo — mangá",
      "host": "example.com",
      "chapterSelector": ".chapter-list a",
      "titleSelector": ".chapter-title",
      "dateSelector": "time"
    }
  ]
}
```

| Campo | Obrigatório | Regra |
|---|---|---|
| `schemaVersion` | sim | precisa ser `1` |
| `repository.name` | sim | até 120 caracteres |
| `repository.author` | não | até 120 caracteres |
| `repository.updatedAt` | não | texto livre (data) |
| `rules` | sim | 1 a 500 itens |
| `host` | sim | só o domínio: sem `https://`, caminho, porta ou `www.` |
| `name` | não | rótulo exibido no card |
| `chapterSelector` | sim | seletor CSS dos links de capítulo |
| `titleSelector` | não | seletor CSS do título dentro do item |
| `dateSelector` | não | seletor CSS da data dentro do item |

Regras práticas:

- o arquivo precisa ser servido por **HTTPS** e ficar abaixo de **512 KB**;
- seletores são texto declarativo: nada de `<script>`, `javascript:` ou `on*=`;
- host repetido é ignorado (o primeiro vence);
- um repositório inválido é rejeitado por inteiro — não há importação parcial.

## Fonte real de teste

O repositório já inclui uma regra para `lirea.me` (página `/testes/`, layout
Madara). Ela usa:

```json
{
  "name": "Lirea Testes (Madara)",
  "host": "lirea.me",
  "chapterSelector": ".wp-manga-chapter a",
  "titleSelector": ".wp-manga-chapter a",
  "dateSelector": ".chapter-release-date"
}
```

Abra `https://lirea.me/testes/` e depois a obra `Mage & Blade` para validar a
extração dos capítulos.

## Editar para testar

Troque `host` pelos domínios que você quer validar e ajuste os seletores ao HTML
real de cada site. O app só lê `chapterSelector` para extrair capítulos; a lista
de obras e o detalhe por site entram na próxima versão do formato (v2).

## Aviso

Use apenas fontes e conteúdo que você tem direito de acessar. Regras são
mantidas por terceiros; o Lirea não hospeda, espelha nem cacheia obras.
Denúncias: legal@lirea.me.
