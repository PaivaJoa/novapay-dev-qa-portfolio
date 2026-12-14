# novapay-dev-qa-portfolio
AI-agent-driven bug fix and regression testing on a serverless payments API on AWS (Python, AWS Lambda, Claude Code): root cause, failing test, fix, deploy, pull request.
# NovaPay — Correção de Bug e Testes de Regressão na AWS conduzidos com Agentes de IA

**Papel:** Software Engineer (Dev & QA) · **Contexto:** projeto prático baseado em um cenário real de fintech, plataforma de
pagamentos implantada na minha própria conta AWS · **Stack:** Python · AWS Lambda · API Gateway · DynamoDB · pytest ·
Claude Code · Git/GitHub

![Plataforma da solução](plataforma.png)
![Arquitetura da solução](architecture.png)


## O problema
Um lojista reportou uma diferença numa compra de $10.59: o recibo dizia **$10.59**, o dashboard registrou **$10.58**.
Numa plataforma de pagamentos, um centavo a menos é um defeito de precisão financeira. A regra do time para dinheiro:
todo valor é um número inteiro de centavos, nunca um float.

## O que eu fiz (dirigindo um time de agentes de IA)
- Montei um time de agentes de função no Claude Code (`qa-engineer` e `backend-developer`, definidos como arquivos em
  `.claude/agents/`) e um `CLAUDE.md` que diz a regra do dinheiro.
- Reproduzi o defeito com o carrinho exato: $4.85 + $3.55 + $2.19.
- Pedi ao agente `qa-engineer` que provasse o defeito com um teste de regressão que falhou (vermelho) antes de qualquer
  correção.
- Pedi ao agente `backend-developer` a análise de causa raiz e a correção da conta do dinheiro, numa branch só dele
  (`fix/one-cent-rounding`).
- Revisei cada plano antes de dizer go, revisei o pull request eu mesmo e fiz o merge.
- A minha parte, com as minhas palavras: [como você passou as instruções, o que você conferiu nos planos e no código].

## Resultados
- **Causa raiz encontrada:** o Python soma 4.85 + 3.55 + 2.19 como `10.589999999999998`, e o `int(price * 100)` cortou
  para 1058 centavos.
- **Correção:** dinheiro contado em centavos inteiros desde o início (`Decimal` com `ROUND_HALF_UP` explícito), no
  `app/api/novapay_api.py`.
- **Teste de regressão:** `1 failed` (`assert 1058 == 1059`) antes da correção, **8 passed** depois.
- **Validado de ponta a ponta no deploy no ar:** deploy com `novapay deploy`, mesma compra de novo: **$10.59** no
  recibo e no dashboard.
- **Entregue com revisão:** um pull request com a descrição em palavras simples, revisado e com merge feito.

## Evidências
| O que mostra | Print |
|---|---|
| O plano do agente e o meu "go" | ![plano](01-plano-e-go.png) |
| Os agentes e o CLAUDE.md com a regra do dinheiro | ![agentes](02-agentes-e-claude-md.png) |
| O defeito: recibo $10.59, dashboard $10.58 | ![bug](03-recibo-vs-dashboard.png) |
| O teste de regressão, vermelho e depois verde | ![teste](04-teste-vermelho-e-verde.png) |
| O dashboard no ar com $10.59 depois do deploy | ![no ar](05-dashboard-no-ar.png) |
| O pull request com merge e o histórico | ![pr](06-pr-e-historico.png) |

## Como funciona
1. Reproduzir o defeito com o carrinho exato numa cópia do app.
2. Provar o defeito com um teste que falha.
3. Corrigir a conta do dinheiro, rodar os testes até passarem, e fazer o deploy.
4. Comprar o mesmo carrinho de novo no app no ar, depois revisar e fazer o merge do pull request.

## O que eu aprendi
- [Dirigir agentes de IA funciona melhor com tarefas pequenas e explícitas: pedir um plano primeiro, definir o formato exato da resposta e só dizer "go" quando o plano estiver claro.]
- [Revisar o trabalho de um agente é conferir o plano e o diff, não só o resumo: quais arquivos mudam, se algo vai para commit ou deploy, e se algum segredo pode vazar.]
- [Dinheiro nunca é float: 10.59 não cabe exato em binário, então primeiro transforme o preço em texto em centavos inteiros e faça toda a conta com números inteiros. Um teste que confere os centavos exatos é o que impede esse bug de voltar.]

---
[Paiva] · [[link do seu LinkedIn](https://www.linkedin.com/in/joao-paiva-803a6012/)]

Construído na prática durante o AI Agents Bootcamp (The Cloud Bootcamp).
