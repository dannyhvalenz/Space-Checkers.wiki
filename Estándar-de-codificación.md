## Anidación

<span align="float:justify">Los llaves abiertas simpre deben estar al principio de la línea después de la instrucción que comienza el bloque. El contenido dentro de las llaves debe tener una sangria de 1 tab o 4 espacios.</span>

```c#
if (someExpression)
{
   DoSomething();
}
else
{
   DoSomethingElse();
}
```

Las llaves **nunca** deben ser opcionales, incluso para los bloques de instrucciones individuales.

### Declaraciones de una sola línea

Las declaraciones de una sola línea pueden tener llaves que comienzan y terminan en la misma línea.

```c#
public class Foo
{
    int bar;
   
    public int Bar
    {
       get { return bar; }
       set { bar = value; }
    }
}
```

## Comentarios



## Getter y Setter
Los getters y setters se manejan como `properties` de C# haciendo referencia a atributos privados y se escriben con el mismo nombre del atributo pero con la primera letra en Mayuscula

```c#
private bool ocupada;
public bool Ocupada
{
    get{return ocupada;}
    set{ocupada = value;}
}
```

## Nombramiento

1. Utilizar **PascalCasing** para nombrar métodos, propiedades, eventos y clases

```c#
public class ClientActivity
{
    public void ClearStatistics()
    {
        //...
    }
}
```

2. Utiliza **camelCasing** para variables locales y argumentos de métodos

```c#
public class UserLog
{
    public void Add(LogEvent logEvent)
    {
        int itemCount = logEvent.Items.Count;
        // ...
    }
}
```

3. **No** utilizar notación húngara o cualquier otro tipo de identificación en los identificadores

```c#
// Correcto
int counter;
string name;
 
// Incorrecto
int iCounter;
string strName;
```

4. **No** utilizar Screaming Caps para constantes o variables de solo lectura

```c#
// Correcto
public static const string ShippingType = "DropShip";
 
// Incorrecto
public static const string SHIPPINGTYPE = "DropShip";
```

5. Evita usar abreviaciones
   Excepciones: abreviaturas comúnmente utilizadas como **Id, Xml, Ftp, Uri**

```c#
// Correcto
UserGroup userGroup;
Assignment employeeAssignment;
 
// Incorrecto
UserGroup usrGrp;
Assignment empAssignment;
 
// Excepciones
CustomerId customerId;
XmlDocument xmlDocument;
FtpHelper ftpHelper;
UriPart uriPart;
```

6. Usar el prefijo **I** para las interfaces. Los nombres de las interfaces son **sustantivos** (frases) o **adjetivos**

```c#
public interface IShape
{
	
}
public interface IGroupable
{
	
}
```

7. Declarar todas las variables al inicio de la clase, las variables estáticas irán hasta arriba

```c#
public class Account
{
    public static string BankName;
    public static decimal Reserves;
 
    public string Number {get; set;}
    public DateTime DateOpened {get; set;}
    public DateTime DateClosed {get; set;}
    public decimal Balance {get; set;}
 
    // Constructor
    public Account()
    {
        // ...
    }
}
```

## Variables Públicas

Las variables <u>solo</u> pueden ser públicas si se hace la referencia desde el inspector de Unity.

```c#
public class Casilla : MonoBehaviour 
{
	public GameObject casillaDI;
	public GameObject casillaI;
}
```

## Espaciamiento

Los espacios mejoran la legibilidad al disminuir la densidad de código.Aquí hay algunas pautas para el uso de caracteres de espacio dentro del código:

1. Utilice un solo espacio después de una coma entre los argumentos de la función.

```c#
Console.In.Read(myChar, 0, 1);
```

2. No utilice un espacio después de los argumentos de paréntesis y función

```c#
CreateFoo(myChar, 0, 1)
```

3. No utilice espacios entre el nombre de una función y el paréntesis.

```c#
CreateFoo()
```

4. No utilice espacios dentro de los corchetes.
```c#
x = dataArray[index];
```

5. Use un solo espacio antes de las declaraciones de control de flujo
```c#
while (x == y)
```

6. Utilice un solo espacio antes y después de los operadores de comparación
```c#
if (x == y)
```
