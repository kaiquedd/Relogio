# Reflexão sobre o projeto integrador

## A experiência da dupla

Já tínhamos usado Git em alguns projetos da universidade. Nesta atividade, achamos interessante seguir o fluxo manualmente, etapa por etapa. Tivemos dúvidas ao ler o histórico com `git log`, gerenciar branches e decidir como dividir as mudanças entre os commits. Também tivemos dúvidas sobre o passo a passo na aba Issues do GitHub.

O projeto reuniu essas dúvidas em um mesmo fluxo. Usamos as issues para definir cada entrega, as branches para desenvolver as mudanças e o histórico de `main` para conferir o que entrou após cada pull request.

## O histórico é parte da entrega

O projeto começou com um commit que continha um README provisório. A decisão de preservar esse ponto de partida influenciou todo o fluxo. A meta de dez commits em `main` deixou espaço para nove mudanças novas, divididas em três pull requests. Cada commit passou a representar uma etapa que pode ser reconhecida pelo título e conferida pela diferença de arquivos.

O método de integração também afeta o resultado da atividade. O rebase levou cada mudança para `main` individualmente, com novos identificadores. Conferir a contagem depois de cada integração permitiu acompanhar a meta em três etapas, com 4, 7 e 10 commits.

## Issues, branches e revisão

Separar a estrutura da página, os ajustes visuais e a documentação deixou claro o que devia estar pronto em cada PR. A issue descrevia o resultado esperado, a branch reunia as mudanças e o PR mostrava o que seria integrado. A instrução `Closes #N` ligou o encerramento da issue à integração na branch principal.

Uma consequência dessa sequência foi que a primeira versão em `main` tinha o conteúdo completo antes do refinamento visual. Isso facilitou a leitura das mudanças de CSS no segundo PR. Em um projeto com mais pessoas trabalhando ao mesmo tempo, a mesma divisão exigiria combinar os arquivos compartilhados com antecedência para reduzir conflitos.

## A publicação faz parte da verificação

O endereço do site termina em `/Relogio/`. Por isso, a página referencia o CSS e as imagens com caminhos relativos. O teste em uma tela estreita e a navegação com Tab e Enter ajudaram a verificar o acesso ao conteúdo em condições diferentes da visualização em desktop.

Uma melhoria para outro projeto seria automatizar a conferência dos caminhos das imagens e dos links entre seções a cada PR. A revisão visual ainda seria necessária para avaliar legibilidade, foco e enquadramento das imagens.
