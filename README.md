# Treinador Interativo de Lógica Matemática (Unidade I)

Aplicação web estática, gratuita e **100% offline-first** para estudar e praticar **Lógica Matemática (Unidade I — Lógica Proposicional)**. Desenvolvida para revisão rápida de provas, sem dependências externas e em conformidade com a **LGPD (Lei nº 13.709/2018)**.

---

## Funcionalidades

- **Simulado de Prova (15 questões):**
  - Filtro por tema (*Proposições e Conectivos*, *Tabela-Verdade e Classificação*, *Equivalências e De Morgan*, *Regras de Dedução*).
  - Botão **Ver dica antes de responder** para conduzir o raciocínio antes da escolha.
  - Gabarito comentado imediato, embaralhamento e placar de aproveitamento em tempo real.
- **Laboratório de Tabela-Verdade:**
  - *Parser* próprio em JavaScript para fórmulas com `p`, `q` e `r` e os conectivos `~`, `∧`, `∨`, `⊻`, `→`, `↔` (com suporte a atalhos de teclado: `!`, `&&`, `||`, `->`, `<->`).
  - Geração automática de colunas intermediárias, contagem de linhas (`2ⁿ`) e classificação em **Tautologia**, **Contradição** ou **Contingência**.
  - **Modo Desafio:** oculta a coluna final para o estudante preencher `V`/`F` e conferir seus acertos.
- **Flashcards de Equivalências (8 cartões):**
  - Revisão rápida de Contrapositiva, `p → q ⇔ ~p ∨ q`, Leis de De Morgan, negação da condicional, negação da bicondicional, *Modus Tollens* e pegadinhas clássicas.
- **Tema Claro e Escuro:** alternância direta na interface, sem uso de cookies ou armazenamento persistente.

---

## Como usar

### Uso local (recomendado para privacidade total)
1. Baixe ou clone este repositório.
2. Abra o arquivo `index.html` diretamente no navegador.

### Publicação no GitHub Pages
Veja o passo a passo completo em [`INSTRUCOES.md`](./INSTRUCOES.md).

---

## Estrutura do Repositório

```text
treinador-logica-matematica/
├── index.html               # Aplicação completa (HTML + CSS + JS autossuficientes)
├── INSTRUCOES.md            # Manual de uso e guia de publicação no GitHub
├── PRIVACIDADE_E_TERMOS.md  # Política de Privacidade (LGPD) e Termos de Uso
├── README.md                # Documentação principal do projeto
├── LICENSE                  # Licença MIT
└── .gitignore               # Arquivos ignorados pelo Git
```

---

## Privacidade e Conformidade com a LGPD

Este software foi projetado com **Privacy by Design** e segue a **Lei nº 13.709/2018 (LGPD)**:
- **Zero coleta de dados pessoais:** não há formulários, contas, cookies, `localStorage`, `sessionStorage` ou *analytics*.
- **Zero requisições externas:** todo o CSS e JavaScript estão incorporados no `index.html`, evitando inclusive o envio de endereço IP para CDNs de terceiros.
- **Transparência:** o documento [`PRIVACIDADE_E_TERMOS.md`](./PRIVACIDADE_E_TERMOS.md) detalha o funcionamento em memória volátil e diferencia a execução local de eventuais logs de infraestrutura quando hospedado em serviços como o GitHub Pages.

---

## Referência Didática

Conteúdo estruturado com base na Unidade I da apostila *Lógica Matemática* (UNIP Interativa, pp. 13–68), incluindo proposições, princípios fundamentais, conectivos, tabelas-verdade, equivalências, Leis de De Morgan e regras de inferência.

## Licença

Distribuído sob a licença **MIT**. Consulte o arquivo [`LICENSE`](./LICENSE) para mais detalhes.

---

**Mantenedor:** `[Seu Nome ou Usuário do GitHub]`  
**Contato:** `[Seu e-mail ou link para Issues do repositório]`
