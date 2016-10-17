### API для запрашивания рекламы для JS Tag или SDK, либо прямой интеграции по Native API

#### HTTP endpoint

`GET http://ad.dispply.com/v2/ads/:placement_id`

#### Параметры запроса (GET)

### Query Parameters

Parameter | Required | Default | Description
--------- | ------- | ------- | -----------
ip | false | Requester's ip | Device IP
user_agent | false | Requester's user-agent | Device user-agent
platform | false | No | Device platform (ios/android)
device_type | false | phone | Device type (phone/tablet)
ad_type | false | image | Type of advertising (native/interstitial/html/banner)
format | false | No | Creative's format (ex. 120x80)
content | false | title,icon,main | Required content separated by comma: title,desc,icon,main
callback | false | No | Callback function for [JSONP](https://en.wikipedia.org/wiki/JSONP) request
ios_idfa | false| No | iOS advertising ID
gaid | false | No | Android advertising ID
user_key | false | No | User's ID for frequency capping and profile (replacement for Google's GAID and iOS IFA when disabled ad tracking in iOS 10)
