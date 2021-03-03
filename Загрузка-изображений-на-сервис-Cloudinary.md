В связи с тем, что сервис Heroku не позволяет хранить загруженные файлы в своей файловой системе, рекомендуется использовать облачное хранилище такое как Amazon S3 или [Cloudinary](https://cloudinary.com/). В данной статье описывается один из способов загрузки изображений в сервис [Cloudinary](https://cloudinary.com/), так как данный сервис не требует привязки карты и является более доступным для выполнения учебной задачи, чем его аналоги. 

[Cloudinary](https://cloudinary.com/) позволяет вам загружать фото, видео, и другие файлы, при этом обрабатывая их на лету и предоставляя CDN. 

#### Получение строки подключения Cloudinary:
- Зарегистрируйтесь прейдя по адресу <https://cloudinary.com/users/register/free>
- После успешной регистрации вас направит на ваш Dashboard, в верхней части которого вы увидите ваши данные для подключения к сервису.  
В данном случае мы будем использовать строку подключения:  
```API Environmentvariable:CLOUDINARY_URL=cloudinary://***************:***************************@yourname```. 

#### Установка зависимостей:
Для данного приложения нам понадобится установить несколько зависимостей:
- [express](https://expressjs.com/) - установка: ```npm i express```
- [dotenv](https://github.com/motdotla/dotenv#readme) - для хранение переменных среды. Установка: ```npm i dotenv```
- [cloudinary](https://github.com/cloudinary/cloudinary_npm) - официальная библиотека Cloudinary для node. Установка ```npm i cloudinary```
- [multer](https://github.com/expressjs/multer/blob/master/doc/README-ru.md) - middleware для обработки multipart/form-data. Установка ```npm i multer```

#### Создание простого приложения по загрузке фото:
- Создадим файл .env в корне приложения который будет содержать строку подключения Cloudinary.
- Файл app.js будет содержать код приложения:  
``` javascript
require('dotenv').config()
const express = require('express');
const cloudinary = require('cloudinary').v2
const multer = require('multer');
const path = require('path');
const fs = require('fs/promises');

const app = express();

const loader = multer({dest: path.join(__dirname, 'tmp')});

app.post('/', loader.single('avatar'), async function (req, res) {
  try {
    const result = await cloudinary.uploader.upload(req.file.path);
    res.send(result);
  } catch (error) {
    res.send(error);
  }
  fs.unlink(req.file.path);
});

const port = process.env.PORT || 3000;

app.listen(port, () => console.log(`http://localhost:${port}`));
```
При успешной загрузке изображения данный код вернёт ответ в виде:
```
 {
    "asset_id": "1380d8c0574dd3ed94be8f8b34bcfae0",
    "public_id": "xaua2n2oplur3svekazr",
    "version": 1614785957,
    "version_id": "03be229d89d9c89956317cdd08c4b68c",
    "signature": "570167dec43f0a6c12f49adeccb09cb06d1ec881",
    "width": 985,
    "height": 1137,
    "format": "jpg",
    "resource_type": "image",
    "created_at": "2021-03-03T15:39:17Z",
    "tags": [],
    "bytes": 220759,
    "type": "upload",
    "etag": "7d56a9fe956be4652c09699df9ca98a1",
    "placeholder": false,
    "url": "http://res.cloudinary.com/dfrwqfpwskh/image/upload/v36549860957/xaua2n2oplur3svekazr.jpg",
    "secure_url": "https://res.cloudinary.com/dfrwqfpwskh/image/upload/v36549860957/xaua2n2oplur3svekazr.jpg",
    "access_mode": "public",
    "original_filename": "cf37a690a20aaeba63c840a8c4456254"
}
```

Поле ```secure_url``` содержит адрес загруженного фото. Убедиться в этом вы сможете открыв его в браузере.

#### Создание пресета обработки изображения:
Чтобы воспользоваться возможностью обработки изображения на лету, создадим создать пресет загрузки файла(так же можно создавать пайплайны обработки и многое другое. Больше вы найдёте в документации к сервиса).
- Перейдите в раздел **settings** в правом верхнем углу вашей дешборды. 
- Выберите вкладку **Upload**.
- Пролистайте вниз до пункта Upload presets и нажмите **Add upload preset**.
- Задайте имя пресета в разделе **Upload preset name** и папку в которую по умолчанию будут сохранены изображения в разделе **Folder**.
- Перейдите в левом меню на пункт **Upload Manipulations**. Тут вы можете выбрать формат изображения, задать трансформации и настроить URL для оповещений.
- Для примера зададим формат png и параметры трансформации ```bo_1px_solid_rgb:ffffff,c_fill,co_rgb:ffffff,e_redeye,g_faces:center,h_180,o_100,r_max,w_180,z_1.0``` в поле **Incoming Transformation**. Данная настройка сделает из фото круглый аватар заданных размеров, убрав эффект красных глаз и отцентрировав лицо с приближением. 
- Добавим в функцию загрузки опции, чтобы активировать пресет: 
``` javascript
app.post('/', loader.single('avatar'), async function (req, res) {
  try {
    const result = await cloudinary.uploader.upload(req.file.path, {upload_preset: 'avatarPreset'});
    res.send(result);
  } catch (error) {
    res.send(error);
  }
  fs.unlink(req.file.path);
});
```
Теперь загруженное изображение будет сохранено как круглый аватар с приближенным лицом в центре. 




