## Description

INTAComponent is a native interface for a component. Cast an IOTAComponent interface to INTAComponent using QueryInterface, the [Supports](http://docwiki.embarcadero.com/Libraries/Sydney/en/System.SysUtils.Supports) function, or the [as](http://docwiki.embarcadero.com/RADStudio/Sydney/en/Class_References#The_as_Operator) keyword.

A native component interface lets a wizard gain access to the actual TComponent or TPersistent pointer. The actual pointer value is needed if you want to modify the value of a class-type property. As with any other INTA… interface, you can use INTAServices only in a expert/wizard that uses packages (either by being installed in a package or by being installed in a DLL that uses runtime packages).

## Hierarchy

Up to Parent: [IUnknown](IInterface)

## Methods

| Method | Description |
| ------------- | ------------- |
| GetPersistent | Returns the actual TComponent/TPersistent. |
| GetComponent | Returns the TComponent if this interface is a TComponent else nil. |

## Properties
There are no properties.
