# Sidekiq

> Оглавление:
> 1. [Offers searcher](https://github.com/denisssss43/rieltor_api/wiki/Sidekiq#Offers-searcher)
> 1. [Offers parser](https://github.com/denisssss43/rieltor_api/wiki/Sidekiq#Offers-parser)
> 1. [Offers parser address](https://github.com/denisssss43/rieltor_api/wiki/Sidekiq#Offers-parser-address)

## Offers searcher
Описание:
> `offers_searcher` - поисковик риэлторских предложений.
>
> Обходит все источники и собирает описания предложений. Создает пустую запись в таблице `offers` и заполняет в ней поля:
> - `resource`, 
> - `description` (*значение `description` в таблице `offers` уникально (если запись с текущим значением `description` ранее создана, то новая запись не добавляется)*), 
> - `sidekiq_status` заполняется значением `:searcher`.

## Offers parser
Описание:
> `offers_parser` - парсер риэлторских предложений. 
> 
> Обходит все записи в таблице `offers` со статусом `:searcher` и парсит значение поля `description`. Заполняет результатом параса поля: 
> - `price`, 
> - `room_count`, 
> - `floor_number`, 
> - `apartment_number`, 
> - `is_furniture`, 
> - `is_realtor`, 
> - `rental_period`, 
> - `sidekiq_status` заполняется значением `:parser`.
>
> Так же создает записи в таблицах: 
> - `telephone_number`, 
> - `urls`, 
> - `hashtags`.

## Offers parser address
Описание:
> `offers_parser_address` - парсер риэлторских предложений для поиска точного адреса.
> 
> Обходит все записи в таблице со статусом `:parser` и ищет в поле `description` подстроку с похожим на адрес значением. Определение и нормализация адреса осуществляется с помощью `Яндекс.Карт`.
> Создает новую запись (*в случае если запись не была добавлена ранее*) в таблице `addresses` и привязывает ее к текущей записи в таблице `offers`. 
> 
> В случае успешного определения адреса поле `sidekiq_status` заполняется значением `:completed`, в случае если адрес не был определен поле `sidekiq_status` заполняется значением `:error`.