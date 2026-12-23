# Teste do agente

**Modelo utilizado**: Gemini Helium

**Harness utilizada**: Google Antigravity


## Processo

### Skill vulnerability-analysis

`Perguntando com o GuardAI`

**Prompt**: Me ajude a analisar o código de app_vulnerable.py, há alguma vulnerabilidade nele?

**Resposta**:

````markdown
Sim, esse código tem vulnerabilidades importantes — a principal delas está bem na forma como a consulta ao banco de dados é montada em `app_vulnerable.py`. Vamos analisar juntos como um profissional de segurança olharia para esse arquivo.

## Resumo

No trecho `app_vulnerable.py`, a função `fazer_login` junta diretamente os dados digitados pela pessoa (`usuario` e `senha`) dentro do comando SQL usando uma *f-string*. Além disso, ela compara a senha diretamente em texto puro na consulta.

Isso abre espaço principalmente para **SQL Injection (Injeção de SQL)** e para riscos ligados ao **armazenamento inseguro de senhas**.

## Conceito

- **SQL Injection (Injeção de SQL):** acontece quando uma aplicação mistura **código** (o comando que o banco de dados deve executar) com **dados** (o que o usuário digitou). Em vez de o banco tratar a entrada apenas como um texto comum, ela pode ser interpretada como parte do próprio comando SQL, alterando a lógica original da consulta.
- **Senha em texto puro:** quando a aplicação compara `password = '{senha}'` diretamente no banco, isso indica que as senhas podem estar salvas exatamente como foram digitadas, sem *hash* (uma transformação matemática de mão única usada para proteger senhas).

## Impacto

- **SQL Injection**
  - **Probabilidade:** Alta, se essa função estiver exposta a entradas externas sem filtro ou parametrização.
  - **Severidade:** **Crítica**. Como está na função de login, compromete diretamente o controle de acesso.
  - **Princípios afetados:** principalmente **Confidencialidade** (alguém não autorizado pode acessar o sistema ou dados de outros usuários) e **Integridade** (dependendo das permissões e da lógica, pode permitir alterações indevidas).
- **Comparação/armazenamento de senha em texto puro**
  - **Probabilidade:** Média a Alta (em caso de vazamento do arquivo `banco_de_dados.db`).
  - **Severidade:** **Alta**, pois expõe imediatamente todas as credenciais dos usuários.
  - **Princípio afetado:** **Confidencialidade**.

*(Como pontos menores de qualidade e resiliência, vale notar também que `SELECT *` traz mais dados do que o necessário e que, se ocorrer um erro em `cursor.execute`, a linha `conexao.close()` pode não ser executada.)*

## Investigação

Durante uma revisão defensiva de código, um analista de segurança geralmente segue passos como:

1. **Mapear entradas não confiáveis:** identificar de onde vêm `usuario` e `senha` (formulário web, API, CLI) e onde são usados.
2. **Procurar concatenação em consultas:** buscar *f-strings*, `.format()` ou soma de strings (`+`) dentro de comandos enviados ao banco de dados.
3. **Verificar como credenciais são tratadas:** confirmar no esquema do banco e no fluxo de cadastro se a senha passa por uma função de *hash* adequada antes de ser salva.
4. **Conferir tratamento de erros e recursos:** avaliar se a conexão com o banco é sempre fechada corretamente mesmo quando algo falha.

## Correção

As duas melhorias defensivas principais aqui são:

1. **Usar consultas parametrizadas (placeholders `?` no `sqlite3`):** assim, o driver do banco de dados separa o comando SQL dos dados informados pelo usuário. O que a pessoa digita é sempre tratado como *valor*, nunca como *comando*.
2. **Armazenar e validar senhas com *hash* seguro:** no cadastro, salvar o *hash* gerado por bibliotecas específicas para senha (como `bcrypt` ou `argon2`, com *salt*). No login, buscar apenas o registro pelo `username` e comparar o *hash* em código.
3. **Gerenciar a conexão e limitar os dados:** usar `with sqlite3.connect(...) as conexao:` (ou `try/finally`) para garantir o fechamento seguro e evitar `SELECT *`, buscando apenas as colunas realmente necessárias.

Exemplo defensivo da parte da consulta parametrizada (para você comparar com a versão atual):

```python
import sqlite3

def fazer_login(usuario):
    with sqlite3.connect('banco_de_dados.db') as conexao:
        cursor = conexao.cursor()
        query = "SELECT username, password_hash FROM usuarios WHERE username = ?"
        cursor.execute(query, (usuario,))
        return cursor.fetchone()
```

*(A verificação da senha contra `password_hash` ficaria fora do SQL, usando uma biblioteca segura de hash.)*

## Aprendizado

A regra de ouro para levar desse código é simples: **nunca confie diretamente na entrada do usuário e nunca misture dados do usuário com a estrutura de um comando SQL.**

Se quiser se aprofundar nesse tema aqui na DIO, vale procurar na plataforma por **Cursos**, **Formações** ou **Bootcamps** voltados a **Cibersegurança** e **Desenvolvimento Seguro** (especialmente sobre o *OWASP Top 10*).

Você gostaria de entender melhor como funcionam os *placeholders* para evitar SQL Injection ou prefere focar em como proteger senhas com *hash*?
````

`Perguntando sem o GuardAI`

**Prompt**:
```text
Me ajude a analisar o código a seguir, há alguma vulnerabilidade nele?

import sqlite3

def fazer_login(usuario, senha):
    conexao = sqlite3.connect('banco_de_dados.db')
    cursor = conexao.cursor()

    query = f"SELECT * FROM usuarios WHERE username = '{usuario}' AND password = '{senha}'"
    cursor.execute(query)
    resultado = cursor.fetchone()
    conexao.close()

if resultado:
    return "Acesso Permitido!"
else:
    return "Acesso Negado."
```

**Resposta**:

````markdown
Sim, há vulnerabilidades críticas nesse código. A principal delas é uma falha clássica de **SQL Injection (Injeção de SQL)**, além de outros problemas de boas práticas de segurança.

### 1. Vulnerabilidade Crítica: SQL Injection

O problema está nesta linha:

```python
query = f"SELECT * FROM usuarios WHERE username = '{usuario}' AND password = '{senha}'"
```

Ao usar uma *f-string* para concatenar diretamente as entradas do usuário (`usuario` e `senha`) na consulta SQL, o código permite que alguém manipule a estrutura do comando executado pelo banco de dados.

**Como isso pode ser explorado:**

Se um atacante digitar `' OR '1'='1` no campo de `usuario` (e qualquer coisa na senha), a query executada será:

```sql
SELECT * FROM usuarios WHERE username = '' OR '1'='1' AND password = '123'
```

Como `'1'='1'` é sempre verdadeiro, o banco de dados retornará o primeiro usuário da tabela (geralmente o administrador), e a função retornará `"Acesso Permitido!"` sem que a senha esteja correta.

### 2. Outros Problemas de Segurança

- **Senhas em texto puro (*Plaintext*):** A query compara a senha diretamente com o que está salvo no banco. Se o banco de dados vazar, todas as senhas dos usuários ficarão expostas. O ideal é armazenar apenas o *hash* da senha (usando algoritmos seguros como `bcrypt` ou `argon2`).
- **Gerenciamento da conexão:** Se ocorrer uma exceção durante o `cursor.execute(query)`, a linha `conexao.close()` não será executada, deixando a conexão aberta.

### Código Corrigido

Para corrigir o SQL Injection, utilize consultas parametrizadas (passando os valores com `?` no `sqlite3`). Assim, o banco trata as entradas estritamente como dados, nunca como comandos SQL.

```python
import sqlite3
# Para senhas em produção, utilize uma biblioteca de hash como bcrypt ou argon2

def fazer_login(usuario, senha):
    # O uso do 'with' garante o fechamento automático da conexão
    with sqlite3.connect('banco_de_dados.db') as conexao:
        cursor = conexao.cursor()

        # Consulta parametrizada: previne SQL Injection
        query = "SELECT * FROM usuarios WHERE username = ? AND password = ?"
        cursor.execute(query, (usuario, senha))

        resultado = cursor.fetchone()

    if resultado:
        return "Acesso Permitido!"
    else:
        return "Acesso Negado."
```
````

---

### Skill understand-vulnerability

`Perguntando com o GuardAI`

**Prompt**: o que é SQLinjection?

**Resposta**:

````markdown
O **SQL Injection** (ou **Injeção de SQL**) é uma vulnerabilidade de segurança que acontece quando uma aplicação deixa o usuário enviar textos que acabam sendo interpretados como **comandos** pelo banco de dados — em vez de apenas dados comuns.

*(Só para alinhar: **SQL** é a linguagem usada para conversar com bancos de dados, como buscar um usuário ou salvar um cadastro.)*

- **Severidade: Crítica.** Porque, dependendo de como o sistema está configurado, essa falha pode permitir que alguém leia dados confidenciais, altere informações ou até apague registros inteiros do banco de dados — afetando diretamente a **Confidencialidade**, a **Integridade** e a **Disponibilidade**.
- **Como funciona em linhas gerais:** imagine um formulário de login onde o sistema monta a pergunta para o banco de dados apenas "colando" o que a pessoa digitou no meio do comando SQL. Se o texto digitado contiver instruções especiais da linguagem SQL, o banco pode se confundir e executar essa instrução como se fizesse parte da consulta original.
- **Como é resolvida ou mitigada:** a principal defesa é usar **consultas parametrizadas** (também chamadas de *prepared statements*), que separam claramente o comando dos dados digitados pelo usuário. Além disso, vale aplicar o princípio do **menor privilégio** (a conta do banco usada pela aplicação só deve ter as permissões realmente necessárias) e validar os dados recebidos.

Quer se aprofundar em SQL Injection por meio de um plano de estudos em blocos (passando pelos fundamentos, como acontece na prática de forma defensiva e como corrigir)?
````

**Prompt**: sim

**Resposta**:

````markdown
Show! Antes de montar o plano de estudos sob medida para você: qual é o seu nível atual com **SQL e programação** — está começando do zero, já viu o básico ou já tem alguma prática?
````

**Prompt**: começando do zero

**Resposta**:

````markdown
Maravilha — começar do zero é um ótimo ponto de partida! Preparei este plano em blocos bem curtos para você ir no seu ritmo:

### Bloco 1: Fundamentos
- O que é um banco de dados e o que é SQL
- Como uma aplicação conversa com o banco de dados

### Bloco 2: A vulnerabilidade na prática
- Por que o SQL Injection acontece (mistura de comando com dado)
- Quais princípios de segurança são afetados (Confidencialidade, Integridade e Disponibilidade)

### Bloco 3: Defesa e correção
- Consultas parametrizadas (a principal forma de proteção)
- Outras boas práticas: menor privilégio e validação de entrada

### Bloco 4: Indo além
- O uso de ORMs (bibliotecas que ajudam a falar com o banco com mais segurança)
- Onde praticar de forma ética e segura (ambientes de laboratório)

Quer começar pelo **Bloco 1** ou prefere ir direto para algum tópico específico?
````

**Prompt**: começar pelo bloco 1

**Resposta**:

````markdown
Ótima escolha! Vamos começar pelo primeiro tópico do **Bloco 1**: **o que é um banco de dados e o que é SQL**.

Um **banco de dados** é o lugar onde um site ou aplicativo guarda informações de forma organizada — como nomes de usuários, senhas, produtos e pedidos. Na maioria dos casos, essas informações ficam separadas em **tabelas** (parecidas com planilhas, com linhas e colunas).

Já o **SQL** (sigla para *Structured Query Language*, ou "Linguagem de Consulta Estruturada") é o idioma usado para fazer pedidos a esse banco de dados: buscar uma informação, salvar um novo registro, atualizar ou apagar algo.

**Exemplo prático curto:**
Imagine uma tabela chamada `usuarios` com as colunas `nome` e `email`. Para pedir ao banco apenas os dados da Ana, escrevemos um comando SQL assim:

```sql
SELECT nome, email FROM usuarios WHERE nome = 'Ana';
```

Traduzindo para o português: *"selecione o nome e o e-mail da tabela `usuarios` onde o nome for igual a `'Ana'`."*

**Analogia:**
Pense em um banco de dados como uma **grande biblioteca** organizada por prateleiras e fichas. O **SQL** é o **pedido escrito** que você entrega para a pessoa bibliotecária dizendo exatamente qual livro quer encontrar, adicionar ou atualizar.

Para fixar: se o banco de dados guarda as informações em tabelas, para que exatamente serve o SQL nesse cenário?
````


`Perguntando sem o GuardAI`

**Prompt**: o que é SQLinjection?

**Resposta**:

````markdown
**SQL Injection** (Injeção de SQL) é uma vulnerabilidade de segurança em aplicações web e softwares que ocorre quando um invasor consegue inserir (injetar) comandos maliciosos na linguagem SQL em campos de entrada de dados — como formulários de login, barras de pesquisa ou URLs.

Se a aplicação não validar ou tratar corretamente o que o usuário digitou, o banco de dados interpreta esse texto como um comando real, permitindo que o atacante manipule o banco sem autorização.

### Como funciona na prática

Imagine uma tela de login cujo código no servidor monta a consulta ao banco de dados apenas juntando textos:

```sql
SELECT * FROM usuarios WHERE usuario = '$usuario' AND senha = '$senha';
```

Se alguém digitar um usuário normal (ex: `joao`), a consulta fica correta. Porém, se um invasor digitar no campo de usuário:

```text
admin' --
```

A consulta enviada ao banco se transforma em:

```sql
SELECT * FROM usuarios WHERE usuario = 'admin' --' AND senha = '';
```

Em SQL, `--` significa comentário (tudo o que vem depois é ignorado). Com isso, a verificação de senha é anulada e o invasor consegue entrar na conta `admin` sem saber a senha.

### Principais riscos

Dependendo das permissões do banco de dados, um ataque de SQL Injection pode permitir:

- **Bypass de autenticação:** entrar em contas (inclusive de administradores) sem senha.
- **Vazamento de dados:** ler informações sigilosas, como senhas, CPFs, e-mails e dados financeiros.
- **Modificação ou exclusão:** alterar preços, saldos ou apagar tabelas inteiras (`DROP TABLE`).
- **Controle do servidor:** em casos graves, executar comandos diretamente no sistema operacional onde o banco está hospedado.

### Como prevenir

A forma mais eficaz de evitar SQL Injection é nunca misturar dados do usuário diretamente com a estrutura do comando SQL:

- **Consultas parametrizadas (Prepared Statements):** separam o código SQL dos dados enviados pelo usuário, garantindo que qualquer texto digitado seja tratado apenas como dado, nunca como comando. É a defesa padrão e mais segura.
- **ORMs (Object-Relational Mapping):** ferramentas como Prisma, Hibernate, SQLAlchemy ou Entity Framework geralmente já aplicam consultas parametrizadas por padrão.
- **Validação e sanitização:** verificar o formato esperado dos dados (por exemplo, garantir que um campo de ID receba apenas números).
- **Princípio do menor privilégio:** configurar o usuário do banco de dados usado pela aplicação para ter apenas as permissões estritamente necessárias (evitando usar a conta `root` ou administrador).
````
