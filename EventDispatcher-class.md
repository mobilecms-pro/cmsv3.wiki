# Класс менеджера событий EventDispatcher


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
        return $this->data();
    }
    public function setEventData(array $data) {
        $this->data = $data;
    }
}
```
Слушатель события
```php
class FooEventListener {

}
```