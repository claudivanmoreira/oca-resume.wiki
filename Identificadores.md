### 1. Regras

Aqui estão as regras que você precisa saber:
* Devem começar com uma letra, cifrão ($) ou underline (_).
* Depois do primeiro caractere podem conter qualquer combinação de letras, símbolos de cifrão, caracteres de _ ou números
* Não há limite para o número de caracteres
* Não pode usar palavras reservadas do Java como identificador (Ex: break, switch, ...)
* São case sensitive. Ex: name e NAME são identificadores diferentes

#### Identificadores Válidos

```sh
int _a;
int $c;
int ________2_w;
int _$;
int this_is_a_very_detailed_name_for_an_identifier;
```

#### Identificadores Inválidos

```sh
int :b;
int -d;
int e#;
int .f;
int 7g;
```

### 2. Palaravas-Chave

| | | | | | |
| :------: | :------: | :------: | :------: | :------: | :------: |
| abstract | boolean | break | byte | case | catch |
| char | class | const | continue | default | do |
| double | else | exends | final | finally | float |
| for | goto | if | implements | import | instanceof |
| int | interface | long | native | new | package |
| private | protected | public | return | short | static |
| strictfp | super | switch | synchronized | this | throw |
| throws | transient | try | void | volatile | while |
| asset | enum |  |  |  |  |

### 3. Convenções de Código

#### Classes e Interfaces
  * Primeira letra deve ser maiúscula e se diversas palavras estirem ligadas para formar o nome, a primeira letra das palavras interiores deve estar em maiúsculo (formato chamado CamelCase)
  * Normalmente devem ser substantivos

Exemlos:
```sh
Dog
Account
PrintWriter
```

  * Para interfaces, os nomes normalmente devem ser adjetivos

Exemlos:
```sh
Runnable
Serializable
```

#### Métodos

* A primeira letra deve estar em minúscula e então as regras normais do CamelCase devem ser usadas.
* Normalmente, nomes de métodos devem ser pares verbo-substantivo

Exemplos:
```sh
getBalance
doCalculation
setCustomerName
```

#### Variáveis

* Como os métodos, o formato CamelCase deve ser usado

Exemplos:
```sh
buttonWidth
accountBalance
myString
```

#### Constantes

* São criadas marcando-se as variáveis como _static_ e _final_.
* Devem ser nomeadas usando-se letras maiúsculas com caractere sublinhado como separador.

Exemplos:
```sh
MIN_HEIGTH
MAX_INTEGER
```
