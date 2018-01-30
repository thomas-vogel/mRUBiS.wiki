
For the CompArch metamodel, we defined a notation and realized a corresponding graphical modeling editor. The notation and editor can be used to create, edit, and visualize CompArch models.
The notation is inspired by the notation for software architectures proposed by Kramer and Magee (J. Kramer and J. Magee. 2007. Self-Managed Systems: an Architectural Challenge. In Future of Software Engineering (FOSE). IEEE, 259-268. [(Paper)](http://dx.doi.org/10.1109/FOSE.2007.19).
The editor is based on [Eclipse Sirius](http://www.eclipse.org/sirius/) and running in the Eclipse IDE.

The notation comprises four types of diagrams:
 1. Overview Diagram
 2. Interface Type Diagram
 3. Component Type Diagram
 4. Tenant Architecture Diagram

**Please note the technical details of the modeling editor at the end of the page.**

## Overview Diagram
This diagram provides an overview of the whole CompArch model, that is, the interface types, component types, and tenant architectures.
The following screenshot shows an example model for the mRUBiS system with a list of component types, interface types, and two tenants.
This diagram can be used to add new component types, interface types, and tenants to the system either by using the Palette on the right or by interacting with the diagram. A component type, interface type, or tenant can be removed from the model by marking it in the diagram and then deleting it with the delete key or the context menu (right click with mouse).

Double-clicking on a component type, interface type, or tenant opens the corresponding diagram, namely, Interface Type Diagram, Component Type Diagram, or Tenant Architecture Diagram. If the corresponding diagram does not exist yet, it will be created automatically with the double click. These other diagrams are used to specify in detail the corresponding component types, interface types, and tenants.

If there are issues annotated to a tenant architecture, the corresponding tenant is displayed red in the Overview Diagram.

<a href="./figs/OverviewDiagram.png">![Overview Diagram](./figs/OverviewDiagram.png "Overview Diagram")</a>

## Interface Type Diagram
Using this diagram, an interface type created in the Overview Diagram is specified in detail, that is, by specifying its methods. Thus, method specifications are added and removed from interface types here. For each interface type ,there is one Interface Type Diagram.

<a href="./figs/InterfaceTypeDiagram.png">![Interface Type Diagram](./figs/InterfaceTypeDiagram.png "Interface Type Diagram")</a>

## Component Type Diagram
After a component type has been added in the Overview Diagram, it can be specified in detail by associating interface types (see Interface Type Diagram) as required or provided interface types to the component type. Moreover, (configuration) parameter types are defined and added to the component type here. Likewise, required and provided interface types as well as parameter types are removed from a component type in this diagram. For each component type, there is one Component Type Diagram.

The following screenshot shows a component type that provides four interface types, requires four interface types, and has one (configuration) parameter type. By double-clicking on a provided or required interface type and on a parameter type, more information about the corresponding element is provided.

<a href="./figs/ComponentTypeDiagram.png">![Component Type Diagram](./figs/ComponentTypeDiagram.png "Component Type Diagram")</a>

## Tenant Architecture Diagram
This diagram is more complex than the other ones as it defines the software architecture of a tenant. Using this diagram, specified component types (see Component Type Diagram) can be instantiated and then wired by connectors (in particular, a connector wires a required interface of a component to a provided interface of another component). Additionally, values of (configuration) parameters can be set by clicking on parameters.

<a href="./figs/TenantArchitectureDiagram.png">![Tenant Architecture Diagram](./figs/TenantArchitectureDiagram.png "Tenant Architecture Diagram")</a>

Besides the components with their required interfaces, provided interfaces, and parameters, and the connectors, the runtime level elements (exceptions, performance statistics, monitored properties, and component state) and the annotation elements (working data, issues, and adaptation strategies) are also visualized in the Tenant Architecture Diagram if they exist in a CompArch model. Double-clicking in such elements provides more information about the corresponding element. To avoid overloading the diagram, the modeling editor provides filters to hide these elements so that only the software architecture without any runtime level and annotation elements is shown.

The following screenshot shows the Tenant Architecture Diagram with an annotated Issue of type `CF1` (critical failure 1) to the `Authentication Service` component as well as occurring exceptions thrown by the provided interface of the `Inventory Service` component.

<a href="./figs/TenantArchitectureDiagram+RuntimeElements.png">![Tenant Architecture Diagram with Runtime Level Elements](./figs/TenantArchitectureDiagram+RuntimeElements.png "Tenant Architecture Diagram with Runtime Level Elements")</a>

The following screenshot shows the Tenant Architecture Diagram that includes performance data of architectural elements.

<a href="./figs/TenantArchitectureDiagram+Performance.png">![Tenant Architecture Diagram with Performance Data](./figs/TenantArchitectureDiagram+Performance.png "Tenant Architecture Diagram with Performance Data")</a>

## Technical Details about the CompArch Modeling editor

### Models and Diagrams
A CompArch model is stored in a file with the ending `.comparch`. This file only contains the contents of the model. For such a model, a _Sirius Representations File_ can be created using the Eclipse new file dialog (File > New (> Other...) > Representations file). This representations file references a `.comparch` file that stores the model. It then contains the diagrams for the referenced model (`.comparch` file). A representations file has the ending `.aird`. Both files, the `.comparch` and the `.aird` files, are synchronized by the editor. For instance, when changing the diagram beyond layouting elements, the underlying model is changed as well.

<a href="./figs/Model+Representations-Files.png">![Model and Representations Files](./figs/Model+Representations-Files.png "Model and Representations Files")</a>

### Modeling Perspective
When using the CompArch Modeling Editor, it is recommended to use the _Modeling_ perspective in Eclipse.
In Eclipse use Window > Perspective > Open Perspective. Then select _Modeling_.

It allows opening the `.aird` file in the _Model Explorer_ with a double click to navigate to the diagrams (see figure below). A diagram is opened with a double click. We recommend opening the `OverviewDiagram` first since it supports navigating to the other diagrams (i.e., the Component Type Diagrams, Interface Type Diagrams, and Tenant Architecture Diagrams) by double clicks (see previous description of the Overview Diagram).  

<a href="./figs/Model+Representations-Files+.png">![Model and Representations Files](./figs/Model+Representations-Files+.png "Model and Representations Files")</a>


### Properties View
When using the CompArch Modeling Editor, open the _Properties_ view in Eclipse as this view shows additional information about the model, particularly about the selected model element. For instance, the attribute values of an element can be seen and edited.
In Eclipse use Window > Show View. Then select _Properties_.
