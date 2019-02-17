# Classes
### Regras de declaração de arquivo-fonte

* Só pode haver __uma classe publica por arquivo__ de código-fonte
* Comentários podem aparecer no início ou no fim de qualquer linha do arquivo de código-fonte;
* __Se houver uma classe _public_ em um arquivo__, o nome do arquivo deve coincidir com o nome da classe _public_. Ex: _public class Dog {}_ => _Dog.java_
* __Se a classe faz parte de um pacote__, a instrução _package_ deve ser a primeira linha do arquivo de código-fonte, antes de quaisquer instruções de _import_
* __Se huver instruções _import___ elas devem estar entre a instrução _package_ (se houver uma) e a declaração da classe. __Se não houver__ instruções _import_ ou package, a declaração da classe deve ser a primeira linha do arquivo de código-fonte
* Instruções _import_ e _package_ se aplicam a __todas__ as classes dentro de um arquivo de código-fonte. Ou seja, não há maneira de declarar várias classes em um arquivo e tê-las em pacotes diferentes ou usar _imports_ diferentes.
* Um arquivo __pode ter mais de uma classe não-publica__
* Arquivos sem classes _public_ __podem ter um nome que não coincida__ com qualquer uma das classes no arquivo.

`
package certification;

import java.util.ArrayList;

/** 
Comentario de mais de 1 linha
*/
public class People {
//Comentario de linha

ArrayList <String> telefones = new ArrayList<String>();
    
}
`