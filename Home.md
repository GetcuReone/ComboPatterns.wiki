# Welcome to the ComboPatterns wiki!

This project is my implementation of pattern combinations that I worked with.
Over time, I will replenish the documentation. Implemented pattern combinations will be listed on this page.
For implementation, I used c # language.

## ComboPatterns
This library contains a set of interfaces that will be used later for Implementation. More [here](https://github.com/GetcuReone/ComboPatterns/wiki/ComboPatterns)

## ComboPatterns.Factory
This project contains an implementation of the interface IAbstractFactory. The interaction of most pattern implementations will be built on this interface. An implementation is class [FactoryBase](https://github.com/GetcuReone/ComboPatterns/blob/master/ComboPatterns/Factory/ComboPatterns.Factory/FactoryBase.cs) with simply a method of creating objects.

The performance of the FactoryBase is tested by [tests](https://github.com/GetcuReone/ComboPatterns/tree/master/ComboPatterns/Factory/ComboPatterns.FactoryTests).

## ComboPatterns.Facade
This project contains an implementation of the interface IFacade. The interaction of most pattern implementations will be built on this interface. An implementation is class [FactoryBase](https://github.com/GetcuReone/ComboPatterns/blob/master/ComboPatterns/Facade/ComboPatterns.Facade/Facade.cs) with simply a method of creating objects.

The performance of the FacadeBase is tested by [tests](https://github.com/GetcuReone/ComboPatterns/tree/master/ComboPatterns/Facade/ComboPatterns.Facade).

