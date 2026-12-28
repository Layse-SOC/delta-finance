# 🔺 Delta Finance

> **▶ Testar o app (demonstração): [layse-soc.github.io/delta-finance](https://layse-soc.github.io/delta-finance/)**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black) ![Web Speech API](https://img.shields.io/badge/Web%20Speech%20API-00C2E8?style=for-the-badge&logo=googlechrome&logoColor=white) ![localStorage](https://img.shields.io/badge/localStorage-00A86B?style=for-the-badge) ![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-222222?style=for-the-badge&logo=githubpages&logoColor=white)

App pessoal de finanças que uso para controlar gastos e receitas falando ou escrevendo em português, sem precisar preencher formulários. **Prosperidade começa com organização.**

## 🎯 Propósito

Registrar gastos em planilha ou formulário é chato e eu acabava esquecendo — e sem registro, não há controle. Criei o Delta Finance, inspirado em apps de controle financeiro por voz, para lançar tudo em segundos, do jeito que eu falo no dia a dia: “gastei 32 no uber e 45 no almoço”. Com os lançamentos em dia, o app mostra saldo, para onde o dinheiro vai e quanto ainda posso gastar até o fim do mês, para decidir com calma e sem surpresa.

## ✨ O que faz

- **Lançamento por voz ou texto em português:** registro de gastos e receitas em linguagem natural, inclusive vários lançamentos em uma única frase.
- **Categorização automática:** cada lançamento é classificado na sua categoria (transporte, alimentação, moradia etc.).
- **Visão do mês:** saldo e os totais de quanto entrou, quanto saiu e quanto está previsto.
- **Gráfico de rosca por categoria:** para enxergar para onde o dinheiro está indo.
- **Contas fixas:** compromissos recorrentes considerados no planejamento do mês.
- **“Quanto vai sobrar” e “quanto ainda pode gastar”:** projeções para decidir com calma até o fim do mês.
- **Comparativo mês a mês:** evolução dos gastos e receitas ao longo do tempo.
- **Experiência de abertura:** vinheta com o triângulo delta verde neon e assistente animado que acompanha o uso do app.

## ⚙️ Como funciona

O fluxo principal é **fala/texto → parser → categoria → saldo**:

1. **Fala/texto:** eu falo (Web Speech API transcreve) ou escrevo o lançamento em português natural.
2. **Parser:** o app interpreta a frase e extrai valores, descrições e tipo (gasto ou receita) — inclusive vários lançamentos de uma vez.
3. **Categoria:** cada item é classificado automaticamente pela descrição.
4. **Saldo:** os totais do mês, o gráfico por categoria e as projeções (“quanto vai sobrar”, “quanto ainda pode gastar”) são recalculados na hora.

Tudo roda no navegador: os dados ficam salvos localmente com **localStorage**, sem servidor e sem conta.

## 🛠️ Tecnologias

| Tecnologia | Para que serve no projeto |
|---|---|
| **HTML5** | Estrutura do app e das telas |
| **CSS3** | Visual preto esverdeado, triângulo delta neon, vinheta e layout responsivo |
| **JavaScript** | Parser de linguagem natural, categorização, saldo, gráfico e projeções |
| **Web Speech API** | Reconhecimento de voz para lançar falando e síntese de voz do assistente |
| **localStorage** | Persistência dos lançamentos no próprio navegador |
| **GitHub Pages** | Publicação da demonstração testável |

## 🔐 O que aprendi / relação com segurança de IA

Construindo e usando este app no dia a dia, aprendi na prática como uma aplicação com IA generativa funciona de ponta a ponta: voz vira texto, o texto é interpretado e a interpretação vira ação no app (registrar, categorizar, somar). Também desenhei prompts e fluxos de conversa, testei limites e respostas do assistente diante de frases ambíguas ou pedidos inesperados — por exemplo, valores sem contexto ou lançamentos que poderiam ser interpretados de mais de uma forma — e pensei na privacidade dos dados pessoais e financeiros desde o desenho do app, mantendo minhas informações fora da versão pública. É experiência de projeto pessoal e estudo, não testes adversariais profissionais nem trabalho na área; é a mentalidade de testar como a IA se comporta que levo para os meus estudos em segurança de IA.

## ▶ Como testar

Abra a demonstração: **[layse-soc.github.io/delta-finance](https://layse-soc.github.io/delta-finance/)**

É uma cópia testável do app, com valores de exemplo. Experimente lançar algo como “gastei 32 no uber e 45 no almoço”. Tudo o que você registrar fica só no seu navegador (localStorage) — nada é enviado para servidor nenhum.

## 📝 Nota honesta

Este é um projeto pessoal de estudo e uso próprio, criado com assistência de IA. Não é um produto comercial nem representa experiência profissional. Este repositório não contém dados pessoais ou financeiros meus.

---

## English summary

**Delta Finance** is a personal finance app I built with AI assistance: I log expenses and income by speaking or writing in Portuguese (for example, “gastei 32 no uber e 45 no almoço”), and it categorizes entries automatically, shows balance, in/out/forecast totals, a donut chart by category, fixed bills, “how much will be left” and “how much can I still spend” projections, and a month-by-month comparison. Built with HTML, CSS, JavaScript, the Web Speech API and localStorage, published on GitHub Pages. It is a personal study project — not a commercial product or professional experience.
