## 參數說明
`ModifierType`
feat | Information
---|---
`Flat` | 基礎值
`PercentAdd` | 百分比加
`PercentMulti` | 百分比乘

## 主要功能 
`IStatController` 
feat | Information
--- | ---
`AddAmount`(string statId , int amount) | modify base amount of stat 修改基礎數值
`AddModifier`(string statId , `ModifierType` modifierType , int amount) | create a modifer in stat 新增修改器給數值
`CreateStat`(string ownerId , string dataId , int amount) | create a stat 建立數值
`RemoveStat`(string id); | remove a stat , 移除一個數值
`RemoveStatByOwner`(string ownerId); | remove stats of `owner` , | 移除`Onwer`的數值
`RemoveAllModifier`(string statId) | Remove all modifiers of stat 移除該數值上所有的修改器
`RemoveModifier`(string statId , string modifierId) | remove a modifier by id 移除修改器
`SetAmount`(string statId , int amount) | set base amount of state 設定基礎數值

## 儲存庫
`IStatRepository`

feat | Information
--- | ---
`FindStat`(string statId) | find a stat , 查詢數值，使用`StatId`
`FindStat`(string ownerId , string dataId) | 查詢數值，使用`StatId` 跟`DataId`
`FindStatsByOwnerId`(string ownerId) | find stats by ownder , 查詢`Owner`的所有數值
`DeleteAllStat`(string ownerId) | remove all stats of owner from repository , 從儲存庫中移除所有`Owner`的數值
`FindModifer`(string statId , string modifierId) | find a modifier , 查詢修改器
