[comment]: # ({072e202d-9fdcf924})
# 20 Notas de atualização para 7.0.9

[comment]: # ({/072e202d-9fdcf924})

[comment]: # ({b7a15027-9ab0f4a6})
## Mudanças incompatíveis

[comment]: # ({/b7a15027-9ab0f4a6})

[comment]: # ({41d1e671-ac0a266c})
#### Java 11 necessário para o Java gateway

O Zabbix Java gateway agora requer Java 11 para execução (a compilação a partir do código-fonte ainda é possível com Java 8), devido à atualização das versões mínimas das bibliotecas logback:

|Biblioteca|Nova versão mínima|Versão mínima antiga|
|------|--|--|
|[logback-classic](https://mvnrepository.com/artifact/ch.qos.logback/logback-classic)|**1.5.16**|1.2.9|
|[logback-core](https://mvnrepository.com/artifact/ch.qos.logback/logback-core)|**1.5.16**|1.2.9|
|[slf4j-api](https://mvnrepository.com/artifact/org.slf4j/slf4j-api)|**2.0.16**|1.7.32|

[comment]: # ({/41d1e671-ac0a266c})
