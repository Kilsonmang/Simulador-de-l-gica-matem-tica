# Política de Privacidade e Termos de Uso (Conformidade LGPD)

**Aplicação:** Treinador Interativo de Lógica Matemática (`index.html`)  
**Base legal de referência:** Lei Geral de Proteção de Dados Pessoais — **LGPD (Lei nº 13.709/2018)**  
**Última atualização:** 27 de novembro de 2026

> **Aviso ao mantenedor antes de publicar no GitHub:** preencha os campos entre colchetes `[...]` na Seção 6 (Identificação e Canal de Contato) com seus dados antes de tornar o repositório público.

---

## Parte I — Política de Privacidade (LGPD)

### 1. Compromisso com a Privacidade desde a Concepção (*Privacy by Design*)
O **Treinador Interativo de Lógica Matemática** foi desenvolvido seguindo os princípios da **LGPD (Art. 6º)**, especialmente os princípios da **finalidade**, **adequação**, **necessidade** (minimização de dados), **transparência** e **segurança**.

A aplicação executa **100% no lado do cliente (*client-side*)**, com código HTML, CSS e JavaScript totalmente autossuficientes (sem scripts externos, sem CDNs de terceiros e sem comunicação com servidores de backend).

### 2. Ausência de Tratamento de Dados Pessoais pela Aplicação
Nos termos do **Art. 5º, incisos I, II e X da LGPD**, esta aplicação **não realiza coleta, armazenamento, acesso, transmissão ou qualquer outro tratamento de dados pessoais ou dados pessoais sensíveis**:
- Não exige cadastro, login, nome, e-mail, CPF ou qualquer identificador pessoal.
- Não grava informações em cookies, `localStorage`, `sessionStorage` ou bancos de dados.
- Não utiliza ferramentas de telemetria, rastreamento (*tracking*), pixels ou *analytics*.
- Não carrega fontes, scripts ou folhas de estilo de terceiros — evitando até mesmo o envio indireto de endereço IP para servidores de CDN externos.
- Todo o estado da sessão (respostas marcadas, acertos no simulado, tema visual e fórmulas testadas) permanece apenas na **memória volátil (RAM)** da aba do navegador e é descartado automaticamente ao atualizar ou fechar a página.

### 3. Dados de Crianças e Adolescentes (Art. 14 da LGPD)
Por não coletar nem armazenar qualquer dado pessoal, o uso da aplicação não envolve tratamento de dados de crianças ou adolescentes, sendo segura para estudantes de todas as idades.

### 4. Hospedagem em Plataformas de Terceiros (ex.: GitHub Pages)
Caso este projeto seja publicado e acessado online por meio de serviços de hospedagem estática como o **GitHub Pages** (mantido pela GitHub, Inc.):
- O **código da aplicação** continua não coletando nenhum dado pessoal.
- Contudo, a **infraestrutura de hospedagem** (servidor web que entrega o arquivo `index.html` ao seu navegador) pode registrar automaticamente logs técnicos de acesso, como **endereço IP**, data/hora da requisição e tipo de navegador (*User-Agent*), para fins de segurança, entrega de rede e proteção contra abusos, sob responsabilidade da respectiva plataforma hospedeira e conforme a Política de Privacidade do GitHub (`https://docs.github.com/pt/site-policy/privacy-policies/github-general-privacy-statement`).
- Caso o usuário prefira evitar até mesmo logs de infraestrutura de hospedagem, basta baixar os arquivos do repositório e abrir o `index.html` diretamente no navegador a partir do computador local (`file://`).

### 5. Direitos dos Titulares (Art. 18 da LGPD)
Embora a aplicação em si não armazene nem trate dados pessoais (não havendo base de dados do usuário para consulta, correção ou eliminação pela aplicação), o usuário tem garantido o direito de obter esclarecimentos transparentes sobre o funcionamento técnico deste software a qualquer momento pelo canal abaixo.

### 6. Identificação do Mantenedor e Canal de Contato (Art. 9º e Art. 41 da LGPD)
- **Responsável pela manutenção do repositório:** `[Seu Nome ou Usuário do GitHub]`
- **Canal de contato para dúvidas sobre privacidade ou conteúdo:** `[Seu e-mail de contato ou link para Issues do repositório no GitHub]`

*(Nota: conforme o Art. 4º, inciso I da LGPD, a lei não se aplica ao tratamento realizado por pessoa natural para fins exclusivamente particulares e não econômicos. Ainda assim, este projeto adota integralmente as boas práticas de transparência e minimização previstas na legislação.)*

---

## Parte II — Termos de Uso

### 1. Finalidade Educacional
Este programa é uma ferramenta gratuita e complementar de estudo e revisão para **Lógica Matemática (Unidade I)**, baseada nos conteúdos da apostila *Lógica Matemática* (UNIP Interativa, pp. 13–68).

### 2. Licença e Uso Permitido
Este repositório adota a **Licença MIT** (consulte o arquivo `LICENSE`). Você pode usar, copiar, estudar, modificar e distribuir o código-fonte para fins educacionais ou pessoais, mantendo o aviso de direitos autorais e a isenção de garantias da licença.

### 3. Isenção de Responsabilidade
- O software é fornecido **"no estado em que se encontra" (*as is*)**, sem garantias de aprovação em provas, disciplinas ou concursos.
- O material não substitui aulas, bibliografias oficiais nem orientações do professor da disciplina.
- Recomenda-se sempre conferir a notação simbólica adotada pela sua instituição ou banca examinadora.

### 4. Referências Didáticas
Os conceitos e exemplos adaptados têm como referência a apostila *Lógica Matemática* (UNIP Interativa, Prof. Angel Antonio Gonzalez Martinez e Prof. Ákio Nogueira Barbosa) e questões de domínio público citadas no material didático (estilo ICMS e SAE-PE).

### 5. Atualizações
Estes Termos e esta Política de Privacidade devem ser atualizados pelo mantenedor caso o programa passe a utilizar cookies, armazenamento persistente (`localStorage`), APIs externas, formulários ou qualquer coleta de dados pessoais no futuro.
