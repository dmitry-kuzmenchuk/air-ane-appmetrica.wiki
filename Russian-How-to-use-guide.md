## Порядок использования:
1) Получить экземпляр объекта AppMetrica статическим методом `AppMetrica.getInstance()`;
2) Инициализировать Yandex AppMetrica методом `instance.initialize(apiKey)`,
где `instance` - экземпляр объекта AppMetrica, а `apiKey` - ключ приложения AppMetrica;
3) Расширение само получает реферальную ссылку (если она присутствует) и отправляет событие в AppMetrica,
при условии, что в манифесте приложения указан BroadcastReceiver (MetricaEventHandler);
4) Если требуется отослать в AppMetrica свое событие - испольузется `instance.reportEvent(event)`, где `event` - имя события в виде строки;

## Необходимые разрешения:

`<uses-permission android:name="android.permission.INTERNET"/>`

`<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>`

## Необходимая информация о сервисах и ресиверах:
![Android Manifest](https://i.imgur.com/wPx7QOQ.jpg)