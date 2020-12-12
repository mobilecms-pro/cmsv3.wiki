# Класс менеджера событий EventDispatcher
1. [Методы](https://github.com/mobilecms-pro/cmsv3/wiki/EventDispatcher-class/_edit#%D0%9C%D0%B5%D1%82%D0%BE%D0%B4%D1%8B)
2. [Примеры](https://github.com/mobilecms-pro/cmsv3/wiki/EventDispatcher-class/_edit#%D0%9F%D1%80%D0%B8%D0%BC%D0%B5%D1%80%D1%8B)
### Методы:

```php
EventDispatcher->dispatch(object $event); 
```
Вызывает всех слушателей события

```php
EventDispatcher->getListenersForEvent(object $event);
```
Возвращает всех слушателей для указанного события в виде массива

```php
EventDispatcher->attachListener(string $eventName, $listener);
```
Прикрепляет слушателя к указанному событию

### Примеры:
Событие сохраняющее и возвращающее данные
```php
class FooEvent {
    private $data = [];
    public function getEventData() {
        return $this->data;
    }
    public function setEventData(array $data) {
        $this->data = $data;
    }
}
```
Слушатель события
```php


class FooEventListener {
    public function fooEvent(object $event) {
        
    }
}
```