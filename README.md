# Gerador de Rodapé

Monta rodapés de logos (Realização, Patrocínio, Apoio educacional) e baixa em PNG transparente, quadro 1920 × 1080 e PSD com artboards. Versão sem marca: os logos que vêm junto são só exemplos.

## Banco de logos

**Neste navegador (sem configurar nada).** Os logos enviados pelo site ficam no IndexedDB do navegador de quem enviou, e não saem do computador. Limpar os dados do navegador apaga esses logos.

**No GitHub (para todos).** O arquivo `logos/logos.json` e as pastas `logos/marcas/` e `logos/patrocinadores/` são o banco compartilhado. Para gravar pelo próprio site:

1. No GitHub, abra **Settings › Developer settings › Fine-grained tokens** e crie uma chave com acesso só a este repositório e a permissão **Contents: Read and write**.
2. No gerador, abra **Área do administrador**, confira o repositório e a branch, cole a chave e conecte.

Cada logo publicado, trocado ou removido vira um commit. A chave fica só no navegador de quem conectou: nunca a coloque nos arquivos do site.

Também dá para editar à mão: coloque o PNG na pasta e inclua uma linha em `logos/logos.json`:

```json
{"nome": "Nova empresa", "arquivo": "nova-empresa.png"}
```

Use `"arquivo": ""` para reservar uma vaga sem logo.

## Cores e templates

Cada item de `"templates"` vira um botão no topo. Com `"cor"`, o botão muda a cor dos títulos e só troca o logo se ele ainda for o de exemplo. Sem `"cor"`, preenche a seção Realização com os logos da lista.

```json
{"nome": "Roxo", "realizacao": ["Marca roxa"], "cor": "#563f99"}
```

## Colocar a sua identidade

- **Nome e ícones:** `index.html` e a pasta `img/`.
- **Cores da interface:** `tema/tokens.css`.
- **Atalhos de cor do rodapé:** `PALETTE`, no começo de `script.js`.

## Publicar no GitHub Pages

Em **Settings › Pages**, escolha **Deploy from a branch**, a branch publicada e a pasta `/ (root)`. Não há build nem dependências para instalar. Contas gratuitas do GitHub só publicam o Pages de repositórios públicos.

Para testar no computador, rode `python -m http.server` nesta pasta e abra `http://localhost:8000`. Com duplo clique no arquivo, o navegador bloqueia a leitura dos dados.
