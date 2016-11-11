## API для отсылки событий от паблишера/рекламодателя

#### HTTP endpoint

`GET http://ad.dispply.com/v2/events`

#### Параметры запроса (GET)

### Query Parameters

Parameter | Required | Default | Description
--------- | ------- | ------- | -----------
ip | false | Requester's ip | Device IP
user_agent | false | Requester's user-agent | Device user-agent
sdk_version | Yes | No | Version of used SDK
ag_key | Yes | No | Token for identifying audience group
ios_idfa | Yes, for iOS| No | iOS advertising ID
gaid | Yes, for android | No | Android advertising ID
user_key | false | No | Custom user identifier
event_name | false | No | Name of event: Purchase, Login etc
sale | false | No | Amount of purchase in USD. Ex. 0.5
created_at | false | No | Date of event

## High-level архитектура для events-pipeline

* События логируются в стрим `events` для складирования на S3 и уходят в SQS для обработки воркерами
* При обработке клика и конверсии уходит дополнительное событие в S3/SQS (чтобы обрабатывать события от пользователя в одном месте)
* Собираются события для пользователей по которым есть идентификатор
* Обработчик событий хранит некую лимитированную историю по событиям (возможно в отдельной базе, так как объём её будет больше) и обновляет в базе профилей принадлежность пользователя к какому-либо сегменту
* Матчинг сегментов/аудиторий происходит для пользователя при обработке каждого события согласно правилам, описывающим аудиторию