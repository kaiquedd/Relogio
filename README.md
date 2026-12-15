# Rolex em detalhe

Landing page acadêmica em português sobre o Rolex Submariner, referência 124060. A página apresenta o modelo, suas características técnicas e uma galeria ilustrativa. O projeto integra os conteúdos do curso de Git e GitHub.

**[Abrir o site no GitHub Pages](https://kaiquedd.github.io/Relogio/)**

## Executar localmente

Clone o repositório e abra `index.html` no navegador.

```sh
git clone https://github.com/kaiquedd/Relogio.git
cd Relogio
```

Com Python instalado, também é possível servir a pasta por HTTP.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Acesse [a prévia local](http://127.0.0.1:8000/). A página usa HTML e CSS, sem etapa de compilação.

## Arquivos principais

| Caminho | Conteúdo |
| --- | --- |
| `index.html` | Estrutura, conteúdo, links e navegação da landing page |
| `styles.css` | Identidade visual, layout responsivo e estados de foco |
| `assets/` | Ilustrações locais otimizadas para a web |
| `reflexao.md` | Análise do fluxo de trabalho e dos aprendizados do projeto |
| `.gitignore` | Arquivos locais e de editor ignorados pelo Git |
| `LICENSE` | Licença MIT do projeto |
| `.github/workflows/ci.yml` | Validação automática de HTML e caminhos locais em PRs |

## Fluxo de trabalho

Cada frente tem uma issue, uma branch e um pull request para `main`. Os commits seguem Conventional Commits, os PRs passam por revisão e validação automática no GitHub Actions (`CI`), e a descrição usa `Closes #N` para fechar a issue correspondente.

| Branch | Entrega | Referência |
| --- | --- | --- |
| `codex/estrutura` | Estrutura, modelo e galeria | [#1](https://github.com/kaiquedd/Relogio/issues/1) |
| `codex/visual-acessibilidade` | Identidade visual, responsividade e acessibilidade | [#2](https://github.com/kaiquedd/Relogio/issues/2) |
| `codex/documentacao-pages` | Documentação, reflexão e publicação | [#3](https://github.com/kaiquedd/Relogio/issues/3) |
| `chore/governanca-ci` | `.gitignore`, licença MIT e CI de validação | [PR #8](https://github.com/kaiquedd/Relogio/pull/8) |

O GitHub Pages publica a raiz de `main`. Os caminhos de CSS e imagens são relativos para funcionar no endereço do projeto, sob `/Relogio/`.

## Fontes e créditos

- As características técnicas têm como fonte a [ficha oficial do Rolex Submariner 124060](https://www.rolex.com/pt-br/watches/submariner/m124060-0001).
- A imagem de abertura, o detalhe do mostrador e o detalhe da pulseira são ilustrações geradas com ImageGen para este projeto. Os arquivos locais estão em [`assets/`](assets/).
- As famílias tipográficas são [Instrument Serif](https://fonts.google.com/specimen/Instrument+Serif) e [DM Sans](https://fonts.google.com/specimen/DM+Sans), servidas pelo Google Fonts com fontes locais de reserva.

Este trabalho é um projeto acadêmico independente, sem vínculo com a Rolex.

## Licença

Distribuído sob a [licença MIT](LICENSE).
