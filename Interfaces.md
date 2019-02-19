* Interfaces definem um contrato para o que uma classe pode fazer, sem dizer qualquer coisa sobre como a classe ira fazer
* Interfaces devem ser pensadas como classes 100% abstratas. Como uma classe bastrata, definem metodos abstratos
* Os metodos de uma interface terminam com ;
* Todos os métodos de uma interface devem ser implementados
* Interfaces podem utilizar o modificador _abstract_ (é válido, porém redundante)
* Interfaces não podem oferecer implementação de métodos como classes abstratas
* São menos flexíveis que classes abstratas sobre declaração de métodos e variáveis
* O modificador _public_ é obrigatório se você quiser a interface _publica_ ao invés de _default_
* __Não esquecer__ : Todos os métodos de uma interface são _public_ e _abstract_

Como vemos uma interface:

```sh
interface Bounceable {
	void bounce();
	void setBounceFactor(int bf);
}
```

Como o compilador ver uma interface:

```sh
interface Bounceable {
    public abstract void bounce();
    public abstract void setBounceFactor(int bf);
}
```

O que a classe de implementação deve fazer

```sh
class Tire implements Bouceable {
    public void bounce(){...}
    public void setBounceFactor(int bf){...}
}
```

#### Regras que são seguidas obrigatoriamente por interfaces

1. Todos os métodos da interface __são implicitamente__ _public_ e _abtract_. Não é obrigatório especificar esses modificares. As duas declarações abaixo tem o mesmo resultado:

```sh
public abstract interface Rollable { }
public interface Rollable { }
```

2. Todas as variáveis em uma interface __devem ser__ _public_, _static_ e _final_, ou seja, uma interface só pode declarar constantes, não variáveis de instância
3. Métodos de interfaces __não podem__ ser _static_
4. Como os métodos de uma interface são por padrão _abstract_, eles __não podem__ ser marcados com _final_, _strictfp_ ou _native_
5. Uma interface __pode__ estender (extends) uma ou mais outra interfaces
6. Uma interface __não pode__ estender nada além de outra interface
7. Uma interface __não pode__ implementar outra interface ou classe
8. Uma interface __deve__ ser declarada com a palavra-chave _interface_
9. Interfaces __podem ser__ usadas _polimorficamente_

As seguintes declarações de métodos são a mesma coisa:

```sh
void bounce();
public void bounce();
abstract void bounce();
public abstract void bounce();
abstract public void bounce();
```

As seguintes declarações de métodos não compilam:

```sh
final void bounce(); //final e abstrato nunca podem ser usados ​​juntos, e abstrato está implícito
static void bounce(); //interfaces definem métodos de instância
private void bounce(); //métodos de interface são sempre públicos
protected void bounce(); //(mesmo que o anterior)
```

### Declaração de Constantes em Interfaces

* Declarar uma constante em uma interface, garante que todas as classes que a implementarem, terão acesso a mesma constante
* Constantes em interfaces são implicitante _public_, _static_ e _final_. Ou seja, esses modificadores são opcionais.
* Toda variavel definida em uma interface, deve ser, e implicitamente já é, uma constante _public_

```sh
interface Foo {
    int BAR = 42; //equivale a public static final int BAR = 42;
    void go();
}
class Zap implements Foo {
   public void go() {
       BAR = 27;
   }
}
```

Como não é possível modificar o valor de uma constante, o código acima não compila.


#### Regras que são seguidas obrigatoriamente por constantes em interfaces
* A única regra, é que são, implicitamente _public static final_, mas esses modificadores não são obrigatório

As seguintes declarações são identicas:

```sh
public int x = 1;     //Parece não-static e não-final, mas não é!
int x = 1;     //Parece ter modificador default, não-final, não-static, mas não é! Ela é public, static e final
static int x = 1;     //Não exibe _final_ ou _public_ mas é os dois
final int x = 1;    //Não exibe _static_ ou _public_ mas é os dois
public static int x = 1;    //Não exibe _final_ mas é
public final int x = 1;    //Não exibe _static_ mas é
static final int x = 1    //Não exibe _public_ mas é
public static final int x = 1;    //O que eu tenho implicitamente
```
