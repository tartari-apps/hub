# Hub de aplicativos: regras para alterar

Repositório PÚBLICO, servido pelo GitHub Pages em https://tartari-apps.github.io/hub/. O que entra em `main` vai ao ar em cerca de 1 minuto.

- Só nomes, links e capas. Nenhum dado pessoal, bancário, militar ou de cliente. Capas feitas com dados fictícios.
- Os aplicativos ficam no JSON de `<script id="dados">` (com a capa embutida) e as mesmas imagens em `capas/`.
- Ao mudar a página, subir a versão do cache em `sw.js`.
- Interface: fonte Figtree embutida, azul-ardósia #33485f, fundo branco e só tema claro, pelas variáveis do início do estilo, ícones Lucide, cartões de 20 px, toque de 44 px, contraste mínimo 4,5:1, texto em frase normal.

| App | Repositório | Como vai ao ar |
|---|---|---|
| Painel SALC | tartari-apps/painel-salc | automático no Railway ao entrar em `main` |
| Assessor | paulotartari05-cyber/assessor-licitacoes | Railway |
| Rotina | tartari-apps/rotina | gerador com senha, depois Netlify |
| Finanças | tartari-apps/financas | página privada no Claude |
