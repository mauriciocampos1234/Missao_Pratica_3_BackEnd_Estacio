### 3. `Missao_Pratica_3_BackEnd_Estacio`

```md
# Cadastro com JDBC e PostgreSQL

## Visão geral

Projeto Java acadêmico que evolui o cadastro de pessoas físicas e jurídicas para persistência relacional. A implementação combina classes de domínio, objetos DAO escritos com JDBC e um banco PostgreSQL. O repositório também contém relatórios das atividades e instruções SQL de permissões para as tabelas e a sequência utilizadas.

## Modelo e arquitetura

`Pessoa` representa os atributos comuns, como identificação, nome, endereço, telefone e e-mail. `PessoaFisica` e `PessoaJuridica` especializam esse modelo com CPF e CNPJ. Os DAOs são separados por tipo e executam consultas e comandos SQL diretamente com `Connection`, `PreparedStatement` e `ResultSet`.

O modelo relacional empregado pelo código usa uma tabela-base `pessoa` e tabelas de especialização `pessoa_fisica` e `pessoa_juridica`, ligadas pelo identificador da pessoa. `SequenceManager` solicita o próximo ID à sequência `seq_pessoa_id`; `ConectorBD` centraliza abertura de conexão, criação de comandos, execução de consultas e fechamento dos recursos.

```text
CadastroBDTeste / CadastroBDTeste2
        │
        ├── PessoaFisicaDAO ─┐
        └── PessoaJuridicaDAO ├── JDBC / PreparedStatement
                              │
                    ConectorBD + SequenceManager
                              │
              PostgreSQL: pessoa + subtipo + sequência
Para incluir um cadastro, cada DAO obtém um ID e grava primeiro os dados comuns e depois o registro do subtipo. Consultas associam as tabelas com INNER JOIN; alteração atualiza os dois registros e exclusão remove primeiro o subtipo e depois a pessoa-base. Os programas de teste demonstram operações CRUD, pesquisa, listagem e interação pelo terminal. Main é uma demonstração de criação e exibição das entidades.

Tecnologias
Java e JDBC (java.sql) para integração relacional.
PostgreSQL, conforme URL JDBC e uso da função nextval no código.
PreparedStatement para parametrização das consultas de CRUD.
Separação simples em domínio, DAO e utilitários de conexão/sequência.
Organização do repositório
CadastroBD/src/cadastrobd/model: entidades, DAOs e utilitários JDBC.
CadastroBD/src/cadastrobd: demonstrações e programas de teste interativos.
Concedendo Permissões no BD.txt: grants necessários ao usuário de banco configurado.
Relatório*.pdf: relatórios associados aos procedimentos da atividade.
CadastroBD/bin: artefatos compilados versionados.
Limites observáveis
A configuração do banco está codificada em ConectorBD, em vez de ser fornecida por configuração externa. Os métodos cpfExiste e cnpjExiste são stubs que retornam false, embora os programas de teste os utilizem como verificação de duplicidade. A gravação das tabelas-base e de subtipo é feita em comandos separados sem transação explícita, o que pode deixar dados parciais em caso de falha. O mapeamento atual também não persiste cidade e estado nas consultas, preenchendo esses campos com valores vazios. Esses pontos delimitam o projeto como demonstração de JDBC/DAO, não como serviço pronto para operação empresarial.
