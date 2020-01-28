# ComboPatterns.Facade
[FacadeBase](https://github.com/GetcuReone/ComboPatterns/blob/master/ComboPatterns/Facade/ComboPatterns.Facade/FacadeBase.cs) base class for facades

## Properties
### Factory (protected)
IAbstractFactory with which the facade was created

## Methods
### Create (static)
Creation facade method. Uses a factory to create a new facade object

### GetFacade
Creation facade method. Use Create method with Factory property


The performance of the FacadeBase is tested by [tests](https://github.com/GetcuReone/ComboPatterns/blob/master/ComboPatterns/Facade/ComboPatterns.FacadeTests/FacadeTests.cs).