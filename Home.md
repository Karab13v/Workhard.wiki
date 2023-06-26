index.html:

```
&lt;!DOCTYPE html&gt;
&lt;html&gt;
&lt;head&gt;
 &lt;meta charset="UTF-8"&gt;
 &lt;title&gt;Календарь&lt;/title&gt;
 &lt;link rel="stylesheet" href="style.css"&gt;
 &lt;script src="https://code.jquery.com/jquery-3.5.1.min.js"&gt;&lt;/script&gt;
 &lt;script src="script.js"&gt;&lt;/script&gt;
&lt;/head&gt;
&lt;body&gt;
 &lt;h1&gt;Календарь&lt;/h1&gt;
 &lt;div id="calendar"&gt;&lt;/div&gt;
 &lt;div id="eventModal"&gt;
  &lt;h2 id="eventTitle"&gt;&lt;/h2&gt;
  &lt;p&gt;Ссылка на соц сети: &lt;a id="eventLink" target="_blank"&gt;&lt;/a&gt;&lt;/p&gt;
  &lt;p&gt;Заметки: &lt;span id="eventNotes"&gt;&lt;/span&gt;&lt;/p&gt;
  &lt;p&gt;Стоимость: &lt;span id="eventCost"&gt;&lt;/span&gt;&lt;/p&gt;
 &lt;/div&gt;
&lt;/body&gt;
&lt;/html&gt;
```

style.css:

```
#calendar {
 display: flex;
 flex-wrap: wrap;
}

.calendar-day {
 width: calc(100% / 7);
 height: 100px;
 border: 1px solid #ccc;
 position: relative;
}

.calendar-date {
 position: absolute;
 top: 5px;
 left: 5px;
 font-weight: bold;
}

.event-dot {
 width: 10px;
 height: 10px;
 border-radius: 50%;
 background-color: red;
 position: absolute;
 bottom: 5px;
 right: 5px;
}

#eventModal {
 display: none;
 position: fixed;
 top: 0;
 left: 0;
 width: 100%;
 height: 100%;
 background-color: rgba(0, 0, 0, 0.5);
}

#eventModal h2 {
 color: #fff;
 margin-top: 100px;
 text-align: center;
 font-size: 2em;
}

#eventModal p {
 color: #fff;
 text-align: center;
 font-size: 1.5em;
 margin: 30px auto;
 max-width: 80%;
}

#eventModal a {
 color: #fff;
 text-decoration: underline;
}

#eventModal span {
 font-weight: bold;
}
```

script.js:

```
$(document).ready(function() {
 // Создание календаря
 var date = new Date();
 var year = date.getFullYear();
 var month = date.getMonth();
 var day = date.getDate();
 var daysInMonth = new Date(year, month + 1, 0).getDate();

 var calendar = $('#calendar');

 for (var i = 1; i &lt;= daysInMonth; i++) {
  var dateObj = new Date(year, month, i);
  var dayOfWeek = dateObj.getDay();

  var dayDiv = $('&lt;div class="calendar-day"&gt;&lt;div class="calendar-date"&gt;' + i + '&lt;/div&gt;&lt;/div&gt;');

  if (i === day &amp;&amp; month === new Date().getMonth()) {
   dayDiv.addClass('today');
  }

  if (dayOfWeek === 0 || dayOfWeek === 6) {
   dayDiv.addClass('weekend');
  }

  dayDiv.click(function() {
   // Показ окна с параметрами события
   var title = prompt('Введите название события:');
   var link = prompt('Введите ссылку на соц сеть:');
   var notes = prompt('Введите заметки:');
   var cost = prompt('Введите стоимость:');

   if (title !== null) {
    $('#eventTitle').text(title);
    $('#eventLink').text(link).attr('href', link);
    $('#eventNotes').text(notes);
    $('#eventCost').text(cost);
    $('#eventModal').fadeIn();
   }
  });

  calendar.append(dayDiv);
 }

 // Закрытие окна с параметрами события
 $('#eventModal').click(function() {
  $('#eventModal').fadeOut();
 });
});
```