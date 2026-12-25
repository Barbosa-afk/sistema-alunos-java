# Sistema de Alunos em Java

Projeto de estudo em Java que cadastra um aluno, associa um curso a ele
e calcula a mensalidade com desconto.

## Conceitos praticados
- Classes e objetos
- Construtores
- Métodos
- Composição (um `Aluno` tem um `Curso`)
- Pacotes

## Estrutura
- `Aluno`: nome, matrícula, desconto e curso
- `Curso`: nome e mensalidade
- `Principal`: executa o exemplo

## Como executar
É preciso ter o JDK instalado. Na pasta do projeto:

```bash
javac -d out src/empresa/*.java
java -cp out empresa.Principal
```

## Exemplo de saída
```
Nome Aluno: Mario
Matricula Aluno: 111
Desconto Aluno: 0.1
Nome Curso: Engenharia
Mensalidade Curso: 1000.0
Pagamento: 900.0
```

## Autor
Alan da Silva Barbosa - [GitHub](https://github.com/Barbosa-afk)
