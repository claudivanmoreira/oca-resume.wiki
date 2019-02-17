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
