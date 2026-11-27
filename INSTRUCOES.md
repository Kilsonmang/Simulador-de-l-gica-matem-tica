# Instruções de Uso e Publicação no GitHub

Este documento explica:
1. Como usar todas as funções do **Treinador Interativo de Lógica Matemática** (`index.html`).
2. Como publicar esta pasta no **GitHub** e ativar o **GitHub Pages** passo a passo.

---

## Parte 1 — Como funciona o programa

### Como abrir localmente
1. Abra a pasta `treinador-logica-matematica`.
2. Dê um clique duplo no arquivo `index.html` para abri-lo em qualquer navegador (Chrome, Edge, Firefox, Safari).
3. Funciona **100% offline**, sem instalar dependências e sem precisar de servidor.

### Cabeçalho e tema visual
- **Placar no topo:** exibe `Acertos no Simulado` e `Aproveitamento (%)` em tempo real.
- **Botão `Tema: Claro / Escuro`:** alterna entre modo claro e escuro apenas na memória da aba atual.

---

### Aba 1 — Simulado de Prova (15 questões)
1. Use **Filtrar tema** para praticar tudo ou escolher uma área:
   - *Proposições, Princípios e Conectivos*
   - *Tabela-Verdade e Classificação*
   - *Equivalências, Negações e De Morgan*
   - *Regras de Dedução (Inferência)*
2. Clique em **Ver dica antes de responder** se precisar de um direcionamento sem ver a resposta.
3. Clique na alternativa desejada:
   - Verde = correta; Vermelho = incorreta.
   - A explicação detalhada aparece logo abaixo.
4. Use **Embaralhar** para treinar em ordem aleatória e **Reiniciar placar** para começar uma nova bateria.

---

### Aba 2 — Laboratório de Tabela-Verdade
Permite gerar tabelas-verdade automaticamente ou praticar preenchendo a última coluna:

1. **Montagem da fórmula:**
   - Aceita as variáveis **`p`**, **`q`** e **`r`**.
   - Você pode usar os botões da barra **Inserir** ou digitar no teclado:

   | Operação lógica | Símbolo | Atalho no teclado |
   |---|---|---|
   | Negação (não) | `~` | `~` ou `!` |
   | Conjunção (e) | `∧` | `&` ou `&&` |
   | Disjunção inclusiva (ou) | `∨` | `\|` ou `\|\|` |
   | Disjunção exclusiva (ou... ou...) | `⊻` | `⊕` |
   | Condicional (se... então) | `→` | `->` |
   | Bicondicional (se e somente se) | `↔` | `<->` |

2. **Exemplos prontos:** clique nos botões de **Exemplos da apostila** (`~(p ∧ ~q)`, `p → ~p`, `Contrapositiva`, `De Morgan (∧)`, `Negação de →`, `Modus Ponens`, `3 variáveis (p.34)`).
3. **Ordem de precedência aplicada:** `()` → `~` → `∧` → `∨` / `⊻` → `→` → `↔`.
4. **Modo Desafio:**
   - Marque **Modo Desafio (preencher última coluna)**.
   - A classificação final fica escondida e cada linha da última coluna ganha um botão **`?`**.
   - Clique para alternar entre **`V`** e **`F`** e clique em **Conferir minha tabela** para corrigir linha por linha (ou em **Revelar tudo** para ver o gabarito).

---

### Aba 3 — Flashcards de Equivalências
1. Leia a pergunta do cartão.
2. Tente responder de cabeça.
3. Clique no cartão para revelar a fórmula equivalente e a explicação.
4. Navegue pelos 8 cartões com **← Anterior** e **Próximo cartão →**.

---

## Parte 2 — Como publicar esta pasta no GitHub

> **Dica importante:** antes de publicar, abra os arquivos `PRIVACIDADE_E_TERMOS.md`, `LICENSE` e `README.md` e preencha seu nome/usuário e e-mail nos campos marcados com `[...]`.

### Passo 1: Copie a pasta (opcional, se quiser fora do repositório atual)
Se você quiser manter um repositório separado só para este projeto, copie a pasta `treinador-logica-matematica` para o local onde você guarda seus repositórios (por exemplo, `Documents\treinador-logica-matematica`).

### Passo 2: Crie o repositório no GitHub
1. Acesse `https://github.com/new`.
2. Dê o nome `treinador-logica-matematica`.
3. Deixe **desmarcada** a opção de criar README/License automáticos (esta pasta já contém os seus).
4. Clique em **Create repository**.

### Passo 3: Envie os arquivos pelo terminal (dentro da pasta `treinador-logica-matematica`)
```bash
git init
git add .
git commit -m "feat: versão inicial do Treinador de Lógica Matemática com conformidade LGPD"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/treinador-logica-matematica.git
git push -u origin main
```

### Passo 4: Publique grátis no GitHub Pages (opcional)
1. No repositório do GitHub, abra **Settings** → **Pages**.
2. Em **Build and deployment**, escolha **Deploy from a branch**.
3. Selecione a branch **`main`** e a pasta **`/ (root)`**, depois clique em **Save**.
4. Em poucos minutos, o programa ficará acessível online em:
   `https://SEU_USUARIO.github.io/treinador-logica-matematica/`
