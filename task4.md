# Практическая работа №4:

---

# 1. Задания для закрепления темы «Разметка экрана (XML)»

## Задание 1. Изменение ориентации LinearLayout

**Задание:** Измените `android:orientation` с `vertical` на `horizontal`.

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="horizontal"
    android:padding="24dp">
    <Button
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Кнопка 1" />
    <Button
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Кнопка 2" />
</LinearLayout>
```

---

## Задание 2. Добавление поля ввода возраста

**Задание:** Добавьте второе поле `EditText` для возраста с `android:inputType="number"`.

```xml
<EditText
    android:id="@+id/editTextAge"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:hint="Введите возраст"
    android:inputType="number"
    android:layout_marginTop="16dp" />
```

---

## Задание 3. Изменение цвета заголовка

**Задание:** Сделайте текст заголовка синим.

```xml
<TextView
    android:id="@+id/textViewTitle"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Добро пожаловать!"
    android:textSize="24sp"
    android:textStyle="bold"
    android:textColor="#1976D2" />
```

---

## Задание 4. Отступ между элементами

**Задание:** Добавьте верхний отступ `20dp`.

```xml
android:layout_marginTop="20dp"
```

```xml
<Button
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:text="Продолжить"
    android:layout_marginTop="20dp" />
```

---

## Задание 5. Кнопка «Очистить всё»

**Задание:** Добавьте кнопку «Очистить всё» с красным текстом.

```xml
<Button
    android:id="@+id/buttonClear"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:text="Очистить всё"
    android:textColor="#F44336"
    android:layout_marginTop="16dp" />
```

---

# 2. Задания для закрепления темы «Связываем XML с Java»

## Задание 6. Toast после успешного вывода

**Задание:** Добавьте всплывающее сообщение после успешного вывода приветствия.

```java
String greeting = "Привет, " + enteredName + "!";
textViewResult.setText(greeting);
Toast.makeText(
        MainActivity.this,
        "Приветствие успешно создано!",
        Toast.LENGTH_SHORT
).show();
```

---

## Задание 7. Проверка длины имени

**Задание:** Если имя содержит меньше двух символов, вывести ошибку.

```java
String enteredName = editTextName.getText().toString().trim();
if (enteredName.isEmpty()) {
    Toast.makeText(this, "Введите имя!", Toast.LENGTH_SHORT).show();
} else if (enteredName.length() < 2) {
    Toast.makeText(this, "Слишком короткое имя", Toast.LENGTH_SHORT).show();
} else {
    textViewResult.setText("Привет, " + enteredName + "!");
}
```

---

## Задание 8. Изменение текста заголовка

**Задание:** Создайте кнопку, которая меняет текст заголовка.

```java
Button buttonChangeTitle = findViewById(R.id.buttonChangeTitle);
buttonChangeTitle.setOnClickListener(v -> {
    textViewTitle.setText("Текст успешно изменен!");
});
```

---

## Задание 9. Скрытие результата

**Задание:** Скрывайте `TextView` с результатом через `View.GONE`.

```java
Button buttonHide = findViewById(R.id.buttonHide);
buttonHide.setOnClickListener(v -> {
    textViewResult.setVisibility(View.GONE);
});
```

---

## Задание 10. Счетчик нажатий

**Задание:** При каждом нажатии увеличивайте число в `TextView`.

```java
private int counter = 0;
```

В `onCreate()`:

```java
TextView textViewCounter = findViewById(R.id.textViewCounter);
Button buttonCounter = findViewById(R.id.buttonCounter);
buttonCounter.setOnClickListener(v -> {
    counter++;
    textViewCounter.setText(String.valueOf(counter));
});
```

---

# 3. Задания для закрепления темы «Ресурсы»

## Задание 11. Перенос строк в strings.xml

**Задание:** Вынесите текстовые надписи из XML в `strings.xml`.

`res/values/strings.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <string name="app_name">My First App</string>
    <string name="title_welcome">Добро пожаловать!</string>
    <string name="hint_name">Введите имя</string>
    <string name="button_greet">Поздороваться</string>
    <string name="result_empty">Здесь появится ответ</string>
</resources>
```

```xml
<TextView
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="@string/title_welcome" />
<Button
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:text="@string/button_greet" />
```

---

## Задание 12. Создание цветов

**Задание:** Создайте три цвета `brand_blue`, `brand_green`, `brand_gray`.

`res/values/colors.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <color name="brand_blue">#1976D2</color>
    <color name="brand_green">#388E3C</color>
    <color name="brand_gray">#757575</color>
</resources>
```

```xml
<Button
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:text="Продолжить"
    android:textColor="@color/brand_blue" />
```

---

## Задание 13. Векторная иконка

**Задание:** Добавьте векторную иконку через `Vector Asset` и выведите её в `ImageView`.

```xml
<ImageView
    android:id="@+id/imageViewIcon"
    android:layout_width="80dp"
    android:layout_height="80dp"
    android:src="@drawable/ic_android"
    android:contentDescription="Иконка приложения" />
```

---

## Задание 14. Строка с параметром

**Задание:** Создайте строку `welcome_user` с параметром `%1$s`.

`strings.xml`:

```xml
<string name="welcome_user">Привет, %1$s!</string>
```

Java:

```java
String name = "Александр";
String message = getString(
        R.string.welcome_user,
        name
);
textViewResult.setText(message);
```

---

## Задание 15. Английская локализация

**Задание:** Создайте английский вариант `strings.xml`.

`res/values-en/strings.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <string name="app_name">My First App</string>
    <string name="title_welcome">Welcome!</string>
    <string name="hint_name">Enter your name</string>
    <string name="button_greet">Say hello</string>
    <string name="result_empty">The answer will appear here</string>
</resources>
```

---

# 4. Задания для закрепления темы «Второй экран и Intent»

## Задание 16. Третий экран AboutActivity

**Задание:** Создайте `AboutActivity` с информацией об авторе и кнопкой выхода.

`AboutActivity.java`:

```java
package com.example.myfirstapp;
import android.os.Bundle;
import android.widget.Button;
import androidx.appcompat.app.AppCompatActivity;
public class AboutActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_about);
        Button buttonClose = findViewById(R.id.buttonClose);
        buttonClose.setOnClickListener(v -> finish());
    }
}
```

`activity_about.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center"
    android:padding="24dp">
    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Автор приложения: Студент"
        android:textSize="20sp"
        android:layout_marginBottom="20dp" />
    <Button
        android:id="@+id/buttonClose"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Закрыть" />
</LinearLayout>
```

---

## Задание 17. Передача boolean

**Задание:** Передайте на третий экран логическое значение.

Отправка:

```java
Intent intent = new Intent(SecondActivity.this, AboutActivity.class);
intent.putExtra("EXTRA_ACCEPTED", true);
startActivity(intent);
```

Получение:

```java
boolean accepted = getIntent().getBooleanExtra(
        "EXTRA_ACCEPTED",
        false
);
```

---

## Задание 18. Проверка null

**Задание:** Если переданная строка равна `null`, вывести «Гость».

```java
String userName = getIntent().getStringExtra("EXTRA_USERNAME");
if (userName == null || userName.isEmpty()) {
    textViewReceived.setText("Гость");
} else {
    textViewReceived.setText(userName);
}
```

---

## Задание 19. Передача double

**Задание:** Передайте дробное число, например баланс.

Отправка:

```java
Intent intent = new Intent(MainActivity.this, SecondActivity.class);
double balance = 1250.75;
intent.putExtra("EXTRA_BALANCE", balance);
startActivity(intent);
```

Получение:

```java
double balance = getIntent().getDoubleExtra(
        "EXTRA_BALANCE",
        0.0
);
textViewResult.setText("Баланс: " + balance + " руб.");
```

---

## Задание 20. Открытие веб-браузера

**Задание:** Создайте кнопку, открывающую системный браузер.

```java
Button buttonBrowser = findViewById(R.id.buttonBrowser);
buttonBrowser.setOnClickListener(v -> {
    Intent intent = new Intent(
            Intent.ACTION_VIEW,
            Uri.parse("https://google.com")
    );
    startActivity(intent);
});
```

Необходимые импорты:

```java
import android.content.Intent;
import android.net.Uri;
```

---

# 5. Практические задания

## Уровень 1. Простые одноэкранные утилиты

### Задание 21. Светофор

**Задание:** Создайте экран с тремя кнопками. Каждая кнопка меняет цвет фона.

`activity_main.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/rootLayout"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center"
    android:padding="24dp">
    <Button
        android:id="@+id/buttonRed"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Красный" />
    <Button
        android:id="@+id/buttonYellow"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Желтый" />
    <Button
        android:id="@+id/buttonGreen"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Зеленый" />
</LinearLayout>
```

`MainActivity.java`:

```java
package com.example.trafficlight;
import android.graphics.Color;
import android.os.Bundle;
import android.widget.Button;
import android.widget.LinearLayout;
import androidx.appcompat.app.AppCompatActivity;
public class MainActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        LinearLayout rootLayout = findViewById(R.id.rootLayout);
        Button buttonRed = findViewById(R.id.buttonRed);
        Button buttonYellow = findViewById(R.id.buttonYellow);
        Button buttonGreen = findViewById(R.id.buttonGreen);
        buttonRed.setOnClickListener(v ->
                rootLayout.setBackgroundColor(Color.RED));
        buttonYellow.setOnClickListener(v ->
                rootLayout.setBackgroundColor(Color.YELLOW));
        buttonGreen.setOnClickListener(v ->
                rootLayout.setBackgroundColor(Color.GREEN));
    }
}
```

---

### Задание 22. Генератор случайных чисел

**Задание:** Кнопка должна выводить случайное число от 1 до 6.

`activity_main.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center"
    android:padding="24dp">
    <TextView
        android:id="@+id/textViewDice"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="?"
        android:textSize="72sp"
        android:textStyle="bold"
        android:layout_marginBottom="32dp" />
    <Button
        android:id="@+id/buttonRoll"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Бросить кубик" />
</LinearLayout>
```

`MainActivity.java`:

```java
package com.example.diceroller;
import android.os.Bundle;
import android.widget.Button;
import android.widget.TextView;
import androidx.appcompat.app.AppCompatActivity;
import java.util.Random;
public class MainActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        TextView textViewDice = findViewById(R.id.textViewDice);
        Button buttonRoll = findViewById(R.id.buttonRoll);
        Random random = new Random();
        buttonRoll.setOnClickListener(v -> {
            int number = random.nextInt(6) + 1;
            textViewDice.setText(String.valueOf(number));
        });
    }
}
```

---

### Задание 23. Мини-тест

**Задание:** Пользователь вводит ответ, после чего приложение сообщает «Верно!» или «Ошибка!».

`activity_main.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center"
    android:padding="24dp">
    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Столица России?"
        android:textSize="22sp"
        android:layout_marginBottom="20dp" />
    <EditText
        android:id="@+id/editTextAnswer"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Введите ответ" />
    <Button
        android:id="@+id/buttonCheck"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Проверить"
        android:layout_marginTop="16dp" />
    <TextView
        android:id="@+id/textViewResult"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:textSize="20sp"
        android:layout_marginTop="20dp" />
</LinearLayout>
```

`MainActivity.java`:

```java
package com.example.quiz;
import android.graphics.Color;
import android.os.Bundle;
import android.widget.Button;
import android.widget.EditText;
import android.widget.TextView;
import androidx.appcompat.app.AppCompatActivity;
public class MainActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        EditText editTextAnswer = findViewById(R.id.editTextAnswer);
        Button buttonCheck = findViewById(R.id.buttonCheck);
        TextView textViewResult = findViewById(R.id.textViewResult);
        buttonCheck.setOnClickListener(v -> {
            String answer = editTextAnswer.getText()
                    .toString()
                    .trim();
            if (answer.equalsIgnoreCase("Москва")) {
                textViewResult.setText("Верно!");
                textViewResult.setTextColor(Color.GREEN);
            } else {
                textViewResult.setText("Ошибка!");
                textViewResult.setTextColor(Color.RED);
            }
        });
    }
}
```

---

### Задание 24. Переключатель видимости

**Задание:** Кнопка должна показывать и скрывать секретный текст.

`activity_main.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center"
    android:padding="24dp">
    <TextView
        android:id="@+id/textViewSecret"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Секретный текст"
        android:textSize="22sp"
        android:visibility="gone" />
    <Button
        android:id="@+id/buttonToggle"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Показать секрет"
        android:layout_marginTop="20dp" />
</LinearLayout>
```

`MainActivity.java`:

```java
package com.example.toggle;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.TextView;
import androidx.appcompat.app.AppCompatActivity;
public class MainActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        TextView textViewSecret = findViewById(R.id.textViewSecret);
        Button buttonToggle = findViewById(R.id.buttonToggle);
        buttonToggle.setOnClickListener(v -> {
            if (textViewSecret.getVisibility() == View.VISIBLE) {
                textViewSecret.setVisibility(View.GONE);
                buttonToggle.setText("Показать секрет");
            } else {
                textViewSecret.setVisibility(View.VISIBLE);
                buttonToggle.setText("Скрыть секрет");
            }
        });
    }
}
```

---

### Задание 25. Инвертор текста

**Задание:** Вывести введенное слово задом наперед.

```java
String text = editText.getText().toString();
String reversed = new StringBuilder(text)
        .reverse()
        .toString();
textViewResult.setText(reversed);
```

Полный обработчик кнопки:

```java
buttonReverse.setOnClickListener(v -> {
    String text = editText.getText().toString().trim();
    if (text.isEmpty()) {
        textViewResult.setText("Введите текст");
        return;
    }
    String reversed = new StringBuilder(text)
            .reverse()
            .toString();
    textViewResult.setText(reversed);
});
```

---

### Задание 26. Калькулятор возраста питомца

**Задание:** Перевести человеческий возраст собаки в условные «собачьи годы» умножением на 7.

```java
buttonCalculate.setOnClickListener(v -> {
    String value = editTextAge.getText().toString().trim();
    if (value.isEmpty()) {
        textViewResult.setText("Введите возраст");
        return;
    }
    try {
        int age = Integer.parseInt(value);
        int dogAge = age * 7;
        textViewResult.setText(
                "Возраст питомца: " + dogAge + " лет"
        );
    } catch (NumberFormatException e) {
        textViewResult.setText("Введите целое число");
    }
});
```

---

### Задание 27. Счетчик символов

**Задание:** Отобразить количество введенных символов.

```java
EditText editText = findViewById(R.id.editText);
TextView textViewCount = findViewById(R.id.textViewCount);
editText.addTextChangedListener(new android.text.TextWatcher() {
    @Override
    public void beforeTextChanged(
            CharSequence s,
            int start,
            int count,
            int after) {
    }
    @Override
    public void onTextChanged(
            CharSequence s,
            int start,
            int before,
            int count) {
        textViewCount.setText(
                "Количество символов: " + s.length()
        );
    }
    @Override
    public void afterTextChanged(
            android.text.Editable s) {
    }
});
```

---

### Задание 28. Симулятор фонарика

**Задание:** Сделайте кнопку, переключающую экран между черным и белым.

```java
LinearLayout rootLayout = findViewById(R.id.rootLayout);
Button buttonFlashlight = findViewById(R.id.buttonFlashlight);
boolean isWhite = false;
buttonFlashlight.setOnClickListener(v -> {
    if (isWhite) {
        rootLayout.setBackgroundColor(Color.BLACK);
        isWhite = false;
    } else {
        rootLayout.setBackgroundColor(Color.WHITE);
        isWhite = true;
    }
});
```

---

### Задание 29. Конвертер сантиметров в дюймы

**Задание:** Использовать формулу `дюймы = см / 2.54`.

```java
buttonConvert.setOnClickListener(v -> {
    String value = editTextCm.getText().toString().trim();
    if (value.isEmpty()) {
        textViewResult.setText("Введите сантиметры");
        return;
    }
    try {
        double cm = Double.parseDouble(value);
        double inches = cm / 2.54;
        textViewResult.setText(
                String.format(
                        java.util.Locale.getDefault(),
                        "%.2f см = %.2f дюйма",
                        cm,
                        inches
                )
        );
    } catch (NumberFormatException e) {
        textViewResult.setText("Ошибка ввода");
    }
});
```

---

### Задание 30. Определитель четности

**Задание:** Определить, является ли целое число четным или нечетным.

```java
buttonCheck.setOnClickListener(v -> {
    String value = editTextNumber.getText().toString().trim();
    if (value.isEmpty()) {
        textViewResult.setText("Введите число");
        return;
    }
    try {
        int number = Integer.parseInt(value);
        if (number % 2 == 0) {
            textViewResult.setText("Число четное");
        } else {
            textViewResult.setText("Число нечетное");
        }
    } catch (NumberFormatException e) {
        textViewResult.setText("Введите целое число");
    }
});
```

---

# 6. Практические задания — уровень 2

## Задание 31. Индекс массы тела

**Задание:** Ввести вес и рост, рассчитать ИМТ и вывести текстовый вердикт.

```java
buttonCalculate.setOnClickListener(v -> {
    String weightText = editTextWeight.getText().toString().trim();
    String heightText = editTextHeight.getText().toString().trim();
    if (weightText.isEmpty() || heightText.isEmpty()) {
        textViewResult.setText("Заполните оба поля");
        return;
    }
    try {
        double weight = Double.parseDouble(weightText);
        double heightCm = Double.parseDouble(heightText);
        if (weight <= 0 || heightCm <= 0) {
            textViewResult.setText("Введите положительные значения");
            return;
        }
        double heightM = heightCm / 100.0;
        double bmi = weight / (heightM * heightM);
        String verdict;
        if (bmi < 18.5) {
            verdict = "Дефицит";
        } else if (bmi < 25) {
            verdict = "Норма";
        } else {
            verdict = "Избыток";
        }
        textViewResult.setText(
                String.format(
                        java.util.Locale.getDefault(),
                        "ИМТ: %.2f\n%s",
                        bmi,
                        verdict
                )
        );
    } catch (NumberFormatException e) {
        textViewResult.setText("Ошибка ввода");
    }
});
```

---

## Задание 32. Калькулятор расхода топлива

**Задание:** Ввести расстояние и количество литров, вычислить расход на 100 км.

```java
buttonCalculate.setOnClickListener(v -> {
    String distanceText = editTextDistance.getText().toString().trim();
    String fuelText = editTextFuel.getText().toString().trim();
    if (distanceText.isEmpty() || fuelText.isEmpty()) {
        textViewResult.setText("Заполните оба поля");
        return;
    }
    try {
        double distance = Double.parseDouble(distanceText);
        double fuel = Double.parseDouble(fuelText);
        if (distance <= 0 || fuel < 0) {
            textViewResult.setText("Введите корректные значения");
            return;
        }
        double consumption = fuel / distance * 100;
        textViewResult.setText(
                String.format(
                        java.util.Locale.getDefault(),
                        "Расход: %.2f л/100 км",
                        consumption
                )
        );
    } catch (NumberFormatException e) {
        textViewResult.setText("Ошибка ввода");
    }
});
```

---

## Задание 33. Конвертер температур

**Задание:** Перевести температуру из Цельсия в Фаренгейты и Кельвины.

```java
buttonFahrenheit.setOnClickListener(v -> {
    String value = editTextCelsius.getText().toString().trim();
    if (value.isEmpty()) {
        textViewResult.setText("Введите температуру");
        return;
    }
    try {
        double celsius = Double.parseDouble(value);
        double fahrenheit = celsius * 1.8 + 32;
        textViewResult.setText(
                String.format(
                        java.util.Locale.getDefault(),
                        "%.2f °C = %.2f °F",
                        celsius,
                        fahrenheit
                )
        );
    } catch (NumberFormatException e) {
        textViewResult.setText("Ошибка ввода");
    }
});
buttonKelvin.setOnClickListener(v -> {
    String value = editTextCelsius.getText().toString().trim();
    if (value.isEmpty()) {
        textViewResult.setText("Введите температуру");
        return;
    }
    try {
        double celsius = Double.parseDouble(value);
        double kelvin = celsius + 273.15;
        textViewResult.setText(
                String.format(
                        java.util.Locale.getDefault(),
                        "%.2f °C = %.2f K",
                        celsius,
                        kelvin
                )
        );
    } catch (NumberFormatException e) {
        textViewResult.setText("Ошибка ввода");
    }
});
```

---

## Задание 34. Простой калькулятор

**Задание:** Реализовать сложение, вычитание, умножение и деление с защитой от деления на ноль.

```java
private double getNumber(EditText field) {
    return Double.parseDouble(
            field.getText().toString().trim()
    );
}
```

Обработчики:

```java
buttonAdd.setOnClickListener(v -> calculate('+'));
buttonSubtract.setOnClickListener(v -> calculate('-'));
buttonMultiply.setOnClickListener(v -> calculate('*'));
buttonDivide.setOnClickListener(v -> calculate('/'));
```

Метод расчета:

```java
private void calculate(char operation) {
    String firstText = editTextFirst.getText().toString().trim();
    String secondText = editTextSecond.getText().toString().trim();
    if (firstText.isEmpty() || secondText.isEmpty()) {
        textViewResult.setText("Заполните оба поля");
        return;
    }
    try {
        double first = Double.parseDouble(firstText);
        double second = Double.parseDouble(secondText);
        double result;
        switch (operation) {
            case '+':
                result = first + second;
                break;
            case '-':
                result = first - second;
                break;
            case '*':
                result = first * second;
                break;
            case '/':
                if (second == 0) {
                    textViewResult.setText("На ноль делить нельзя");
                    return;
                }
                result = first / second;
                break;
            default:
                return;
        }
        textViewResult.setText(String.valueOf(result));
    } catch (NumberFormatException e) {
        textViewResult.setText("Ошибка ввода");
    }
}
```

---

## Задание 35. Таймер скидки магазина

**Задание:** Рассчитать сумму скидки и итоговую стоимость.

```java
buttonCalculate.setOnClickListener(v -> {
    String priceText = editTextPrice.getText().toString().trim();
    String percentText = editTextPercent.getText().toString().trim();
    if (priceText.isEmpty() || percentText.isEmpty()) {
        textViewResult.setText("Заполните оба поля");
        return;
    }
    try {
        double price = Double.parseDouble(priceText);
        double percent = Double.parseDouble(percentText);
        if (price < 0 || percent < 0 || percent > 100) {
            textViewResult.setText("Введите корректные значения");
            return;
        }
        double discount = price * percent / 100;
        double finalPrice = price - discount;
        textViewResult.setText(
                String.format(
                        java.util.Locale.getDefault(),
                        "Скидка: %.2f руб.\nИтоговая цена: %.2f руб.",
                        discount,
                        finalPrice
                )
        );
    } catch (NumberFormatException e) {
        textViewResult.setText("Ошибка ввода");
    }
});
```

---

## Задание 36. Конвертер валют

**Задание:** Перевести рубли в доллары и евро по фиксированному курсу.

```java
final double USD_RATE = 80.0;
final double EUR_RATE = 92.0;
buttonConvert.setOnClickListener(v -> {
    String value = editTextRubles.getText().toString().trim();
    if (value.isEmpty()) {
        textViewResult.setText("Введите сумму");
        return;
    }
    try {
        double rubles = Double.parseDouble(value);
        double dollars = rubles / USD_RATE;
        double euros = rubles / EUR_RATE;
        textViewResult.setText(
                String.format(
                        java.util.Locale.getDefault(),
                        "Доллары: %.2f\nЕвро: %.2f",
                        dollars,
                        euros
                )
        );
    } catch (NumberFormatException e) {
        textViewResult.setText("Ошибка ввода");
    }
});
```

---

## Задание 37. Генератор PIN-кода

**Задание:** Создать 4-значный или 6-значный PIN без одинаковых соседних цифр.

```java
buttonGenerate.setOnClickListener(v -> {
    int length = 6;
    java.util.Random random = new java.util.Random();
    StringBuilder pin = new StringBuilder();
    while (pin.length() < length) {
        int digit = random.nextInt(10);
        if (pin.length() == 0 ||
                pin.charAt(pin.length() - 1) !=
                        (char) ('0' + digit)) {
            pin.append(digit);
        }
    }
    textViewPin.setText(pin.toString());
});
```

---

## Задание 38. Тест на знание столиц

**Задание:** Показать страну и три варианта ответа, считать очки.

```java
private int score = 0;
buttonAnswer1.setOnClickListener(v -> checkAnswer("Москва"));
buttonAnswer2.setOnClickListener(v -> checkAnswer("Париж"));
buttonAnswer3.setOnClickListener(v -> checkAnswer("Берлин"));
private void checkAnswer(String answer) {
    if (answer.equals("Москва")) {
        score++;
        textViewResult.setText(
                "Верно! Очки: " + score
        );
    } else {
        textViewResult.setText(
                "Неверно. Очки: " + score
        );
    }
}
```

---

## Задание 39. Калькулятор времени в пути

**Задание:** Ввести расстояние и среднюю скорость, вывести время в часах и минутах.

```java
buttonCalculate.setOnClickListener(v -> {
    String distanceText = editTextDistance.getText().toString().trim();
    String speedText = editTextSpeed.getText().toString().trim();
    if (distanceText.isEmpty() || speedText.isEmpty()) {
        textViewResult.setText("Заполните оба поля");
        return;
    }
    try {
        double distance = Double.parseDouble(distanceText);
        double speed = Double.parseDouble(speedText);
        if (distance < 0 || speed <= 0) {
            textViewResult.setText("Введите корректные значения");
            return;
        }
        double hours = distance / speed;
        int totalMinutes = (int) Math.round(hours * 60);
        int resultHours = totalMinutes / 60;
        int resultMinutes = totalMinutes % 60;
        textViewResult.setText(
                "Время в пути: " +
                resultHours + " ч " +
                resultMinutes + " мин"
        );
    } catch (NumberFormatException e) {
        textViewResult.setText("Ошибка ввода");
    }
});
```

---

## Задание 40. Оценщик надежности пароля

**Задание:** Проверить пароль по длине.

```java
buttonCheck.setOnClickListener(v -> {
    String password = editTextPassword
            .getText()
            .toString();
    if (password.length() < 6) {
        textViewResult.setText("Слабый пароль");
    } else if (password.length() <= 10) {
        textViewResult.setText("Средний пароль");
    } else {
        textViewResult.setText("Надежный пароль");
    }
});
```

---

# 7. Практические задания — уровень 3

## Задание 41. Экран входа и личный кабинет

**Задание:** Использовать логин `admin` и пароль `1234`. После успешного входа открыть кабинет.

`MainActivity.java`:

```java
package com.example.login;
import android.content.Intent;
import android.os.Bundle;
import android.widget.Button;
import android.widget.EditText;
import android.widget.Toast;
import androidx.appcompat.app.AppCompatActivity;
public class MainActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        EditText editTextLogin = findViewById(R.id.editTextLogin);
        EditText editTextPassword = findViewById(R.id.editTextPassword);
        Button buttonLogin = findViewById(R.id.buttonLogin);
        buttonLogin.setOnClickListener(v -> {
            String login = editTextLogin.getText().toString().trim();
            String password = editTextPassword.getText().toString();
            if (login.equals("admin") && password.equals("1234")) {
                Intent intent = new Intent(
                        MainActivity.this,
                        CabinetActivity.class
                );
                intent.putExtra("EXTRA_LOGIN", login);
                startActivity(intent);
            } else {
                Toast.makeText(
                        this,
                        "Неверный логин или пароль",
                        Toast.LENGTH_SHORT
                ).show();
            }
        });
    }
}
```

`CabinetActivity.java`:

```java
package com.example.login;
import android.os.Bundle;
import android.widget.TextView;
import androidx.appcompat.app.AppCompatActivity;
public class CabinetActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_cabinet);
        TextView textViewUser = findViewById(R.id.textViewUser);
        String login = getIntent()
                .getStringExtra("EXTRA_LOGIN");
        textViewUser.setText("Добро пожаловать, " + login + "!");
    }
}
```

`AndroidManifest.xml`:

```xml
<activity
    android:name=".CabinetActivity"
    android:exported="false" />
```

---

## Задание 42. Оформление заказа пиццы

**Задание:** На первом экране выбрать размер пиццы и адрес, затем передать данные на экран чека.

`MainActivity.java`:

```java
package com.example.pizza;
import android.content.Intent;
import android.os.Bundle;
import android.widget.Button;
import android.widget.EditText;
import android.widget.RadioButton;
import android.widget.RadioGroup;
import android.widget.Toast;
import androidx.appcompat.app.AppCompatActivity;
public class MainActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        RadioGroup radioGroupSize = findViewById(R.id.radioGroupSize);
        EditText editTextAddress = findViewById(R.id.editTextAddress);
        Button buttonOrder = findViewById(R.id.buttonOrder);
        buttonOrder.setOnClickListener(v -> {
            int selectedId = radioGroupSize.getCheckedRadioButtonId();
            String address = editTextAddress
                    .getText()
                    .toString()
                    .trim();
            if (selectedId == -1 || address.isEmpty()) {
                Toast.makeText(
                        this,
                        "Заполните все поля",
                        Toast.LENGTH_SHORT
                ).show();
                return;
            }
            RadioButton selected =
                    findViewById(selectedId);
            String size = selected.getText().toString();
            int price;
            if (size.equals("Маленькая")) {
                price = 500;
            } else if (size.equals("Средняя")) {
                price = 700;
            } else {
                price = 900;
            }
            Intent intent = new Intent(
                    MainActivity.this,
                    ReceiptActivity.class
            );
            intent.putExtra("EXTRA_SIZE", size);
            intent.putExtra("EXTRA_ADDRESS", address);
            intent.putExtra("EXTRA_PRICE", price);
            startActivity(intent);
        });
    }
}
```

`ReceiptActivity.java`:

```java
package com.example.pizza;
import android.os.Bundle;
import android.widget.TextView;
import androidx.appcompat.app.AppCompatActivity;
public class ReceiptActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_receipt);
        TextView textViewReceipt =
                findViewById(R.id.textViewReceipt);
        String size = getIntent()
                .getStringExtra("EXTRA_SIZE");
        String address = getIntent()
                .getStringExtra("EXTRA_ADDRESS");
        int price = getIntent()
                .getIntExtra("EXTRA_PRICE", 0);
        textViewReceipt.setText(
                "Заказ пиццы\n\n" +
                "Размер: " + size + "\n" +
                "Адрес: " + address + "\n" +
                "Стоимость: " + price + " руб."
        );
    }
}
```

---

## Задание 43. Квиз из двух вопросов

**Задание:** Сделать два экрана с вопросами и вывести суммарный результат.

Первый экран:

```java
buttonNext.setOnClickListener(v -> {
    String answer = editTextAnswer
            .getText()
            .toString()
            .trim();
    int score = 0;
    if (answer.equalsIgnoreCase("Москва")) {
        score = 1;
    }
    Intent intent = new Intent(
            MainActivity.this,
            QuestionTwoActivity.class
    );
    intent.putExtra("EXTRA_SCORE", score);
    startActivity(intent);
});
```

Второй экран:

```java
buttonFinish.setOnClickListener(v -> {
    String answer = editTextAnswer
            .getText()
            .toString()
            .trim();
    int score = getIntent()
            .getIntExtra("EXTRA_SCORE", 0);
    if (answer.equalsIgnoreCase("4")) {
        score++;
    }
    textViewResult.setText(
            "Итоговый результат: " + score + " из 2"
    );
});
```

---

## Задание 44. Конструктор визитки мастера

**Задание:** Передать имя, профессию и телефон на второй экран и добавить кнопку `ACTION_DIAL`.

Первый экран:

```java
buttonCreate.setOnClickListener(v -> {
    String name = editTextName.getText().toString().trim();
    String profession =
            editTextProfession.getText().toString().trim();
    String phone = editTextPhone.getText().toString().trim();
    if (name.isEmpty() ||
            profession.isEmpty() ||
            phone.isEmpty()) {
        Toast.makeText(
                this,
                "Заполните все поля",
                Toast.LENGTH_SHORT
        ).show();
        return;
    }
    Intent intent = new Intent(
            MainActivity.this,
            CardActivity.class
    );
    intent.putExtra("EXTRA_NAME", name);
    intent.putExtra("EXTRA_PROFESSION", profession);
    intent.putExtra("EXTRA_PHONE", phone);
    startActivity(intent);
});
```

Второй экран:

```java
String name = getIntent().getStringExtra("EXTRA_NAME");
String profession =
        getIntent().getStringExtra("EXTRA_PROFESSION");
String phone =
        getIntent().getStringExtra("EXTRA_PHONE");
textViewName.setText(name);
textViewProfession.setText(profession);
textViewPhone.setText(phone);
buttonCall.setOnClickListener(v -> {
    Intent intent = new Intent(
            Intent.ACTION_DIAL,
            Uri.parse("tel:" + phone)
    );
    startActivity(intent);
});
```

Импорт:

```java
import android.content.Intent;
import android.net.Uri;
```

---

## Задание 45. Дневник заметок

**Задание:** Передать длинный текст заметки на второй экран для чтения.

Первый экран:

```java
buttonOpen.setOnClickListener(v -> {
    String note = editTextNote
            .getText()
            .toString()
            .trim();
    if (note.isEmpty()) {
        Toast.makeText(
                this,
                "Введите заметку",
                Toast.LENGTH_SHORT
        ).show();
        return;
    }
    Intent intent = new Intent(
            MainActivity.this,
            ReadingActivity.class
    );
    intent.putExtra("EXTRA_NOTE", note);
    startActivity(intent);
});
```

Второй экран:

```java
String note = getIntent()
        .getStringExtra("EXTRA_NOTE");
textViewNote.setText(note);
buttonEdit.setOnClickListener(v -> finish());
```

---

## Задание 46. Калькулятор автокредита

**Задание:** Рассчитать ежемесячный платеж и показать на втором экране график выплат.

Формула аннуитетного платежа:

```text
A = P * r * (1 + r)^n / ((1 + r)^n - 1)
```

Java:

```java
buttonCalculate.setOnClickListener(v -> {
    try {
        double principal = Double.parseDouble(
                editTextAmount.getText().toString()
        );
        double annualRate = Double.parseDouble(
                editTextRate.getText().toString()
        );
        int months = Integer.parseInt(
                editTextMonths.getText().toString()
        );
        if (principal <= 0 ||
                annualRate < 0 ||
                months <= 0) {
            textViewResult.setText(
                    "Введите корректные значения"
            );
            return;
        }
        double monthlyRate =
                annualRate / 100.0 / 12.0;
        double payment;
        if (monthlyRate == 0) {
            payment = principal / months;
        } else {
            double factor = Math.pow(
                    1 + monthlyRate,
                    months
            );
            payment =
                    principal *
                    monthlyRate *
                    factor /
                    (factor - 1);
        }
        Intent intent = new Intent(
                MainActivity.this,
                ScheduleActivity.class
        );
        intent.putExtra("EXTRA_PAYMENT", payment);
        intent.putExtra("EXTRA_MONTHS", months);
        startActivity(intent);
    } catch (NumberFormatException e) {
        textViewResult.setText("Ошибка ввода");
    }
});
```

Второй экран:

```java
double payment = getIntent()
        .getDoubleExtra("EXTRA_PAYMENT", 0);
int months = getIntent()
        .getIntExtra("EXTRA_MONTHS", 0);
StringBuilder schedule = new StringBuilder();
for (int month = 1; month <= months; month++) {
    schedule.append("Месяц ")
            .append(month)
            .append(": ")
            .append(String.format(
                    java.util.Locale.getDefault(),
                    "%.2f руб.",
                    payment
            ))
            .append("\n");
}
textViewSchedule.setText(schedule.toString());
```

---

## Задание 47. Электронный билет на поезд

**Задание:** Ввести станции и на втором экране сформировать карточку билета с текущей датой.

Первый экран:

```java
buttonCreateTicket.setOnClickListener(v -> {
    String from = editTextFrom.getText()
            .toString()
            .trim();
    String to = editTextTo.getText()
            .toString()
            .trim();
    if (from.isEmpty() || to.isEmpty()) {
        textViewResult.setText(
                "Заполните станции"
        );
        return;
    }
    Intent intent = new Intent(
            MainActivity.this,
            TicketActivity.class
    );
    intent.putExtra("EXTRA_FROM", from);
    intent.putExtra("EXTRA_TO", to);
    startActivity(intent);
});
```

Второй экран:

```java
java.text.SimpleDateFormat formatter =
        new java.text.SimpleDateFormat(
                "dd.MM.yyyy",
                java.util.Locale.getDefault()
        );
String date = formatter.format(
        new java.util.Date()
);
String from = getIntent()
        .getStringExtra("EXTRA_FROM");
String to = getIntent()
        .getStringExtra("EXTRA_TO");
textViewTicket.setText(
        "ЭЛЕКТРОННЫЙ БИЛЕТ\n\n" +
        "Откуда: " + from + "\n" +
        "Куда: " + to + "\n" +
        "Дата оформления: " + date
);
```

---

## Задание 48. Анкета спортивного трекера

**Задание:** Ввести целевое и фактическое количество шагов, на втором экране показать ProgressBar и процент выполнения.

Первый экран:

```java
buttonCalculate.setOnClickListener(v -> {
    try {
        int target = Integer.parseInt(
                editTextTarget.getText()
                        .toString()
                        .trim()
        );
        int steps = Integer.parseInt(
                editTextSteps.getText()
                        .toString()
                        .trim()
        );
        if (target <= 0 || steps < 0) {
            textViewResult.setText(
                    "Введите корректные значения"
            );
            return;
        }
        Intent intent = new Intent(
                MainActivity.this,
                ProgressActivity.class
        );
        intent.putExtra("EXTRA_TARGET", target);
        intent.putExtra("EXTRA_STEPS", steps);
        startActivity(intent);
    } catch (NumberFormatException e) {
        textViewResult.setText("Ошибка ввода");
    }
});
```

Второй экран:

```java
int target = getIntent()
        .getIntExtra("EXTRA_TARGET", 1);
int steps = getIntent()
        .getIntExtra("EXTRA_STEPS", 0);
int percent = (int)
        ((double) steps / target * 100);
percent = Math.min(percent, 100);
ProgressBar progressBar =
        findViewById(R.id.progressBar);
TextView textViewPercent =
        findViewById(R.id.textViewPercent);
progressBar.setMax(100);
progressBar.setProgress(percent);
textViewPercent.setText(
        "Выполнено: " + percent + "%"
);
```

---

## Задание 49. Мини-словарь терминов

**Задание:** Создать список из трех терминов. При нажатии открывать экран с описанием.

Первый экран:

```java
buttonJava.setOnClickListener(v ->
        openTerm("Java", "Язык программирования"));
buttonAndroid.setOnClickListener(v ->
        openTerm("Android", "Мобильная операционная система"));
buttonIntent.setOnClickListener(v ->
        openTerm("Intent", "Механизм передачи намерений между компонентами"));
```

Метод:

```java
private void openTerm(String title, String description) {
    Intent intent = new Intent(
            MainActivity.this,
            TermActivity.class
    );
    intent.putExtra("EXTRA_TITLE", title);
    intent.putExtra("EXTRA_DESCRIPTION", description);
    startActivity(intent);
}
```

Второй экран:

```java
String title = getIntent()
        .getStringExtra("EXTRA_TITLE");
String description = getIntent()
        .getStringExtra("EXTRA_DESCRIPTION");
textViewTitle.setText(title);
textViewDescription.setText(description);
```

---

## Задание 50. Итоговый проект «Портфолио студента»

**Задание:** Создать главный экран с фотографией и кнопками «Обо мне», «Мои навыки», «Контакты», открывающими отдельные экраны.

`activity_main.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center"
    android:padding="24dp">
    <ImageView
        android:id="@+id/imageViewPhoto"
        android:layout_width="120dp"
        android:layout_height="120dp"
        android:src="@drawable/ic_launcher_foreground"
        android:contentDescription="Фотография студента"
        android:layout_marginBottom="24dp" />
    <Button
        android:id="@+id/buttonAbout"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Обо мне" />
    <Button
        android:id="@+id/buttonSkills"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Мои навыки"
        android:layout_marginTop="12dp" />
    <Button
        android:id="@+id/buttonContacts"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Контакты"
        android:layout_marginTop="12dp" />
</LinearLayout>
```

`MainActivity.java`:

```java
package com.example.studentportfolio;
import android.content.Intent;
import android.os.Bundle;
import android.widget.Button;
import androidx.appcompat.app.AppCompatActivity;
public class MainActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        Button buttonAbout = findViewById(R.id.buttonAbout);
        Button buttonSkills = findViewById(R.id.buttonSkills);
        Button buttonContacts = findViewById(R.id.buttonContacts);
        buttonAbout.setOnClickListener(v -> {
            startActivity(new Intent(
                    MainActivity.this,
                    AboutActivity.class
            ));
        });
        buttonSkills.setOnClickListener(v -> {
            startActivity(new Intent(
                    MainActivity.this,
                    SkillsActivity.class
            ));
        });
        buttonContacts.setOnClickListener(v -> {
            startActivity(new Intent(
                    MainActivity.this,
                    ContactsActivity.class
            ));
        });
    }
}
```

`AboutActivity.java`:

```java
package com.example.studentportfolio;
import android.os.Bundle;
import androidx.appcompat.app.AppCompatActivity;
public class AboutActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_about);
    }
}
```

`SkillsActivity.java`:

```java
package com.example.studentportfolio;
import android.os.Bundle;
import androidx.appcompat.app.AppCompatActivity;
public class SkillsActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_skills);
    }
}
```

`ContactsActivity.java`:

```java
package com.example.studentportfolio;
import android.content.Intent;
import android.net.Uri;
import android.os.Bundle;
import android.widget.Button;
import androidx.appcompat.app.AppCompatActivity;
public class ContactsActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_contacts);
        Button buttonCall = findViewById(R.id.buttonCall);
        buttonCall.setOnClickListener(v -> {
            Intent intent = new Intent(
                    Intent.ACTION_DIAL,
                    Uri.parse("tel:+70000000000")
            );
            startActivity(intent);
        });
    }
}
```

`activity_about.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center"
    android:padding="24dp">
    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Обо мне"
        android:textSize="28sp"
        android:textStyle="bold" />
    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Студент направления разработки мобильных приложений."
        android:textSize="18sp"
        android:layout_marginTop="20dp" />
</LinearLayout>
```

`activity_skills.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center"
    android:padding="24dp">
    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Мои навыки"
        android:textSize="28sp"
        android:textStyle="bold" />
    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Java&#10;Android XML&#10;Работа с Intent&#10;Основы UI"
        android:textSize="18sp"
        android:layout_marginTop="20dp" />
</LinearLayout>
```

`activity_contacts.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center"
    android:padding="24dp">
    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Контакты"
        android:textSize="28sp"
        android:textStyle="bold" />
    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Телефон: +7 000 000-00-00"
        android:textSize="18sp"
        android:layout_marginTop="20dp" />
    <Button
        android:id="@+id/buttonCall"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Позвонить"
        android:layout_marginTop="20dp" />
</LinearLayout>
```

`AndroidManifest.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.studentportfolio">
    <application
        android:allowBackup="true"
        android:label="Портфолио студента"
        android:supportsRtl="true">
        <activity
            android:name=".ContactsActivity"
            android:exported="false" />
        <activity
            android:name=".SkillsActivity"
            android:exported="false" />
        <activity
            android:name=".AboutActivity"
            android:exported="false" />
        <activity
            android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
```

---
