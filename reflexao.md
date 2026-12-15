# Reflexão sobre o projeto integrador

## A experiência da dupla

Já tínhamos usado Git em alguns projetos da universidade. Nesta atividade, achamos interessante seguir o fluxo manualmente, etapa por etapa. Tivemos dúvidas ao ler o histórico com `git log`, gerenciar branches e decidir como dividir as mudanças entre os commits. Também tivemos dúvidas sobre o passo a passo na aba Issues do GitHub.

O projeto reuniu essas dúvidas em um mesmo fluxo. Usamos as issues para definir cada entrega, as branches para desenvolver as mudanças e o histórico de `main` para conferir o que entrou após cada pull request.

## O histórico é parte da entrega

O projeto começou com um commit que continha um README provisório. A decisão de preservar esse ponto de partida influenciou todo o fluxo. A meta de dez commits em `main` deixou espaço para nove mudanças novas, divididas em três pull requests. Cada commit passou a representar uma etapa que pode ser reconhecida pelo título e conferida pela diferença de arquivos.

O método de integração também afeta o resultado da atividade. O rebase levou cada mudança dos três primeiros PRs para `main` individualmente, permitindo acompanhar a meta inicial em três etapas, com 4, 7 e 10 commits. Embora a dupla tenha participado junta desde as etapas iniciais, os primeiros registros ficaram apenas no usuário de um dos integrantes; em seguida, o projeto recebeu novas entregas — incluindo o PR #8 (`chore/governanca-ci`), no qual a outra metade da dupla passou a registrar seus próprios commits, abrir issue e conduzir o PR até a revisão e o merge.

## Issues, branches e revisão

Separar a estrutura da página, os ajustes visuais e a documentação deixou claro o que devia estar pronto em cada PR. A issue descrevia o resultado esperado, a branch reunia as mudanças e o PR mostrava o que seria integrado. A instrução `Closes #N` ligou o encerramento da issue à integração na branch principal.

Uma consequência dessa sequência foi que a primeira versão em `main` tinha o conteúdo completo antes do refinamento visual. Isso facilitou a leitura das mudanças de CSS no segundo PR. Em um projeto com mais pessoas trabalhando ao mesmo tempo, a mesma divisão exigiria combinar os arquivos compartilhados com antecedência para reduzir conflitos.

## A publicação faz parte da verificação

O endereço do site termina em `/Relogio/`. Por isso, a página referencia o CSS e as imagens com caminhos relativos. O teste em uma tela estreita e a navegação com Tab e Enter ajudaram a verificar o acesso ao conteúdo em condições diferentes da visualização em desktop.

Como evolução do projeto, essa conferência dos caminhos locais, das âncoras internas e da validação do HTML foi automatizada em cada PR por meio do GitHub Actions (`.github/workflows/ci.yml`), que chegou a apontar a padronização de `<!DOCTYPE html>` antes do merge do PR #8. A revisão visual ainda permanece necessária para avaliar legibilidade, foco e enquadramento das imagens.
