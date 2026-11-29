# Executar o backend em Windows nativo

O roteiro usa Windows PowerShell, Java 21, Maven, SQL Server Express local e o `sqlcmd.exe` clássico da distribuição ODBC no `PATH`. Use autenticação integrada com uma conta autorizada a criar bancos na instância isolada e a operar nas bases descartáveis. Para o JDBC, coloque no `PATH` a DLL `mssql-jdbc_auth` da mesma versão do driver e da mesma arquitetura da JVM. No Docker Compose, siga o fluxo Bash com autenticação SQL. [Autenticação integrada no JDBC](https://learn.microsoft.com/pt-br/sql/connect/jdbc/building-the-connection-url?view=sql-server-ver16) · [Docker Compose](README.md#codespaces)

## Confirmar a conexão e preparar o backend

Abra o PowerShell na raiz do projeto. Informe a porta TCP ativa da instância Express de laboratório, conforme o SQL Server Configuration Manager. Confira a instância retornada antes de criar qualquer base. Use o mesmo endereço nas duas rotas abaixo e repita este bloco se abrir outro terminal.

```powershell
$ErrorActionPreference = 'Stop'
$porta = [int](Read-Host 'Porta TCP ativa do SQL Server Express de laboratório')
if ($porta -lt 1 -or $porta -gt 65535) { throw 'Informe uma porta TCP válida.' }
$servidor = "tcp:127.0.0.1,$porta"
sqlcmd.exe -S $servidor -E -d master -N -C -b -l 10 -Q "SELECT SERVERPROPERTY(N'ServerName') AS instancia;"
if ($LASTEXITCODE -ne 0) { throw 'Falha ao conectar à instância de laboratório.' }
```

A confiança no certificado local nos exemplos se aplica à instância descartável no loopback. Com certificado confiável, retire `-C` e `-ConfiarCertificadoLocal` e use `trustServerCertificate=false` nas URLs JDBC.

No terminal em que vai iniciar a API, prepare o ambiente e o JAR. Se já tiver o JAR da versão atual, dispense o Maven.

```powershell
$env:EDUCRIA_SQLSERVER_USER = $null
$env:EDUCRIA_SQLSERVER_PASSWORD = $null
$segredo = [byte[]]::new(48)
$gerador = [System.Security.Cryptography.RandomNumberGenerator]::Create()
try { $gerador.GetBytes($segredo) } finally { $gerador.Dispose() }
$env:EDUCRIA_JWT_SECRET = [Convert]::ToBase64String($segredo)
$env:SERVER_PORT = "8085"
mvn -B -f backend/pom.xml -DskipTests package
if ($LASTEXITCODE -ne 0) { throw 'Falha ao empacotar o backend.' }
```

## Criar e iniciar a demonstração da aplicação

Crie uma base nova com o prefixo `educria_demo_`. O `sqlcmd -b` interrompe a criação e a marcação se algum lote falhar. Se o nome já existir, escolha outro sufixo e use o mesmo nome na URL JDBC e na carga. [Opções do sqlcmd](https://learn.microsoft.com/pt-br/sql/tools/sqlcmd/sqlcmd-utility?view=sql-server-ver16)

```powershell
$banco = 'educria_demo_windows'
if ($banco -cnotmatch '\Aeducria_demo_[a-zA-Z0-9_]{1,60}\z') {
    throw 'Escolha um nome válido com o prefixo educria_demo_.'
}
@"
IF DB_ID(N'$banco') IS NOT NULL
    THROW 51000, N'Escolha outro nome para uma base nova.', 1;
GO
CREATE DATABASE [$banco] COLLATE Latin1_General_100_CS_AS_SC;
GO
USE [$banco];
EXEC sys.sp_addextendedproperty @name=N'EducriaAmbiente', @value=N'descartavel';
GO
"@ | sqlcmd.exe -S $servidor -E -d master -N -C -b -x -l 10
if ($LASTEXITCODE -ne 0) { throw 'Falha ao criar e marcar a base de demonstração.' }

$env:EDUCRIA_SQLSERVER_URL = "jdbc:sqlserver://127.0.0.1:$porta;databaseName=$banco;integratedSecurity=true;encrypt=true;trustServerCertificate=true"
java -jar backend/target/educria-backend-1.0.0-SNAPSHOT.jar --spring.profiles.active=dev
```

Após o Flyway aplicar V1–V5 e o callback das questões, abra outro PowerShell na raiz, confirme a conexão com o primeiro bloco e carregue as contas. O script exige o prefixo `educria_demo_`, o marcador de base descartável e autenticação integrada. A carga usa o mesmo T-SQL e a mesma transação do executor Bash.

```powershell
$banco = 'educria_demo_windows'
.\scripts\sqlserver\carregar-demo.ps1 -Banco $banco -Servidor $servidor -ConfiarCertificadoLocal
curl.exe -sS -o NUL -w '%{http_code}' http://127.0.0.1:8085/api/aluno/desempenho
```

Resultado esperado da consulta anônima é `403`. Use as contas fictícias e o [roteiro HTTP da API](../../backend/README.md) para os fluxos autenticados.

## Provas acadêmicas

Use a conexão e o JAR preparados na primeira seção. Se a API de demonstração estiver em execução, encerre-a com Ctrl+C. O executor acadêmico cria e marca uma base nova da família `educria_sqlserver_teste_`. O perfil `default` do backend aplica V1–V5 e deixa o banco pronto para os dados acadêmicos.

```powershell
$bancoAcademico = 'educria_sqlserver_teste_academico_windows'
.\scripts\sqlserver\academico.ps1 -Banco $bancoAcademico -Etapa Criar -Servidor $servidor
$env:EDUCRIA_SQLSERVER_URL = "jdbc:sqlserver://127.0.0.1:$porta;databaseName=$bancoAcademico;integratedSecurity=true;encrypt=true;trustServerCertificate=true"
java -jar backend/target/educria-backend-1.0.0-SNAPSHOT.jar --spring.profiles.active=default
```

Depois de confirmar que V1–V5 foram aplicadas, encerre a API com Ctrl+C. No mesmo terminal, carregue e verifique os dados acadêmicos. A extração lê o BCrypt já publicado de uma conta fictícia.

```powershell
$conteudo = Get-Content -Raw -Encoding UTF8 scripts/sqlserver/demo/01-professores.sql
$env:EDUCRIA_DEMO_BCRYPT = [regex]::Match($conteudo, '\$2[aby]\$[0-9]{2}\$[./A-Za-z0-9]{53}').Value
try {
    .\scripts\sqlserver\academico.ps1 -Banco $bancoAcademico -Etapa Demonstracao -Servidor $servidor
} finally {
    $env:EDUCRIA_DEMO_BCRYPT = $null
}
.\scripts\sqlserver\academico.ps1 -Banco $bancoAcademico -Etapa Verificar -Servidor $servidor
```

Para consultar o dicionário físico, conecte o SSMS ao mesmo `tcp:127.0.0.1,<porta>` com autenticação do Windows e selecione a base acadêmica. Execute o bloco 1 do `07-apresentacao-ssms.sql` para conferir o nome e o marcador da base. Nessa mesma base, execute `05-dicionario.sql`, que consulta os metadados. [Verificação da base no SSMS](../../scripts/sqlserver/academico/07-apresentacao-ssms.sql) · [Dicionário físico](../../scripts/sqlserver/academico/05-dicionario.sql)

Os testes Java usam outra base marcada `educria_sqlserver_teste_<sufixo>`. Use a mesma instância e porta na `EDUCRIA_SQLSERVER_TEST_URL` do loopback com `integratedSecurity=true`. [Comandos da suíte e salvaguardas](README.md#testes-de-integração)

**Validação pendente nesta revisão**

A execução no Windows nativo com SQL Server Express requer uma máquina Windows disponível para confirmar instalação do driver, política de execução do PowerShell, autenticação integrada, carga repetida e validação por HTTP. As evidências do Codespaces usam SQL Server 2022 Developer.
