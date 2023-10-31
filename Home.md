# Что такое SimpleDraw?
**SimpleDraw** - библиотека для работы с графикой, предназначенная для упрощения этой работы. Основана на [SFD](https://github.com/etar125/SFD).  
На самом деле я просто захотел переписать либу и упростить себе разработку игрового движка.
# Начало работы с SimpleDraw
## Установка
Для начала [скачайте библиотеку](https://github.com/etar125/SimpleDraw/releases).  
Создайте проект Windows Forms:  
![image](https://github.com/etar125/SimpleDraw/assets/116297277/6d6db8a8-6acc-491d-ad36-02768c595bb2)
![image](https://github.com/etar125/SimpleDraw/assets/116297277/d35e818c-4493-47b0-8c9c-207ee8692b8c)  
Добавьте ссылку на библиотеку:  
![image](https://github.com/etar125/SimpleDraw/assets/116297277/e7753bf9-6ce2-4706-b5b4-04f2724077a1)
![YQCzWFD9vM](https://github.com/etar125/SimpleDraw/assets/116297277/d670c937-c518-4366-80eb-0d538cbd1b69)  
Присоедините её:
```cs
using SimpleDraw.Drawing;
using SimpleDraw.Objects.Default;
```
## Первый рисунок
Создайте событие загрузки формы, нажав два раза по ней, и напишите такой код:
```cs
SimpleDrawing main = new SimpleDrawing(); // Создаём экземпляр класса
main.queue.Add(new Line(Pens.Red, new PointF(2f, 66f), new PointF(66f, 66f))); // Добавляем фигуры в очередь на отриску
main.queue.Add(new Line(Pens.Red, new PointF(34f, 66f), new PointF(34f, 2f)));
main.queue.Add(new Box(new Point(1, 1), new Size(66, 67), Pens.Black, Brushes.Black, false));
main.queue.Add(new Ellipse(new Point(4, 4), new Size(16, 16), Pens.Pink, Brushes.Pink, true));
main.CreateBuffer(this); // Отрисовываем в буфер
main.Request(this); // Отрисовываем буфер
```
Если вы сделали всё правильно, у вас должно получиться так:  
![image](https://github.com/etar125/SimpleDraw/assets/116297277/65a1d976-a316-4b63-b04b-279ba8d79123)
## Работа с изображениями
Для начала найдите изображение, которое хотите нарисовать:  
![back](https://github.com/etar125/SimpleDraw/assets/116297277/1abab9f4-af32-4586-a37c-7c396523beda)  
Подключите библиотеку *SimpleDraw.Objects.Visual* и напишите такой код:
```cs
SimpleDrawing main = new SimpleDrawing(); // Создаём экземпляр класса
main.queue.Add(new Picture(new Point(0, 0), Image.FromFile("C:\\img.jpg"))); // Добавляем изображение в очередь
main.CreateBuffer(this); // Отрисовываем в буфер
main.Request(this); // Отрисовываем буфер
```
Запускаем!  
![image](https://github.com/etar125/SimpleDraw/assets/116297277/3b560aee-7610-4382-9cb4-17729679c166)  
Изображение отрисовалось, однако оно какое-то мелкое... Решение есть!  
Вместо Picture, можно использовать PixelPicture и указать желаемый размер:
```cs
main.queue.Add(new PixelPicture(new Point(0, 0), Image.FromFile("C:\\img.jpg"), new Size(128, 128))); // Добавляем изображение в очередь
```
Проверяем...  
![image](https://github.com/etar125/SimpleDraw/assets/116297277/2808c908-ed52-4910-a2f1-1c32a8c41538)  
Вот теперь другое дело!

На этом всё. Теперь вы умеете пользоваться SimpleDrawing.

*Написано для версии 0.05*
