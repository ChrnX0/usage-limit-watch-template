# Usage Limit Watch (template)

Get an alert when **your Claude plan usage** crosses a threshold, with no computer of yours turned on. This repository is a template: you make your own copy, add your own token, and GitHub checks your usage every 30 minutes.

*Português abaixo.*

## Set up (about 5 minutes, once)

1. Click **Use this template > Create a new repository**. A public copy runs GitHub Actions for free; a private one uses your included minutes (about 1,500 a month at this schedule, an estimate). Use the template rather than a fork: GitHub turns off schedules in forks.
2. On your computer, with [Claude Code](https://code.claude.com) installed, run `claude setup-token` and sign in. It prints a token that lasts about a year (it needs a Pro, Max or other Claude subscription).
3. In your new repository: **Settings > Secrets and variables > Actions > New repository secret**, name `CLAUDE_CODE_OAUTH_TOKEN`, value: the token.
4. Edit `.github/workflows/usage-limit-watch.yml` if you want another threshold (default 90%), window (`seven_day` or `five_hour`) or action (`issue`, `webhook`, `none`).
5. Test the delivery: **Actions > Usage Limit Watch > Run workflow**, tick "Only test the delivery". A TEST issue should appear.

That's it. When your usage crosses the threshold, an issue opens in your repository (and GitHub notifies you), once per window.

## What it does and does not do

- It runs the official Claude Code CLI, unmodified, with your token, and reads the usage that Claude Code itself reports. Your token never goes anywhere else.
- Each check is one tiny request to Haiku, a very small share of your plan.
- Percentages stay out of the log by default, so a public copy shows nothing about your usage. The issue title does include the percentage; change `issue-title` if you prefer.
- GitHub can run scheduled jobs late, and turns off schedules in public repositories after 60 days without activity. The workflow commits a date to `.github/keepalive` when the repository has been quiet for 45 days, to keep the schedule on.
- Independent project, not made or endorsed by Anthropic.

## More

Options and examples (webhook, waking a Claude Code routine): **[ChrnX0/claude-usage-watch](https://github.com/ChrnX0/claude-usage-watch)**.

---

## Português

Receba um aviso quando o **uso do seu plano do Claude** passar de um limite, sem nenhum computador seu ligado. Este repositório é um modelo: você cria a sua cópia, coloca o seu token, e o GitHub confere o seu uso a cada 30 minutos.

**Como configurar (uma vez, uns 5 minutos):**

1. Clique em **Use this template > Create a new repository**. Cópia pública roda o Actions de graça; privada usa os minutos incluídos (uns 1.500 por mês neste ritmo, estimativa). Use o modelo, não um fork: o GitHub desliga a agenda em forks.
2. No seu computador, com o [Claude Code](https://code.claude.com) instalado, rode `claude setup-token` e entre na sua conta. Ele mostra um token que dura cerca de um ano.
3. No repositório novo: **Settings > Secrets and variables > Actions > New repository secret**, nome `CLAUDE_CODE_OAUTH_TOKEN`, valor: o token.
4. Se quiser, mude em `.github/workflows/usage-limit-watch.yml` o limite (padrão 90%), a janela (`seven_day` ou `five_hour`) ou a ação (`issue`, `webhook`, `none`).
5. Teste o aviso: **Actions > Usage Limit Watch > Run workflow**, marcando "Only test the delivery". Deve aparecer uma issue de teste.

Pronto: quando o uso passar do limite, abre uma issue no seu repositório (e o GitHub te avisa), uma vez por janela. Só o Claude Code oficial, sem modificação, usa o seu token. As porcentagens ficam fora do log. Projeto independente, sem relação com a Anthropic.

## License

MIT
