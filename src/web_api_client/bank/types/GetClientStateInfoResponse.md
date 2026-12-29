---
layout: page
title: "GetClientStateInfoResponse դաս" 
---

Այս դասը նախատեսված է հաճախորդի վիճակը ստանալու համար։

Օգտագործվում է [ClientsRoutes](../routes/ClientsRoutes.md).[GetClientStateInfo](../routes/ClientsRoutes.md#getclientstateinfo) մեթոդում։

```c#
public class GetClientStateInfoResponse
{
    /// <summary> Հաճախորդի վիճակ </summary>
    public ClientState ClientState { get; set; }

    /// <summary> Հաճախորդի կոդ </summary>
    public string ClientCode { get; set; }

    /// <summary> Հաստատողի համար, եթե <see cref="ClientState.Verification"/> է </summary>
    public short? VerificationLevel { get; set; }
}
```
* [ClientState](../types/ClientState.md) enum-ի նկարագիր
