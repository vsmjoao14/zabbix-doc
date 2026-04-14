[comment]: # ({7cf1f3b0-1c860945})
# 5 Funções suportadas

Clique no respectivo grupo de funções para ver mais detalhes.

|Grupo de funções|<|Funções|
|-|----------|----------------------------------------|
|[Funções agregadas](/manual/appendix/functions/aggregate)|<|avg, bucket\_percentile, count, histogram\_quantile, item\_count, kurtosis, mad, max, min, skewness, stddevpop, stddevsamp, sum, sumofsquares, varpop, varsamp|
| |[Funções foreach](/manual/appendix/functions/aggregate/foreach)|avg\_foreach, bucket\_rate\_foreach, count\_foreach, exists\_foreach, last\_foreach, max\_foreach, min\_foreach, sum\_foreach|
|[Funções bitwise](/manual/appendix/functions/bitwise)|<|bitand, bitlshift, bitnot, bitor, bitrshift, bitxor|
|[Funções de data e hora](/manual/appendix/functions/time)|<|date, dayofmonth, dayofweek, now, time|
|[Funções de histórico](/manual/appendix/functions/history)|<|change, changecount, count, countunique, find, first, fuzzytime, last, logeventid, logseverity, logsource, monodec, monoinc, nodata, percentile, rate|
|[Funções de tendência](/manual/appendix/functions/trends)|<|baselinedev, baselinewma, trendavg, trendcount, trendmax, trendmin, trendstl, trendsum|
|[Funções matemáticas](/manual/appendix/functions/math)|<|abs, acos, asin, atan, atan2, avg, cbrt, ceil, cos, cosh, cot, degrees, e, exp, expm1, floor, log, log10, max, min, mod, pi, power, radians, rand, round, signum, sin, sinh, sqrt, sum, tan, truncate|
|[Funções de operador](/manual/appendix/functions/operator)|<|between, in|
|[Funções de previsão](/manual/appendix/functions/prediction)|<|forecast, timeleft|
|[Funções de string](/manual/appendix/functions/string)|<|ascii, bitlength, bytelength, char, concat, insert, jsonpath, left, length, ltrim, mid, repeat, replace, right, rtrim, trim, xmlxpath|

Exceto quando indicado de outra forma, essas funções são suportadas em:

-   [Expressões de trigger](/manual/config/triggers/expression)
-   [Items calculados](/manual/config/items/itemtypes/calculated)
-   [Macros de expressão](/manual/config/macros/expression_macros)

As funções foreach são suportadas apenas para [cálculos agregados](/manual/config/items/itemtypes/calculated/aggregate).

[comment]: # ({/7cf1f3b0-1c860945})
