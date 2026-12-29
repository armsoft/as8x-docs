---
layout: page
title: "ClientState enum" 
---

Հաճախորդի վիճակ։ Enum-ը նախատեսված է հաճախորդի վիճակի ստացման համար։

```c#
public enum ClientState
{
    /// <summary> նոր </summary>
    New = 0,

    /// <summary> Վերջնական </summary>
    Final = 1,

    /// <summary> Փակված </summary>
    Closed = 2,

    /// <summary> Չի գտնվել </summary>
    Deleted = 3,

    /// <summary> Սև ցուցակի հաստատողի մոտ (60 վիճակ) </summary>
    BlackList = 4,

    /// <summary> Սև ցուցակի հաստատողի մոտ (Բանկի ներքին 560 վիճակ) </summary>
    BlackListSpec = 5,

    /// <summary> Հաստատողի մոտ (101-400 վիճակներ) </summary>
    Verification = 6
}

```
