# CURSUS

The purpose of this tables is to stock all the cursus (42, Piscine C, etc...)

```mysql
CURSUS
(
ID INT NOT NULL PRIMARY KEY,
name VARCHAR(255),
created TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE = InnoDB;
```