# Схема базы данных

Проект использует Prisma ORM с SQLite.

- Движок БД: `sqlite`
- Файл базы данных: `prisma/dev.db`
- Основной источник истины: [`prisma/schema.prisma`](./prisma/schema.prisma)

## ER-диаграмма

```mermaid
erDiagram
    User ||--o{ Playlist : владеет
    User ||--o{ UserFavorite : добавляет_в_избранное
    User ||--o{ UserSubscription : подписывается
    User ||--o{ ListenHistory : сохраняет

    Artist ||--o{ Album : выпускает
    Artist ||--o{ Track : исполняет
    Artist ||--o{ UserSubscription : имеет_подписчиков

    Album o|--o{ Track : содержит
    Track o|--|| Lyrics : имеет
    Playlist ||--o{ PlaylistTrack : содержит
    Track ||--o{ PlaylistTrack : входит_в
    Track ||--o{ UserFavorite : в_избранном
    Track ||--o{ ListenHistory : прослушан
```

## Модели

### `User`

- Первичный ключ: `id` (`String`, `cuid()`)
- Поля: `username` (уникальное), `email` (уникальное), `password`, `avatar?`, `createdAt`
- Связи: один-ко-многим с `Playlist`, `UserFavorite`, `UserSubscription`, `ListenHistory`

### `Artist`

- Первичный ключ: `id`
- Поля: `name` (уникальное), `image`, `listenersCount`, `bio?`
- Связи: один-ко-многим с `Album`, `Track`, `UserSubscription`

### `Album`

- Первичный ключ: `id`
- Поля: `name`, `cover`, `artistId`
- Связи: принадлежит одному `Artist`; содержит много `Track`
- Ограничение: составной `unique` на `([name, artistId])`

### `Track`

- Первичный ключ: `id`
- Поля: `name` (глобально уникальное), `file`, `cover`, `duration`, `explicit`, `artistId`, `albumId?`
- Связи: принадлежит одному `Artist`; опционально принадлежит одному `Album`
- Обратные связи: `Lyrics`, `PlaylistTrack`, `UserFavorite`, `ListenHistory`

### `Lyrics`

- Первичный ключ: `id`
- Поля: `trackId` (уникальное), `lines`
- Связи: один-к-одному с `Track`
- Примечание по хранению: `lines` сохраняется как JSON-строка (`ILyricsLine[]`)

### `Playlist`

- Первичный ключ: `id`
- Поля: `name`, `image?`, `pinned`, `order`, `userId`
- Связи: принадлежит одному `User`; содержит много `PlaylistTrack`
- Ограничение: составной `unique` на `([name, userId])`

### `PlaylistTrack`

- Первичный ключ: `id`
- Поля: `playlistId`, `trackId`, `order`
- Связи: таблица-связка между `Playlist` и `Track`
- Ограничение: составной `unique` на `([playlistId, trackId])`

### `UserFavorite`

- Первичный ключ: `id`
- Поля: `userId`, `trackId`
- Связи: таблица-связка между `User` и `Track`
- Ограничение: составной `unique` на `([userId, trackId])`

### `UserSubscription`

- Первичный ключ: `id`
- Поля: `userId`, `artistId`
- Связи: таблица-связка между `User` и `Artist`
- Ограничение: составной `unique` на `([userId, artistId])`

### `ListenHistory`

- Первичный ключ: `id`
- Поля: `userId`, `trackId`, `playedAt`
- Связи: принадлежит одному `User` и одному `Track`
- Индексы: `([userId, playedAt])`, `([userId, trackId])`

## Правила удаления

- Большинство внешних ключей используют `ON DELETE CASCADE`
- `Track.albumId` использует `ON DELETE SET NULL`
- Удаление `User` удаляет его плейлисты, избранное, подписки и историю прослушиваний
- Удаление `Playlist` удаляет связанные записи `PlaylistTrack`
- Удаление `Track` удаляет связанные тексты, связи с плейлистами, избранное и историю прослушиваний

## Практические замечания

- Пользовательские данные разделяются по `userId`
- Порядок плейлистов хранится в `Playlist.order`
- Порядок треков внутри плейлиста хранится в `PlaylistTrack.order`
- Названия треков уникальны во всей базе, а не только в рамках альбома или артиста
