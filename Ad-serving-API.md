### API для запрашивания рекламы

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
type | false | native | Type of advertisement: native/interstitial/html/banner/video/native_video/rewarded_video. Multiple values separated by "\|"
format | false | No | Creative's format (ex. 120x80)
content | false | title,icon,main | Required native content separated by comma: title,desc,icon,main
vast_tag | false | No | Values: true, 1. Return VAST Tag link instead of VAST XML in response
callback | false | No | Callback function for [JSONP](https://en.wikipedia.org/wiki/JSONP) request
ios_idfa | false| No | iOS advertising ID
gaid | false | No | Android advertising ID
limit | false | 1 | Count of advertisements
user_key | false | No | User's ID for frequency capping and profile (replacement for Google's GAID and iOS IFA when disabled ad tracking in iOS 10)

#### Формат ответа

```json
{
  "status": "success",
  "user": {"key": ":id"},
  "settings": {"close_timer": 1, "viewability": 2, "redirect":"direct"},
  "ads": [
    {
      "title": "Ad title",
      "description": "Ad description",
      "rating": "3.44",
      "ratings_count": "9872",
      "click_url": "http://click.com",
      "cta":"Install Now!",
      "type": "native|html|video",
      "vast": "VAST",
      "vast_tag": "Link to VAST Tag",
      "creatives": {
        "icon": {
          "url": "http://cdn.com/icon",
          "width": 60,
          "height": 60
        },
        "image": {
          "url": "http://cdn.com/image",
          "width": 1200,
          "height": 627
        },
        "markup": "HTML content",
        "vast": "VAST XML",
        "vast_tag": "Link to VAST Tag"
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
* `settings` Объект настроек плейсмента. [Описание](#settings)

#### User

* `user.key` – уникальный идентификатор `GUID` пользователя, генерируемый при каждом запросе либо пересылаемый из GET переменной `user_key`. Паттерн использования для SDK следующий: при каждом запросе рекламы мы пересылаем в `user_key` идентификатор пользователя который храним в приложении, при первом запросе его не будет, поэтому не пересылаем ничего. В ответе `adserver` всегда генерирует новый `GUID` если идентификатор не присылали и SDK соотв. сохраняет его в приложении и при последующих запросах уже пересылает.

#### Settings

* `settings.viewability` – время видимости рекламного объявление на экране устройства для отправки трекинговых пикселей (в секундах).

* `settings.close_timer` – время, в течение которого не показывается кнопки закрытия для `Interstitial`. В это время отображается таймер обратного отсчёта.

* `settings.redirect` – используется в android-версии для указания способа перехода по URL при клике на рекламу. Определяется использованием нативного приложения из системы или web-браузера.

#### Ad

* `ad.type` Тип ответа для рекламного объявления. В зависимости от него меняется структура объекта `Ad`. Типы ответов такие: `native`, `html`, `video`.

Тип `native`

* `ad.title` – заголовок объявления.
* `ad.description` – описание объявления.
* `ad.cta` – Текст кнопки (CTA – Call to Action).
* `ad.rating` – рейтинг рекламируемого приложения (если рекламируется приложение).
* `ad.ratings_count` – количество оценок приложения (если рекламируется приложение).
* `ad.click_url` – трекинговая ссылки для перехода по объявлению (каждый переход отображается в статистике).
* `ad.beacons` – массив трекинговых ссылок для записи показа. По ссылке отдаёся `gif` размером `0х0`. В момент показа необходимо делать запрос по каждой из ссылок (каждый переход отобразится в статистике).
* `ad.creatives.icon` – Ссылка на иконку (если запрашивалась).
* `ad.creatives.main` – Ссылка на банер-картинку (если запрашивалась).
* `ad.creatives.vast` – `xml` строка в формате [VAST](https://www.iab.com/guidelines/digital-video-ad-serving-template-vast-3-0/) (если запрашивалась) .
* `ad.creatives.vast_tag` – ссылка на VAST TAG если передана опция vast_tag.

Тип `html`

* `ad.markup` – HTML строка, которая должна быть отображена. Наши трекинговые пиксели уже должны быть приложены в виде `img` тэгов.

Тип `video` TODO

* `ad.vast` – `xml` строка в виде формата [VAST](https://www.iab.com/guidelines/digital-video-ad-serving-template-vast-3-0/).
* `ad.vast_tag` – ссылка на VAST TAG если передана опция vast_tag.
