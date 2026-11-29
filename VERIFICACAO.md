# EDUCRIA · Desempenho por assunto

O modelo já está integrado ao projeto. Os comandos abaixo partem da raiz do repositório. O roteiro de inicialização descreve os serviços e o acesso pela porta 3000. [INICIAR-CODESPACES.md](INICIAR-CODESPACES.md)

## Decisões para validação da equipe

| Tema | Evidência nos anexos | Premissa adotada |
|---|---|---|
| Catálogo | No protótipo, Matemática tem oito assuntos. As outras quatro matérias aparecem em diferentes estágios de desenvolvimento. | A V2 cadastra Matemática e os oito assuntos com a grafia de `CONCEITOS`. A equipe pode expandir o catálogo por migração posterior. |
| Escala e progressão | O protótipo usa 1–5 e dois acertos para subir. O PDF define 1–10 e protege o primeiro erro. O Spring Boot sobe um nível por acerto. | Cada assunto usa 1–10. Um acerto zera a sequência de erros e sobe até o teto. Dois erros consecutivos rebaixam um nível quando há espaço para descer. No piso, os erros continuam sendo contados. |
| Distribuição do histórico | Na versão original, as respostas antigas identificavam o aluno, e as questões ainda não tinham vínculo com assunto. | Cada par aluno–assunto começa em 1, com zero respostas. Esse estado indica o ponto de partida. Atribuir respostas antigas exige classificação pedagógica das questões. |
| Indicador do dashboard | O protótipo calcula a média dos assuntos. O dashboard Next.js lê o diagnóstico global 1:1. | O indicador global conserva sua fonte e seu significado. Uma futura média exige decidir como tratar assuntos ainda sem respostas. |

## Modelo e migração

Uma matéria pode ter vários assuntos. A combinação de aluno e assunto é única em `desempenho_por_assunto`. Cada registro guarda nível, sequência de erros, totais de acertos e erros e uma versão para o controle de atualizações concorrentes pelo Hibernate. O diagnóstico individual fica separado dos pontos da turma.

A V2 do SQL Server cria o catálogo inicial e instala um gatilho de cadastro. O gatilho cria um par por assunto para cada aluno inserido. O catálogo inicial tem oito assuntos de Matemática. [V2 do SQL Server](backend/src/main/resources/db/sqlserver/migration/V2__catalogo_e_niveis.sql)

O motor de sessões usa `findByAlunoIdAndAssuntoId` para atualizar o desempenho do aluno no assunto estudado. O diagnóstico global legado é armazenado separadamente. [Teste de consistência](backend/src/test/java/com/educria/service/ConsistenciaDesempenhoIT.java)

## 1. Executar os testes unitários

Com JDK 21 e Maven 3.9+, rode:

```sh
mvn -f backend/pom.xml test
```

A classe `DesempenhoPorAssuntoTest` cobre piso, teto, rejeição de 0 e 11, primeiro e segundo erros, interrupção de sequência, independência entre assuntos e indicadores globais de um aluno com histórico.

## 2. Verificar o cadastro e as restrições no SQL Server

Configure uma base de integração descartável e marcada, seguindo as instruções do SQL Server. [Preparação da base e configuração JDBC](docs/sqlserver/README.md#testes-de-integração)

```sh
mvn -f backend/pom.xml '-Dtest=SqlServerIT,ConsistenciaDesempenhoIT' test
```

`SqlServerIT` verifica o gatilho da V2 e as restrições do desempenho por assunto. `ConsistenciaDesempenhoIT` verifica a preservação do diagnóstico global e o isolamento do desempenho por aluno e assunto.

## 3. Verificar Flyway e dashboard pela aplicação

1. Inicie o backend e o frontend em uma base descartável de desenvolvimento. Siga os passos de conexão e carga de demonstração para criar as contas fictícias. [Guia SQL Server](docs/sqlserver/README.md)
2. Confira V1–V5 na primeira consulta abaixo. Entre com um aluno fictício que tenha histórico e abra `/aluno`. Confira HTTP 200 e os valores de nível global e totais em `GET /api/aluno/desempenho` na aba Rede do navegador.
3. Cadastre um novo aluno e consulte a rota com esse login. Espere `{"nivelAtual":1,"errosConsecutivos":0,"totalAcertos":0,"totalErros":0,"nivelMaximo":false}`. Na segunda consulta, use o e-mail desse aluno. No catálogo inicial, devem aparecer os oito assuntos, todos com nível 1 e contadores zerados.

```sql
SELECT [version], description, success
FROM dbo.flyway_schema_history
WHERE [version] IN ('1', '2', '3', '4', '5')
ORDER BY installed_rank;

SELECT m.nome AS materia, s.nome AS assunto, d.nivel_atual,
       d.erros_consecutivos, d.total_acertos, d.total_erros
FROM dbo.desempenho_por_assunto d
JOIN dbo.assuntos s ON s.id = d.assunto_id
JOIN dbo.materias m ON m.id = s.materia_id
JOIN dbo.usuarios u ON u.id = d.aluno_id
WHERE u.email = 'aluno-de-teste@example.test'
ORDER BY s.id;
```

## Arquivos do pacote

| Caminho em `backend/src/` | Alteração |
|---|---|
| `main/resources/db/sqlserver/migration/V2__catalogo_e_niveis.sql` | Catálogo inicial e gatilho de cadastro. |
| `main/java/com/educria/domain/entity/Materia.java` | Entidade de matéria. |
| `main/java/com/educria/domain/entity/Assunto.java` | Entidade de assunto vinculado a uma matéria. |
| `main/java/com/educria/domain/entity/DesempenhoPorAssunto.java` | Estado privado do aluno em um assunto. |
| `main/java/com/educria/domain/NivelAdaptativo.java` | Regra de progressão compartilhada. |
| `main/java/com/educria/domain/entity/DesempenhoAdaptativo.java` | Entidade global existente passa a usar a regra compartilhada. |
| `main/java/com/educria/repository/DesempenhoPorAssuntoRepository.java` | Acesso ao registro de um aluno em um assunto. |
| `test/java/com/educria/domain/entity/DesempenhoPorAssuntoTest.java` | Testes JUnit de limites e regressão. |
| `test/java/com/educria/service/SqlServerIT.java` | Verificação do gatilho e das restrições da V2. |
