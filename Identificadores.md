# Identificadores

Aqui estão as regras que você precisa saber:
* Devem começar com uma letra, cifrão ($) ou underline (_).
* Depois do primeiro caractere podem conter qualquer combinação de letras, símbolos de cifrão, caracteres de _ ou números
* Não há limite para o número de caracteres
* Não pode usar palavras reservadas do Java como identificador (Ex: break, switch, ...)
* São case sensitive. Ex: name e NAME são identificadores diferentes

### Identificadores Válidos

```sh
int _a;
int $c;
int ________2_w;
int _$;
int this_is_a_very_detailed_name_for_an_identifier;
```

### Identificadores Inválidos

```sh
int :b;
int -d;
int e#;
int .f;
int 7g;
```