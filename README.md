# web-lab4
# Связи моделей. Внешний вид шаблона

**Вариант:** 6

**Цель работы:** Освоить создание и настройку связей между моделями Django (ForeignKey, ManyToManyField, OneToOneField), изучить параметры связей (on_delete, related_name, null, blank, default), 
научиться применять миграции при добавлении связей к существующим моделям, а также настраивать отображение связанных данных в административной панели Django.

## Задание из методички

Применил и активировал виртуальное окружение: `python -m venv venv` `source venv/Scripts/activate`.

Установил django: `pip install django pillow`.

Создал проект: 
```
django-admin startproject MySite
cd MySite
python manage.py startapp news
```

Подключил приложение:

<img width="291" height="182" alt="{506AA0CA-B02A-4216-A2D1-AE180250354C}" src="https://github.com/user-attachments/assets/1dfa183b-9743-4e09-80ca-5b5136fe569a" />

Написал модель `news/models.py`

<img width="935" height="661" alt="{EA5F7C6B-7E3B-4A09-A96B-5498169DFDDD}" src="https://github.com/user-attachments/assets/7725e824-9654-466d-8640-92c075e8dbfe" />

Написал админку `news/admin.py`

<img width="804" height="412" alt="{C2A13CAE-C67A-4BFA-A205-88C1E0E96E59}" src="https://github.com/user-attachments/assets/0e361506-969a-48db-a41b-d0837984d1e5" />

Применил миграции, создал суперпользователя и запустил сервер:
```
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Вошел в админку и добавил категории:

<img width="835" height="528" alt="{AFDD71DC-FD87-487C-B02F-F81FF0DBAF62}" src="https://github.com/user-attachments/assets/b1d696ed-3876-461f-acd7-c13ff8a10df7" />

Перешел в раздел Новости и добавил их:

<img width="995" height="674" alt="{7C534209-091E-4DEB-B5E0-8568C04ECFBB}" src="https://github.com/user-attachments/assets/4709a76d-8079-4c27-a30f-d12a73f94166" />

В разделе отображаются корректно добавленные категории:

<img width="1629" height="538" alt="{851DEC23-27A5-4127-B232-E02405015E3B}" src="https://github.com/user-attachments/assets/a39b5f94-74ba-450e-8e0e-0afb9b0e795f" />

## Индивидуальное задание

Задание варианта 6:

<img width="550" height="286" alt="{F6F6FD56-7E8F-4959-B184-2BB243D1CECB}" src="https://github.com/user-attachments/assets/d96c1292-f895-4580-84f6-f7f5d6b98f08" />

Подключил приложение:

<img width="299" height="184" alt="{9A6AD21F-B09E-42B0-8340-2C49837B052C}" src="https://github.com/user-attachments/assets/811824d2-b3e6-447b-9116-2c5e7f339ae2" />

Написал модель `restaurant/models.py`:

<img width="939" height="721" alt="{6133C2B5-6202-49B4-B984-386F7F3F76D7}" src="https://github.com/user-attachments/assets/eb7b7b3f-ff61-40e4-b073-999bb1634126" />

Написал админку `restaurant/admin.py`:

<img width="609" height="398" alt="{FA99195B-E05D-4452-9463-5C89BF684517}" src="https://github.com/user-attachments/assets/477e8fbb-7a31-497b-a947-bdd11d4876a1" />

Применил миграции, создал суперпользователя и запустил сервер:
```
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Создал 2 категории меню:

<img width="1039" height="411" alt="{B4588828-CAD1-4BDB-AA65-CD2554D9C9EA}" src="https://github.com/user-attachments/assets/1b13e560-47b5-40fb-b19f-12f849ce121d" />

Написал блюда:

<img width="1003" height="722" alt="{C76E9660-F84A-42A7-AD4A-6EF90E102962}" src="https://github.com/user-attachments/assets/464c66cb-eb61-4b69-8987-7701f114ee8c" />

Проверил корректность отображения категорий:

<img width="1360" height="368" alt="{C61D68E3-0625-4184-AD6B-86AA5F599B5D}" src="https://github.com/user-attachments/assets/502dff13-6b01-4874-8576-f2450190902b" />

## Контрольные вопросы:

