# ÍNDICE GERAL — PROFESSOR MOREIRA

Página automática que reúne os repositórios públicos do perfil:

`professormoreiracontabilidade-rgb`

## Como publicar

1. No GitHub, crie um repositório chamado:
   `INDICE-GERAL-PROFESSOR-MOREIRA`

2. Dentro do novo repositório, clique em **Add file > Upload files**.

3. Envie estes arquivos:
   - `index.html`
   - `.nojekyll`
   - `README.md`

4. Clique em **Commit changes**.

5. Abra **Settings > Pages**.

6. Em **Build and deployment**, selecione:
   - Source: **Deploy from a branch**
   - Branch: **main**
   - Pasta: **/(root)**

7. Clique em **Save**.

O endereço deverá ficar parecido com:

`https://professormoreiracontabilidade-rgb.github.io/INDICE-GERAL-PROFESSOR-MOREIRA/`

## Funcionamento

- Busca automaticamente todos os repositórios públicos.
- Percorre todas as páginas da API do GitHub, em lotes de 100.
- Separa os projetos por assunto com base no nome e na descrição.
- Exibe o botão **Abrir projeto** quando o GitHub informa que o Pages está ativo ou quando existe um endereço no campo Website.
- Exibe também o botão **Repositório**.
- Novos repositórios aparecem automaticamente.

## Personalização

No começo do JavaScript do `index.html`, está definido:

```js
const USUARIO = "professormoreiracontabilidade-rgb";
```

As categorias e palavras-chave estão na constante `categorias`.
