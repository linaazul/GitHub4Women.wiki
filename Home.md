# Guia de Estudos sobre GitHub

Este repositório contém materiais de estudo sobre o GitHub. A seguir, você encontrará recursos sobre os principais conceitos e ferramentas oferecidas pela plataforma.

## Índice

- [Pull Requests (PR)](#pull-requests-pr)
- [Wiki](#wiki)
- [Discussions](#discussions)
- [Issues](#issues)
- [Branches](#branches)

---

## Pull Requests (PR)

Pull Requests (PRs) são usadas para propor alterações em um repositório. Eles permitem que você compare o código de uma branch com a branch principal (geralmente `main` ou `master`) e peça para revisar e mesclar as mudanças.

### Como criar um Pull Request

1. **Crie uma branch**: Crie uma branch para as mudanças que você quer fazer.
2. **Comite suas alterações**: Faça suas mudanças e comite-as.
3. **Abra o Pull Request**: Vá até o repositório e clique em "New Pull Request". Selecione a branch de origem e a de destino.

### Fluxo de trabalho

- **Revisão**: O PR pode ser revisado por outros membros da equipe.
- **Merge**: Após aprovação, o PR é mesclado (merge) na branch de destino.

---

## Wiki

A Wiki do GitHub permite criar documentação e guias de forma colaborativa dentro de um repositório.

### Como usar a Wiki

- Acesse a aba "Wiki" no seu repositório.
- Crie páginas com conteúdo relevante para o seu projeto ou estudo.
- Utilize Markdown para formatação de texto, listas, links, imagens e mais.

---

## Discussions

O GitHub Discussions é uma ferramenta de comunicação e colaboração dentro do repositório. Ele é útil para:

- **Discussões abertas**: Para resolver problemas e compartilhar ideias.
- **Perguntas e respostas**: Para tirar dúvidas sobre o projeto ou tecnologia.
- **Feedback**: Para obter sugestões sobre seu código ou abordagem.

### Como criar uma Discussion

1. Acesse a aba "Discussions" no seu repositório.
2. Clique em "New Discussion" e escolha o tipo de discussão (Pergunta, Ideia, etc.).
3. Escreva seu tópico e publique.

---

## Issues

As Issues são usadas para rastrear tarefas, bugs ou qualquer item que precise de atenção em seu projeto.

### Como criar uma Issue

1. Acesse a aba "Issues" no seu repositório.
2. Clique em "New Issue".
3. Descreva o problema ou tarefa, atribua tags e responsáveis, se necessário.

### Tipos de Issues

- **Bug**: Quando algo não está funcionando como esperado.
- **Tarefa**: Quando há uma ação específica a ser realizada.
- **Melhoria**: Quando se deseja melhorar algum aspecto do projeto.

---

## Branches

As branches são usadas para desenvolver novas funcionalidades sem afetar a branch principal.

### Como usar Branches

1. **Criar uma branch**: `git checkout -b nome-da-branch`
2. **Comitar as mudanças**: Faça as mudanças e commit com `git commit -m "mensagem"`.
3. **Push da branch**: Envie a branch para o repositório remoto com `git push origin nome-da-branch`.

### Trabalhando com Branches

- **Merge**: Mescle sua branch de volta na principal (geralmente `main`) após concluir as mudanças.
- **Pull Request**: Abra um PR para revisar e mesclar suas alterações.

---