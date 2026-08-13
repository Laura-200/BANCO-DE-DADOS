````mermaid
erDiagram
PRODUTOS{
    int ID PK "Gerado automaticamente"
    varchar NOME DA CIDADE "Nome da cidade"
    int POPULAÇÃO "quantidade de pessoas"
    varchar PAÍS "Irá armazenar o nome do pais"
}
````

execução das etapas de criação e inserção de dados.
---

````sql
CREATE TABLE produtos(
    ID INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    NOME DA CIDADE VARCHAR(100) NOT NULL,
    POPULAÇÃO INT(100000000000000) NOT NULL,
    PAÍS INT NOT NULL DEFAULT 0
);

````sql