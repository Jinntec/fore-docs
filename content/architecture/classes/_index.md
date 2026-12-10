---
title: "Fore Classes"
menuTitle: ""
date: 2025-03-05T13:54:49+01:00
tags: []
---

## Bindings

<section id="classes">
{{<mermaid>}}

classDiagram
Binding <|-- NodeBinding
Binding <|-- FacetBinding
Binding <|-- ControlBinding
Binding <|-- TemplateBinding
Binding <|-- RepeatBinding


    class Binding{
      +String xpath
      +Object Binding
      +update()
    }
    class ControlBinding{
      +fx-control control
      +refresh()
    }
    class NodeBinding{
      +ModelItem: modelItem
      +String calculate
      +Boolean: constraint
      +Boolean: readonly
      +Boolean: required
      +Boolean: relevant
      +registerFacets()
    }
    class FacetBinding{
        +ModelItem: modelItem
        +String: facetName
        +compute()
        
    }
    class TemplateBinding{
        +evaluateTemplateExpression()
    }
    class RepeatBinding{
        +refresh()
    }

{{< /mermaid >}}
</section>
