# Первоначальная настройка Git.
Добавляем пользователя

<img width="412" height="81" alt="image" src="https://github.com/user-attachments/assets/22093940-5b17-40a4-ae7f-167af14330c1" />


# Инициализация Git-репозитория

Создаем папку и переходим в нее

<img width="235" height="75" alt="image" src="https://github.com/user-attachments/assets/d9d84032-0ceb-4124-b041-6ddd6418da59" />



Создаем репозиторий с название PR2 на github

<img width="1292" height="441" alt="image" src="https://github.com/user-attachments/assets/9766882d-40d6-435e-9f57-900bc8c5e643" />


Инициализируем локальный репозиторий и подключи к GitHub

```bash
git init
git remote add origin https://github.com/Yaroslavka102741703/PR2.git
```

<img width="425" height="90" alt="image" src="https://github.com/user-attachments/assets/c8ab73fb-3992-4652-a008-c27652de2ea2" />



# Создадим начальный коммит в ветку master:


```bash
echo "# PR2" > README.md
git add README.md
git commit -m "Initial commit"
git push -u origin master
```

<img width="524" height="401" alt="image" src="https://github.com/user-attachments/assets/ff3aa156-4108-4099-947f-be4feb274a22" />



# Создаем ветку feature/TASK-123 от master

```bash
git checkout -b feature/TASK-123
```

Создай файл с ФИО и группой 

```bash
echo "Имя: Ширинкин Тимофей" > info.txt
echo "Группа: ПИ-430Б" >> info.txt
```

# Делаем коммит

git add info.txt
git commit -m "Add student info"


# Еще 2 коммита


```bash
echo "Дополнительная строка 1" >> info.txt
git add info.txt
git commit -m "Update info: add line 1"

echo "Дополнительная строка 2" >> info.txt
git add info.txt
git commit -m "Update info: add line 2"
```



<img width="560" height="970" alt="image" src="https://github.com/user-attachments/assets/c5c82611-c2a0-453a-9cc9-b2443b75532d" />



# Создаем ветку bugfix/TASK-3321 от master

```bash
git checkout master
git checkout -b bugfix/TASK-3321
```


Теперь изменяем тот же файл info.txt, но в другие строки

```bash
echo "Группа: ПИ-430" > info.txt
echo "Имя: Ширинкин Тимофей" >> info.txt
echo "Email: aldy.meow@yandex.ru" >> info.txt
```


<img width="360" height="126" alt="image" src="https://github.com/user-attachments/assets/2f7c813e-f565-4b65-ac99-9a466150dd84" />



---

Коммитим

``bash
git add info.txt
git commit -m "Add email to student info"
```

И еще 2 коммита

```bash
echo "Телефон: +123456789" >> info.txt
git add info.txt
git commit -m "Add phone number"

echo "GitHub: @aldymeow" >> info.txt
git add info.txt
git commit -m "Add GitHub handle"
```

Вносим временные изменения


```bash
echo "ВРЕМЕННЫЕ ИЗМЕНЕНИЯ" >> info.txt
git stash
```

<img width="572" height="122" alt="image" src="https://github.com/user-attachments/assets/a3f629c9-7e87-4648-98c5-9e8538d30f96" />



Переключаемся на feature/TASK-123, смотрим файлы:

<img width="400" height="144" alt="image" src="https://github.com/user-attachments/assets/4b1f6132-9c9b-4e9f-a8f1-8291bf366e09" />




Возвращаемся обратно в bugfix/TASK-3321 и восстановливаем изменения:

```bash
git checkout bugfix/TASK-3321
git stash pop
```

Убеждаемся, что строка "ВРЕМЕННЫЕ ИЗМЕНЕНИЯ" вернулась:

```bash
cat info.txt
```

<img width="557" height="283" alt="image" src="https://github.com/user-attachments/assets/63955c5e-c93e-44be-9440-5e5e23773541" />



Теперь можно закоммитить эти изменения

```bash
git add info.txt
git commit -m "Add temporary note (restored from stash)"
```


# Пушим ветки

```bash
git push -u origin feature/TASK-123
git push -u origin bugfix/TASK-3321
```

<img width="555" height="366" alt="image" src="https://github.com/user-attachments/assets/7c249a2d-ece4-4759-8db6-cd1ac3d06e82" />



# Сливаем в мастер

```bash
git checkout master
git merge feature/TASK-123
```

<img width="511" height="227" alt="image" src="https://github.com/user-attachments/assets/80bd0c32-a621-41b6-98b7-32bbebeaca23" />

```bash
git merge bugfix/TASK-3321
```

<img width="641" height="110" alt="image" src="https://github.com/user-attachments/assets/c29aa4c9-5b13-41ad-a4c3-1c3789713849" />


Решаем конфликт

```bash
nano info.txt
```


<img width="224" height="135" alt="image" src="https://github.com/user-attachments/assets/fae6502d-de48-4329-8d0f-aa5f69d72690" />



В ручную удаляем конфликтующие строки

<img width="216" height="117" alt="image" src="https://github.com/user-attachments/assets/01e1d125-0e5e-4fad-84ba-88697d859059" />



```bash
git add info.txt
git commit -m "Merge bugfix/TASK-3321 into main with conflict resolution"
git push origin main
```







