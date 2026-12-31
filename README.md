# Cerâmica Friburgo · API de produtos

**Java 21 · Spring Boot · Spring Data JPA · PostgreSQL**

Esta API fornece os dados do catálogo da Cerâmica Friburgo. O site consulta a lista de blocos, lajotas e canaletas, e a equipe usa o painel administrativo para cadastrar produtos, corrigir medidas e remover itens do catálogo.

[Front-end em React e painel administrativo](https://github.com/JoaoKDS/ceramica-friburgo-frontend) · [Código Java](src/main/java) · [Dependências](pom.xml)

## Como o catálogo funciona

O front-end consulta `GET /produtos` para exibir os itens disponíveis. O cliente escolhe os materiais e as quantidades no navegador e abre o WhatsApp com a mensagem de orçamento pronta.

No painel administrativo, a equipe usa a mesma API para manter o catálogo. Na criação de um produto, o controlador descarta qualquer ID enviado no corpo da requisição. Isso evita que um cadastro sobrescreva um produto existente. Para editar um item, o painel usa o ID na rota de atualização.

## Endpoints

| Método | Rota | Operação | Sucesso |
| --- | --- | --- | --- |
| GET | `/produtos` | Listar os produtos | 200 OK |
| GET | `/produtos/{id}` | Consultar um produto pelo ID | 200 OK |
| POST | `/produtos` | Cadastrar um produto | 201 Created |
| PUT | `/produtos/{id}` | Atualizar um produto | 200 OK |
| DELETE | `/produtos/{id}` | Remover um produto | 204 No Content |

### Exemplo de cadastro

Corpo JSON ilustrativo para `POST /produtos`. Use uma conta administrativa do seu ambiente para as operações de escrita.

```json
{
  "nome": "Bloco Cerâmico 9x19x19 (Baiano 8F)",
  "categoria": "Blocos Cerâmicos",
  "dimensoes": "9x19x19 cm",
  "descricao": "Bloco cerâmico de 8 furos para vedação",
  "foto": "/produtos/bloco-9x19x19.jpg"
}
```

## Execução local

Use um JDK 21 e uma instância local do PostgreSQL. O projeto inclui o Maven Wrapper. Os comandos abaixo usam PowerShell no Windows.

### 1. Baixe o projeto

```powershell
git clone https://github.com/JoaoKDS/ceramica-friburgo-backend.git
Set-Location ceramica-friburgo-backend
```

### 2. Prepare o banco

No PostgreSQL, crie um banco vazio para desenvolvimento se ele ainda não existir. Use uma conta local com permissão para criar as tabelas do projeto.

```sql
CREATE DATABASE olaria_friburgo;
```

A opção `spring.jpa.hibernate.ddl-auto=update` permite que o Hibernate atualize o esquema ao iniciar a aplicação, inclusive durante o teste de contexto.

### 3. Configure o ambiente no PowerShell

Na pasta do projeto, informe as credenciais do PostgreSQL e escolha uma senha separada para o painel. A variável `ADMIN_PASSWORD` é obrigatória também para executar os testes.

```powershell
$env:SPRING_DATASOURCE_URL = "jdbc:postgresql://localhost:5432/olaria_friburgo"
$env:SPRING_DATASOURCE_USERNAME = "postgres"
$env:SPRING_DATASOURCE_PASSWORD = [System.Net.NetworkCredential]::new('', (Read-Host "Senha do PostgreSQL" -AsSecureString)).Password
$env:ADMIN_USER = "admin"
$env:ADMIN_PASSWORD = [System.Net.NetworkCredential]::new('', (Read-Host "Escolha a senha local do painel" -AsSecureString)).Password
```

Se usar outro usuário do PostgreSQL, ajuste `SPRING_DATASOURCE_USERNAME`. O arquivo [application.properties](src/main/resources/application.properties) também aceita `DB_URL`, `DB_USER` e `DB_PASSWORD`. As variáveis `SPRING_DATASOURCE_*` acima configuram diretamente a conexão local.

Os comandos ocultam as senhas durante a digitação. Elas ficam disponíveis para os processos iniciados pelo terminal. Feche a sessão ao terminar e mantenha as credenciais fora do Git.

### 4. Verifique e inicie a API

Com o PostgreSQL em execução, rode o teste de inicialização e gere o pacote na mesma janela.

```powershell
.\mvnw.cmd clean verify
```

Após `BUILD SUCCESS`, inicie o servidor.

```powershell
.\mvnw.cmd spring-boot:run
```

Quando aparecer `Started BackendApplication`, mantenha o terminal aberto. Para encerrar o servidor, pressione `Ctrl + C`.

### 5. Consulte o catálogo

Abra [localhost:8080/produtos](http://localhost:8080/produtos) no navegador ou execute em outro terminal do PowerShell.

```powershell
Invoke-RestMethod -Uri 'http://localhost:8080/produtos' -Method Get
```

Uma resposta `200 OK` com `[]` indica que a consulta funcionou e que o catálogo está vazio. Com o front-end em execução na porta 5173, acesse o [site](http://localhost:5173/) ou o [painel administrativo](http://localhost:5173/#/admin).
