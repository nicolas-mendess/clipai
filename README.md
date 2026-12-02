# ClipAI

**Uma proposta de plataforma para organizar e criar cortes de vídeos e transmissões ao vivo.**

## Sobre o projeto

O **ClipAI** é um projeto acadêmico desenvolvido para a disciplina de Desenvolvimento de Interfaces. A proposta é apresentar uma interface simples e intuitiva para uma plataforma que auxilia na identificação, organização e criação de cortes de vídeos longos e lives.

A ideia é permitir que o usuário indique um vídeo, descreva quais momentos gostaria de destacar e visualize exemplos de cortes organizados na plataforma.

Nesta versão, o foco está na interface e na demonstração do fluxo de utilização. O processamento real dos vídeos e a geração automática de cortes por inteligência artificial não estão implementados.

## Recursos da interface

A estrutura do protótipo contempla os seguintes elementos, conforme a implementação disponível no projeto:

- **Página inicial:** apresenta o ClipAI, sua finalidade e um acesso à área de criação de projeto.
- **Visão geral:** cartões com indicadores ilustrativos, como projetos e cortes planejados.
- **Como funciona:** explicação do fluxo proposto em etapas.
- **Novo projeto:** formulário demonstrativo para informar o nome do projeto, indicar um vídeo, escrever instruções e escolher um formato.
- **Meus cortes:** biblioteca visual com cartões de exemplos e campo de pesquisa, quando implementado.
- **Carrossel:** área de sugestões de ideias para cortes e conteúdos.
- **Contato:** formulário demonstrativo para nome, e-mail e mensagem.
- **Acessibilidade:** opções de apresentação, como ajuste do tamanho do texto e contraste, conforme os controles disponíveis na versão atual.
- **Tema claro e escuro:** opções de visualização da interface, caso estejam habilitadas no código.
- **Login demonstrativo:** tela visual de acesso, sem autenticação real ou gerenciamento de contas.
- **Rodapé:** identificação do projeto e links de navegação.

## Tecnologias utilizadas

| Tecnologia | Utilização |
|---|---|
| HTML5 | Estrutura e organização do conteúdo |
| CSS3 | Estilização, cores e layout |
| JavaScript | Interações da interface |

O projeto utiliza CSS próprio, sem dependência de frameworks CSS nesta versão.

## Estrutura dos arquivos

```text
clipai/
├── appsvideoscursos.jpg
├── index.html
├── script.js
├── style.css
└── youtubeshortslogo.jpg
```

- `index.html`: página principal do projeto.
- `style.css`: regras de estilo e apresentação visual.
- `script.js`: interações implementadas com JavaScript.
- `appsvideoscursos.jpg` e `youtubeshortslogo.jpg`: imagens utilizadas como recursos visuais.

## Como executar o projeto

O ClipAI é uma página estática. Não é necessário instalar dependências para abrir a versão atual.

1. Acesse o [repositório ClipAI](https://github.com/nicolas-mendess/clipai).
2. Clique em **Code** e escolha **Download ZIP**.
3. Extraia o arquivo em seu computador.
4. Abra a pasta extraída.
5. Execute o arquivo `index.html` em um navegador.


Abra o arquivo `index.html` no navegador. Também é possível abrir a pasta no Visual Studio Code e utilizar a extensão **Live Server**.

## Objetivo acadêmico

O desenvolvimento do ClipAI permite aplicar conhecimentos de estruturação HTML, estilização com CSS e implementação de interações com JavaScript. O projeto também considera aspectos de organização visual, usabilidade e acessibilidade no desenvolvimento de interfaces web.

## Melhorias futuras

Como evolução do protótipo, poderão ser estudadas e implementadas funcionalidades como:

- Upload e processamento real de vídeos.
- Transcrição automática de áudio.
- Identificação de momentos relevantes com inteligência artificial.
- Geração e edição de clipes.
- Armazenamento de projetos e resultados.

## Autor

**Nicolas Mendes**

- GitHub: [@nicolas-mendess](https://github.com/nicolas-mendess)
- Repositório: [github.com/nicolas-mendess/clipai](https://github.com/nicolas-mendess/clipai)
- Projeto acadêmico — Desenvolvimento de Interfaces
