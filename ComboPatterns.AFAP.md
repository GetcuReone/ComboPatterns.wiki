# ComboPatterns.AFAP
This library contains an implementation of a combination of abstract factory, facade, adapter and proxy patterns.
The following classes are in the library:

## FactoryBase
This class is an implementation of interface [IAbstractFactory](https://github.com/GetcuReone/ComboPatterns/blob/master/ComboPatterns/ComboPatterns/Interfaces/IAbstractFactory.cs).
It implements methods:
* CreateObject
* GetFacade
* GetAdapter

All methods can be overridden. Most likely you will not have to call the method of creating objects directly.
more [here](https://github.com/GetcuReone/ComboPatterns/blob/master/ComboPatterns/ComboPatterns_AFAP/ComboPatterns.AFAP/FactoryBase.cs)

## FacadeBase
This class is an implementation of interface [IFacade](https://github.com/GetcuReone/ComboPatterns/blob/master/ComboPatterns/ComboPatterns/Interfaces/IFacade.cs).
It implements methods:
* GetFacade
* GetAdapter

All methods can be overridden. 
Also in this class there is a static method GetFacadeStatic. In fact, it just creates a new instance of the class, but does it through a method CreateObject the interface IAbstractFactory.
more [here](https://github.com/GetcuReone/ComboPatterns/blob/master/ComboPatterns/ComboPatterns_AFAP/ComboPatterns.AFAP/FacadeBase.cs)

## AdapterBase
This class is an implementation of interface [IAdapter](https://github.com/GetcuReone/ComboPatterns/blob/master/ComboPatterns/ComboPatterns/Interfaces/IAdapter.cs).
It implements methods:
* GetAdapter

All methods can be overridden. 
Also in this class there is a static method GetAdapterStatic. In fact, it just creates a new instance of the class, but does it through a method CreateObject the interface IAbstractFactory.
more [here](https://github.com/GetcuReone/ComboPatterns/blob/master/ComboPatterns/ComboPatterns_AFAP/ComboPatterns.AFAP/AdapterBase.cs)

## AdapterProxyBase
This class inherits from the class AdapterBase and interface [IFactoryProxyMethod](https://github.com/GetcuReone/ComboPatterns/blob/master/ComboPatterns/ComboPatterns/Interfaces/IFactoryProxyMethod.cs).
It does not override the Method GetAdapter, but implements the method CreateProxy.
All methods can be overridden.
more [here](https://github.com/GetcuReone/ComboPatterns/blob/master/ComboPatterns/ComboPatterns_AFAP/ComboPatterns.AFAP/AdapterProxyBase.cs)

## PS:
The performance of classes in this library is checked by tests [here](https://github.com/GetcuReone/ComboPatterns/tree/master/ComboPatterns/ComboPatterns_AFAP/ComboPatterns.AFAP.UnitTests).

The main advantage of using this library is the ability to override the created objects. More can be in the [example](https://github.com/GetcuReone/ComboPatterns/wiki/ComboPatterns.AFAP-Example)