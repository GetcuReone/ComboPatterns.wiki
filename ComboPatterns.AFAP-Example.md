# ComboPatterns.AFAP Example

Let's try using an example to understand how to use the library.

1. Create a console project. I will name his ComboPatterns.AFAP.Example
2. Download our NuGet 'ComboPatterns'
3. Create a adapter class

~~~~
namespace ComboPatterns.AFAP.Example
{
    public class Adapter: AdapterBase
    {
        public long Convert(string longStr)
        {
            var result = System.Convert.ToInt64(longStr);
            Console.WriteLine($"method Convert: {result}");
            return result;
        }
    }
}
~~~~

4. Create a adapterProxy class

~~~~
namespace ComboPatterns.AFAP.Example
{
    public class AdapterProxy: AdapterProxyBase<DateTime>
    {
        public AdapterProxy() : base(() => DateTime.UtcNow) { }

        public DateTime GetUtcDateTime()
        {
            var result = CreateProxy();
            Console.WriteLine($"method GetUtcDateTime: {result}");
            return result;
        }
    }
}
~~~~

5. Create a façade class

~~~~
namespace ComboPatterns.AFAP.Example
{
    public class Facade: FacadeBase
    {
        public void OurMethod()
        {
            Console.WriteLine("Start OurMethod");
            long obj = GetAdapter<Adapter>().Convert("65");
            GetAdapter<AdapterProxy>().GetUtcDateTime();
        }
    }
}
~~~~

6. Create a factory class

~~~~
namespace ComboPatterns.AFAP.Example
{
    public class Factory: FactoryBase
    {
        public override TObj CreateObject<TParameters, TObj>(Func<TParameters, TObj> factoryFunc, TParameters parameters)
        {
            Console.WriteLine($"type obj '{typeof(TObj).Name}'");
            return base.CreateObject(factoryFunc, parameters);
        }

        public void Start()
        {
            Console.WriteLine("Run factory");
            GetFacade<Facade>().OurMethod();
        }
    }
}
~~~~

Now change the main method and run the application.

~~~~
namespace ComboPatterns.AFAP.Example
{
    class Program
    {
        static void Main(string[] args)
        {
            new Factory().Start();
            Console.ReadKey();
        }
    }
}
~~~~

In the console you can see approximately the following picture
* Run factory
* type obj 'Facade'
* Start OurMethod
* type obj 'Adapter'
* method Convert: 65
* type obj 'AdapterProxy'
* type obj 'DateTime'
* method GetUtcDateTime: 10/6/2019 1:58:29 PM

So you are convinced that all facades, adapters and proxies are created through the method of creating factory objects. An example of the usefulness of this approach is the creation of unit tests. To create them it is not necessary to rewrite factories or even facades. You can simply lock up the method of creating factory objects and return the values you need in the tests.
