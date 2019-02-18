### 1. Regras de declaração de arquivo-fonte

* Só pode haver __uma classe publica por arquivo__ de código-fonte
* Comentários podem aparecer no início ou no fim de qualquer linha do arquivo de código-fonte;
* __Se houver uma classe _public_ em um arquivo__, o nome do arquivo deve coincidir com o nome da classe _public_. Ex: _public class Dog {}_ => _Dog.java_
* __Se a classe faz parte de um pacote__, a instrução _package_ deve ser a primeira linha do arquivo de código-fonte, antes de quaisquer instruções de _import_
* __Se huver instruções _import___ elas devem estar entre a instrução _package_ (se houver uma) e a declaração da classe. __Se não houver__ instruções _import_ ou package, a declaração da classe deve ser a primeira linha do arquivo de código-fonte
* Instruções _import_ e _package_ se aplicam a __todas__ as classes dentro de um arquivo de código-fonte. Ou seja, não há maneira de declarar várias classes em um arquivo e tê-las em pacotes diferentes ou usar _imports_ diferentes.
* Um arquivo __pode ter mais de uma classe não-publica__
* Arquivos sem classes _public_ __podem ter um nome que não coincida__ com qualquer uma das classes no arquivo.

Arquivo People.java
```sh
package certification;
import java.util.ArrayList;
/** 
Comentario de mais de 1 linha
*/
public class People {
   //Comentario de 1 linha

   //Variavel
   private ArrayList <String> phones = new ArrayList<String>();

   //Metodo da instancia
   public void printPhones() {
      System.out.println(phones);
   }
   
   //Metodo que executa o programa
   public static void main(String[] args) { 
       System.out.println(args);
   }
}
```

Importante:

* Um arquivo java fonte PODE conter apenas uma classe pública
* Um arquivo java fonte PODE conter apenas uma interface pública
* Um arquivo java fonte PODE conter múltiplas classes e interfaces com modificador default/package
* Um arquivo java fonte NAO PODE conter ao mesmo tempo uma classe e uma interface pública
* Um arquivo java fonte com múltiplas classes/interfaces quando compilado, para cada classe/interface _default/package_, é gerado um arquivo _.class_ individual

### 2. Compilando e Executando o Programa

#### Compilando

Mostre-me que versao da JVM está sendo utilizada e gere a versão bytecode dos arquivos People.java e Car.java.

```sh
javac -version People.java Car.jar 
```

#### Executando

Mostre-me que versao da JVM estã sendo utilizada e execute o arquivo People.class e lhe envie dois argumentos String. A saída será [X, 2]

```sh
java People X 2
```

### 3. O método _main()_

* Para o compilador e a JVM, a única versão de _main()_ com superpoderes é a que possui a seguinte assinatura:

```sh
public static void main(String[] args)
```

* __A ordem__ dos modificadores pode ser alterada
* O nome do _array String_ __não tem de ser _args___
* Desde o Java 5 ele __pode ser declarado__ com a sintaxe var-args (...)
* As declarações seguintes são todas válidas para o main() "especial":

```sh
static public void main(String[] args)
public static void main(String... x)
static public void main(String bang_a_gond[])
```


> Para o exame OCA, a única outra coisa que __é importante saber 
> é que _main()_ pode ser sobrecarregado (overloaded)__

### 4. Instruções _Import_

* Tudo que a instrução Java _import_ faz é economizar um pouco de digitação. E só.

```sh
...
import java.util.ArrayList;

public class MyClass {
    public static void main(String[] args) {
        ArrayList<String> a = new ArrayList<String>(); 
    }
}
```

* A instrução _import_ oferece ainda outra capacidade de economia em digitação. Você pode adicionar o caractere coringa (*) a sua instrução _import_ que significa: "Se você encontrar uma referência duvidosa a uma classe, pode procurar por essa classe no pacote inteiro." 

```sh
...
import java.util.*;

public class MyClass {
    public static void main(String[] args) {
        ArrayList<String> a = new ArrayList<String>(); 
        TreeSet<String> b = new TreeSet<String>(); 
    }
}
```


### 5. Instruções _Import Estáticas_

* Feature adicionada no Java 5
* Podem ser usadas quando você quiser "economizar digitação" ao usar membros estáticos  de classe

Exemplo antes das importações estáticas:

```sh
public class TestStatic {
    public static void main(String[] args) {
        System.out.println(Integer.MAX_VALUE);
        System.out.println(Integer.toHexString(42));
    }
}
```

Depois das importações estáticas:

```sh
import static java.lang.System.out; //Import do objeto out da classe System
import static java.lang.Integer.*; //Import de todos os membros estáticos da classe (variaveis e metodos)
public class TestStatic {
    public static void main(String[] args) {
        System.out.println(MAX_VALUE);
        System.out.println(toHexString(42));
    }
}
```

Ambas as classes acima produzem a mesma saída: 2147483647 e 2a

#### Regras:
* Você deve dizer _import static_; __não pode dizer _static import___
* __Cuidado com membros estáticos com membros ambíguos__. Fazer import estático dos membros de _Integer_ e _Long_, e referenciar no código a constante MAX_VALUE, __causa erro de compilação__. O Java não vai saber a qual MAX_VALUE você está referenciando.
* Você pode fazer uma importação _static_ em referencias a objetos, em uma constante (lembrar que são static e final) e métodos _static_

> Como destacado é possível fazer imports de membros/classes usando o caractere coringa (*).
> __Porém você não pode criar buscas mais amplas__. Você NÃO PODE usar um _import_ para buscar na API Java inteira:

Exemplo:
```sh
import java.*; // É válido, mas isso não vai buscar dentro dos pacotes
```

### 6. Modificadores de Acesso

Caem em duas categorias:
1. Modicadores de Acesso: _default (package)_, _public_, _protected_ e _private_
2. Modificadores que não são de acesso (_strictfp_, _final_ e _abstract_ )

* No Java, toda classe/método/variável possui um modificador de acesso mesmo que não seja declarado explicitamente
* Os níveis de acesso para classes são:
  * default ou package: Indica que a classe é visível apenas as outras classes no pacote em que estiver declarada.
  * public: Indica que a classe é visível para todas as classes em todos os pacotes
  * protected/private: Não se aplicam a classe do arquivo fonte. Se aplicam __apenas a classes internas__. 
* Os modificadores _strictfp_, _final_ e _abstract_, são adicionais a quaisquer outros modificadores que já estejam na classe
* É possível que uma classe possua os modificadores _public_ e _final_ 
* É possível que uma classe possua os modificadores _public_, _final_ e _strictfp_
  * _strictfp_ pode ser usado para modificar uma classe, método ou variável. Marcar uma classe com _strictfp_ significa que qualquer código de metodo na classe estará em conformidade com as regras do [padrão IEE 754](https://www.normastecnicas.com/ieee/ieee-754/) para ponto flutuante. Força que valores ponto flutuante se comportem da mesma forma independente da plataforma
* Não é possível combinar os modificadores _final_ e _abstract_ em uma declaração de classe

> Dica: quando você ver uma questão de lógica complexa, certifique-se de olhar primeiramente os modificadores de acesso.
> Assim, se detectar que há uma classe A, tentando acessar uma classe _default_ B em outro pacote, vai saber que o código
> não vai compilar e não precisa compreender a lógica do código. 

### 7. Classes _Final_

* Marcar uma classe como _final_ serve de garantia absoluta de que nenhum dos métodos daquela classe vai ser sobrescrito
* São classes que não podem ser extendidas (extends). Ex:_java.lang.String_
* Pode ser instanciada

```sh
public final MyClass {...}
```

### 8. Classes _abstract_

* Uma classe abstrata nunca pode ser instanciada
* Seu único propósito é ser extendida
* Classes abstratas pode conter variáveis, métodos abstratos e não abstratos.
  * _Métodos não abstratos_ em uma classe abstrata fornecem implementações comuns a todas subclasses e os _métodos abstratos_ flexibiliza que comportamentos sejam determinados pelas subclasses.
* Os métodos não abstratos, devem ter uma implementação, um corpo definido (nem que vazios), ou seja, terminam com {}
* Os métodos abstratos devem terminar com ;
* Se um único método em uma classe for _abstract_, a classe inteira deve ser declarada como _abstract_
* Não se pode marcar uma classe com os modificadores _final_ e _abstract_ (Eles tem significados opostos)

```sh
public abstract class Car {   
    private double price;
    private String model;
    private String year;   
    public abstract void impressNeighbors();
    public abstract void goOpHill(); //Método abstrato termina com ;
    public void goFast() {} //Método não abstrato termina com {}   
}
```

### 9. Reforçando sobre classes

A declaração de uma classe é composta das seguintes partes:

* Modificadores de Acesso
* Modificadores de não acesso
* Nome da classe
* Nome da classe base, se a classe está extendendo outra classe
* Todas as interfaces implementadas, se a classe está implementando qualquer interfaces
* Corpo da classe (atributos, metodos, construtores) incluídos dentro de um par de chaves {}

Pontos para lembrar:

* A declaração de classe inicia com a palavra-chave class.
* Java é case sensitive. _class_ e _Class_ não são a mesma coisa
* O estado da classe é definido usando atributos ou variáveis de instância
* Nao é obrigatório definir todos os atributos da classe antes de definir seus métodos
* O comportamento é definido usando métodos, que podem incluir parâmetros de métodos
* Uma definicão de classe pode também incluir comentários e construtores
* Uma classe é o design a partir do qual um objeto pode ser criado

```sh
public final class Runner extends Person implements Athlete {}
```

![Class Components](https://raw.githubusercontent.com/claudivanmoreira/oca-resume/master/images/declaration_components.png)