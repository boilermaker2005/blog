# 业务相关

| key                                                | value                                                                             | 数据结构   |
| -------------------------------------------------- | --------------------------------------------------------------------------------- | ------ |
| `bbdraw:activity:info:<activityId>`                | 包括 acticityId、activityRule、活动起止时间等信息的对象                                           | String |
| `bbdraw:activity:items:<activityId>`               | key 为 itemId；<br>value 包括 awardId、itemTitle、itemSubtitle、itemRate、sort、ruleModels | Hash   |
| `bbdraw:activity:ratetable:<level>`                | key 为 概率槽位编号；<br>value 为 awardId                                                  | Hash   |
| `bbdraw:activity:raterange:<level>`                | 概率表的槽位数量                                                                          | String |
| `bbdraw:activity:itemquota:<activityId>:<awardId>` | 奖项剩余库存                                                                            | String |
| `bbdraw:activity:itemquota:reservation:<orderId>`  | acticityId + awardId                                                              | String |


# 限流相关

| key                                              | value                | 数据类型   | TTL（s）        |
| ------------------------------------------------ | -------------------- | ------ | ------------- |
| `bbdraw:security:limit:requestcount:<dimension>` | 请求计数                 | String | `window`      |
| `bbdraw:security:limit:hitcount:<dimension>`     | 触发限流的次数              | String | `banWindow`   |
| `bbdraw:security:limit:ban:<dimension>`          | 序列化的字符串 `"1"`，表示封禁存在 | String | `banDuration` |
