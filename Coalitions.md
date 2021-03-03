# COALITIONS

The purpose of this table is to stock all coalitions (The Federation, The Alliance, etc...)

```mysql
COALITIONS
(
ID INT NOT NULL PRIMARY KEY,
name VARCHAR(255),
score BIGINT,
color VARCHAR(10),
imageUrl VARCHAR(255),
updated TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
created TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE = InnoDB;
```