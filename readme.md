# Página de Login

Tela de login feita com **HTML e CSS puros**, sem frameworks e sem dependências.

> ⚠️ Itens marcados com `TODO` precisam ser conferidos contra o código antes de publicar.

---

## O que é

Uma página única com formulário de login (e-mail e senha). O projeto é só a interface: **não há backend**, então o formulário não autentica ninguém de verdade.

## Funcionalidades

- Formulário com campos de e-mail e senha
- Estilização feita em CSS próprio (`style.css`)
- `TODO`: responsivo para celular? Confirmar abrindo no modo dispositivo do navegador (F12)
- `TODO`: validação dos campos (se usar `required` e `type="email"` no HTML, a validação básica já vem do navegador)

## O que NÃO faz

- Cadastro de usuário
- Recuperação de senha
- Verificação real de senha (não existe servidor)
- Páginas internas após o login

---

## Tecnologias

- HTML5
- CSS3

---

## Como rodar

Não precisa instalar nada.

**Opção 1: direto no navegador**

Dê dois cliques no arquivo `index.html`.

**Opção 2: com Live Server (VS Code)**

1. Instale a extensão **Live Server**
2. Clique com o botão direito em `index.html` e escolha **Open with Live Server** (ou clique em **Go Live** na barra inferior)

**Como saber que funcionou:** a tela de login abre no navegador, e com o Live Server ela recarrega sozinha quando você salva um arquivo.

---

## Estrutura do projeto

```
.
├── img/
├── index.html
├── style.css
└── readme.md
```

---

## Segurança

- Nunca coloque senhas, tokens ou chaves de API no código nem no repositório
- Para testes, use **dados fictícios**, nunca credenciais reais
- Validação no frontend não protege nada sozinha: a verificação real de senha precisa acontecer em um servidor

---

## Próximos passos

- [ ] Adicionar JavaScript para validar os campos e mostrar mensagens de erro
- [ ] Conectar a um backend de autenticação (ex.: Supabase Auth)
- [ ] Estado de carregamento no botão de entrar
- [ ] Testar em celulares de tamanhos diferentes

---

## Autor

**Luiz Otávio** — [github.com/luiz23-lgtm](https://github.com/luiz23-lgtm)