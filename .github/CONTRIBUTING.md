# Guia de contribuição

Este guia vale para os projetos da Caramelo Tech. Se o repositório tiver um guia próprio, siga o dele.

Você pode contribuir sem escrever código: corrigir um texto, relatar um bug e sugerir uma ideia também contam.

## 🐛 Relatar um bug

1. Veja na aba **Issues** do projeto se alguém já relatou o problema.
2. Se ninguém relatou, abra uma issue com o template **Bug Report**.
3. Conte o que você fez, o que esperava e o que aconteceu. Se houver mensagem de erro, copie o texto completo.

Se o erro estiver em um texto da documentação ou de um lab, use o template **Docs Fix**.

## 💡 Sugerir uma ideia

1. Veja na aba **Issues** do projeto se a ideia já está lá. Se estiver, comente nela.
2. Se não estiver, abra uma issue com o template **Feature Request** e explique que problema ela resolve. Para propor um tema ou exercício em um lab, use o **New Content**.

Se a ideia ainda está crua ou vale para mais de um projeto, comece pelas [Discussions](https://github.com/orgs/caramelotech/discussions).

## 🔧 Enviar uma mudança

Se a mudança for grande, abra uma issue antes para combinar o caminho. Correções pequenas podem ir direto para o pull request.

Se não souber por onde começar, procure na aba **Issues** a etiqueta `good first issue`. Ela marca tarefas pequenas. Se não houver nenhuma, pergunte nas [Discussions](https://github.com/orgs/caramelotech/discussions).

1. Faça um fork do repositório, que é uma cópia dele na sua conta do GitHub.
2. Clone o seu fork e siga o README do projeto para rodar na sua máquina.
3. Crie uma branch:

   ```bash
   git checkout -b fix/link-quebrado
   ```

4. Faça a mudança e teste.
5. Crie o commit:

   ```bash
   git commit -m "fix: corrige link do guia de instalação"
   ```

6. Envie a branch para o seu fork:

   ```bash
   git push origin fix/link-quebrado
   ```

7. Abra um pull request no repositório original e preencha o template.

## Nomes de commits e branches

Os commits seguem o [Conventional Commits](https://www.conventionalcommits.org/pt-br/), um padrão em que a mensagem começa pelo tipo da mudança.

| Commit | Quando usar | Branch |
| --- | --- | --- |
| `feat:` | Funcionalidade nova | `feature/` |
| `fix:` | Correção de bug | `fix/` |
| `docs:` | Documentação | `docs/` |
| `refactor:` | Mudança no código que mantém o comportamento | `refactor/` |
| `test:` | Testes novos ou corrigidos | |
| `chore:` | Manutenção, como atualizar dependências | |

## Código de conduta

Ao contribuir, você concorda em seguir o nosso [código de conduta](CODE_OF_CONDUCT.md).

## Dúvidas

Pergunte nas [Discussions](https://github.com/orgs/caramelotech/discussions) ou pelo Instagram, em [@caramelo_tech](https://www.instagram.com/caramelo_tech).

Valeu por contribuir com a Caramelo 💛
