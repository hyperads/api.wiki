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
ad_type | false | image | Type of advertising (native/interstitial/html/banner|video)
format | false | No | Creative's format (ex. 120x80)
content | false | title,icon,main | Required content separated by comma: title,desc,icon,main
callback | false | No | Callback function for [JSONP](https://en.wikipedia.org/wiki/JSONP) request
ios_idfa | false| No | iOS advertising ID
gaid | false | No | Android advertising ID
user_key | false | No | User's ID for frequency capping and profile (replacement for Google's GAID and iOS IFA when disabled ad tracking in iOS 10)

#### Формат ответа

```json
{
  "status": "success",
  "user": {"key": ":id"},
  "settings": {"close_timer": 1, "viewability": 2},
  "ads": [
    {
      "title": "Ad title",
      "description": "Ad description",
      "rating": "3.44",
      "ratings_count": "9872",
      "click_url": "http://click.com",
      "type": "native|html",
      "creatives": {
        "icon": {
          "url": "http://cdn.com/icon",
          "width": "60",
          "height": "60"
        },
        "image": {
          "url": "http://cdn.com/image",
          "width": "1200",
          "height": "627"
        },
        "video": "VAST"
      },
      "beacons": ["http://pixel.com"]
    }
  ]
}
```

#### Описание ключей JSON ответа

* `status` – Всегда `OK` если ответ обработан корректно
* `ads` – Коллекция объектов Ad. [Описание](#ad)
* `user` Объект пользователя. [Описание](#user)

#### User

* `user.key` – уникальный идентификатор (GUID) пользователя генерируемый при каждом запросе

#### Ad

* `ad.type` Тип ответа для рекламного объявления.