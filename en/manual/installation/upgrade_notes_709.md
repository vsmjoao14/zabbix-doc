[comment]: # ({072e202d-9fdcf924})
# 20 Upgrade notes for 7.0.9

[comment]: # ({/072e202d-9fdcf924})

[comment]: # ({b7a15027-9ab0f4a6})

## Breaking changes

[comment]: # ({/b7a15027-9ab0f4a6})

[comment]: # ({41d1e671-ac0a266c})

#### Java 11 required for Java gateway

Zabbix Java gateway now requires Java 11 for runtime (building from source is still possible with Java 8), due to updated minimum logback library versions:

|Library|New minimum version|Old minimum version|
|------|--|--|
|[logback-classic](https://mvnrepository.com/artifact/ch.qos.logback/logback-classic)|**1.5.16**|1.2.9|
|[logback-core](https://mvnrepository.com/artifact/ch.qos.logback/logback-core)|**1.5.16**|1.2.9|
|[slf4j-api](https://mvnrepository.com/artifact/org.slf4j/slf4j-api)|**2.0.16**|1.7.32|

[comment]: # ({/41d1e671-ac0a266c})
