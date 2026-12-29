---
layout: page
title: "GetClientStateInfoRequest դաս" 
---

Այս դասը նախատեսված է հաճախորդի վիճակը ստանալու համար։

Օգտագործվում է [ClientsRoutes](../routes/ClientsRoutes.md).[GetClientStateInfo](../routes/ClientsRoutes.md#getclientstateinfo) մեթոդում։

```c#
public class GetClientStateInfoRequest
{
    /// <summary> Հաճախորդի կոդ </summary>
    public string ClientCode { get; set; }

    /// <summary> Ունիկալ համար </summary>
    public string ClientOuterID { get; set; }
}
```
