---
layout: page
title: "UpdatePhysicalClientDataRequest դաս" 
---

Այս դասը նախատեսված է ֆիզիկական անձ հաճախորդի խմբագրման համար։

Օգտագործվում է [ClientsRoutes](../routes/ClientsRoutes.md).[UpdatePhysicalClientData](../routes/ClientsRoutes.md#updatephysicalclientdata) մեթոդում։

```c#
public class UpdatePhysicalClientDataRequest
{
    /// <summary> Խմբագրվող Հաճախորդի կոդ </summary>
    public string ClientCode { get; set; }

    /// <summary> Նոր հեռախոսահամար </summary>
    public string NewMobile { get; set; }

    /// <summary> Նոր էլ. հասցե </summary>
    public string NewEmail { get; set; }

    /// <summary> Նոր քաղվածքի տրամադրման ձև </summary>
    public StatementDeliverModes? NewStmtType { get; set; } = null;

    /// <summary> Նոր փաստացի հասցե </summary>
    public Address NewCurrentAddress { get; set; } = null;

    /// <summary> Նոր գրանցման հասցե </summary>
    public Address NewRegAddress { get; set; } = null;

    /// <summary> true - գրանցման հասցեն լրացվում է որպես փաստացի հասցե </summary>
    public bool FillCurrentAddressAsReg { get; set; } = false;

    /// <summary> Տվյալների թարմացում ԷԿԵՆԳ-ից </summary>
    public bool? UpdateFromEkeng { get; set; }

    /// <summary> Անձնագրի տվյալներ </summary>
    public PassData Passport { get; set; } = null;

    /// <summary> Անձնագրի տվյալներ 2 </summary>
    public PassData Passport2 { get; set; } = null;

    /// <summary> Ակտիվացնել փակ հաճախորդին </summary>
    public bool OpenClosedClient { get; set; } = false;

    /// <summary>Զբաղվածություն</summary>
    public string NewEmployment { get; set; } = null;

    /// <summary>Կրթական մակարդակ</summary>
    public string NewEducationStage { get; set; } = null;

    /// <summary>Ընտանեկան կարգավիճակ</summary>
    public string NewMaritalStatus { get; set; } = null;

    /// <summary>Ընտանիքի անդամների քանակ</summary>
    public short? NewFamilyMembCount { get; set; } = null;

    /// <summary>Անձնական եկամուտներ</summary>
    public decimal? NewPersonalIncome { get; set; } = null;

    /// <summary>Ընտանեկան եկամուտներ</summary>
    public decimal? NewFamilyIncome { get; set; } = null;

    /// <summary> Ընդլայնված դաշտերի անունները և արժեքները </summary>
    public Dictionary<string, string> OtherFieldValues { get; set; }

    /// <summary> Նոր գանձման տեսակներ (TUNINGS աղյուսակ)</summary>
    public List<PayScaleRow> NewPayScales { get; set; } = null;

    /// <summary> Նոր արտաքին փոխանց.գանձ.տեսակ (OPAYCOMT աղյուսակ) </summary>
    public List<OuterPayScaleRow> NewOuterPayScales { get; set; } = null;

    /// <summary> Նոր դիլինգային փոխարժեքի առաջարկման եղանակ (CLIRATES աղյուսակ) </summary>
    public List<CliRateRow> NewCliRates { get; set; } = null;

    /// <summary> Նոր պատասխանատուների ցուցակ (RESP աղյուսակ) </summary>
    public List<ResponsiblePersonRow> NewResponsiblePersons { get; set; } = null;
    
    /// <summary> Սև ցուցակի ստուգման ռեժիմ </summary>
    public BlackListCheckModes BlackListCheckMode { get; set; } = BlackListCheckModes.CheckAndForbid;

    /// <summary>
    /// true - փոփոխությունները հաստատվում են անմիջապես (առանց 100-400 վիճակների), անհրաժեշտության դեպքում գնում է միայն սև ցուցակի հաստատման,
    /// false - փոփոխությունները ուղարկվում են հաստատման (100-400 վիճակներ)
    /// </summary>
    public bool StoreInFinalState { get; set; } = true;
}
```

* [PassData](../types/PassData.md) դասի նկարագիր
* [Address](../types/Address.md) դասի նկարագիր 
* [StatementDeliverModes](../types/StatementDeliverModes.md) enum-ի նկարագիր
* [PayScaleRow](../types/PayScaleRow.md) դասի նկարագիր
* [OuterPayScaleRow](../types/OuterPayScaleRow.md) դասի նկարագիր
* [ResponsiblePersonRow](../types/ResponsiblePersonRow.md) դասի նկարագիր
* [CliRatesRow](../types/CliRatesRow.md) դասի նկարագիր
* [BlackListCheckModes](../types/BlackListCheckModes.md) enum-ի նկարագիր
