### API для получения VAST XML для использования в DFP или MoPub

#### HTTP endpoint

`GET http://ad.dispply.com/v2/vast/:placement_id`

#### Параметры запроса (GET)

### Query Parameters

Parameter | Required | Default | Description
--------- | ------- | ------- | -----------
ip | false | Requester's ip | Device IP
user_agent | false | Requester's user-agent | Device user-agent
gaid | false | No | Google identifier for Advertiser
ios_idfa | false | No | iOS identifier for Advertiser