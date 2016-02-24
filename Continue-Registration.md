# Inputs and buttons
**Фамилия**<br>
`id="input-surname" ` <br>
`name="input-surname"`<br>
***
**Имя**<br>
`id="input-name"` <br>
`name=" input-name"`<br>
***
**Отчество**<br>
`id="input-lastname" ` <br>
`name="input-lastname"`<br>
***
**Пол**<br>
`id="male" ` <br>
`name="male"`<br>
`id="female" ` <br>
`name="female"`<br>
***
**Телефон**<br>
`id="number" ` <br>
`name="number"`<br>
***
**Страна**<br>
`id="country" ` <br>
`name="country"`<br>
***
**Город**<br>
`id="city" ` <br>
`name="city"`<br>
***
**Выберите фотографию**<br>
Через модальное окно:`id="choose-photo"` <br>
Два блока:<br>
1. `id="select-photo"` - добавить кавычки <br>
2. `id="edit-photo"`<br>
Кнопка сохранить: `id="save-photo"`
***
**Готово**<br>
`id="submit" ` <br>
Нужно добавить: `name="submit"`<br>
***
# Scripts <br>
**Скрипт для автоматического заполнения страны/города**<br>
`<script type="text/javascript">`<br>
`   window.onload = function () {`<br>
`      jQuery("#city").val(ymaps.geolocation.city);`<br>
`      jQuery("#country").val(ymaps.geolocation.country);`<br>
`   }`<br>
`</script>`<br>
***
**Скрипт для автоматического заполнения страны/города**<br>
`<script type="text/javascript">`<br>
`   $("#photo").cropper({`<br>
`      mouseWheelZoom: false,`<br>
`      mavable: false,`<br>
`      built: function () {`<br>
`         $("#photo").cropper("setAspectRatio", 1 / 1);`<br>
`      }`<br>
`   });`<br>
`</script>`<br>
***
**Скрипт для переключения между блоками при выборе фотографии**<br>
`<script type="text/javascript">`<br>
`   function GotoEdit()`<br>
`   {`<br>
`      document.getElementById('select-photo').style.display='none';`<br>
`      document.getElementById('edit-photo').style.display='block';   `<br>
`   }`<br>
`   function GotoChosen()`<br>
`   {`<br>
`      document.getElementById('edit-photo').style.display='none';`<br>
`      document.getElementById('select-photo').style.display='block';   `<br>
`   }`<br>
`</script>`<br>
