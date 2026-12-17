# Проект по автоматизации тестирования для компании [demoqa.com](https://www.demoqa.com)

## 📋 Содержание

- [Технологии и инструменты](#-технологии-и-инструменты)
- [Реализованные проверки](#-реализованные-проверки)
- [Сборка в Jenkins](#-сборка-в-jenkins)
- [Команды для запуска из терминала](#-команды-для-запуска-из-терминала)
- [Интеграция с Allure Report](#-интеграция-с-allure-report)
- [Интеграция с Allure TestOps](#-интеграция-с-allure-testops)
- [Интеграция с Jira](#-интеграция-с-jira)
- [Уведомление в Telegram при помощи бота](#-уведомление-в-telegram-при-помощи-бота)
- [Пример видео выполнения тестов на Selenoid](#-пример-видео-выполнения-тестов-на-selenoid)



## 🛠 Технологии и инструменты

| Java                                                                                                      | IntelliJ  <br>  Idea                                                                                               | GitHub                                                                                                     | JUnit 5                                                                                                           | Gradle                                                                                                     | Selenide                                                                                                         | Selenoid                                                                                                                  | Allure <br> Report                                                                                                         |  Jenkins                                                                                                        |   Jira                                                                                                              | Telegram                                                                                                                                |                                                                                            Allure <br> TestOps 
|:----------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------:|
| <a href="https://www.java.com/"><img src="images/logo/Java.svg" width="50" height="50"  alt="Java"/></a>  | <a href="https://www.jetbrains.com/idea/"><img src="images/logo/Idea.svg" width="50" height="50"  alt="IDEA"/></a> | <a href="https://github.com/"><img src="images/logo/GitHub.svg" width="50" height="50"  alt="Github"/></a> | <a href="https://junit.org/junit5/"><img src="images/logo/Junit5.svg" width="50" height="50"  alt="JUnit 5"/></a> | <a href="https://gradle.org/"><img src="images/logo/Gradle.svg" width="50" height="50"  alt="Gradle"/></a> | <a href="https://selenide.org/"><img src="images/logo/Selenide.svg" width="50" height="50"  alt="Selenide"/></a> | <a href="https://aerokube.com/selenoid/"><img src="images/logo/Selenoid.svg" width="50" height="50"  alt="Selenoid"/></a> | <a href="https://github.com/allure-framework"><img src="images/logo/Allure.svg" width="50" height="50"  alt="Allure"/></a> |<a href="https://www.jenkins.io/"><img src="images/logo/Jenkins.svg" width="50" height="50"  alt="Jenkins"/></a> | <a href="https://www.atlassian.com/software/jira/"><img src="images/logo/Jira.svg" width="50" height="50" alt="Java" title="Java"/></a> | <a href="https://web.telegram.org/"><img src="images/logo/Telegram.svg" width="50" height="50" alt="Telegram"/></a> | <a href="https://qameta.io/"><img src="images/logo/Allure_TO.svg" width="50" height="50" alt="Allure_TO"/></a> |

## ✅ Реализованные проверки

- Успешная авторизация с полным заполнением формы
- Успешная авторизация с заполнением только обязательных полей
- Проверка валидации поля Email
- Проверка валидации поля Номер телефона

## 🏗 Сборка в Jenkins 

Параметризованная сборка [Jenkins] (https://jenkins.qa.guru/view/java_students/job/44_Elena_P_ui_test_demo_qa/)

![Сборка в Jenkins](images/screen/jenkins_build.png)

### Параметры сборки в Jenkins:

- _browser (браузер, по умолчанию chrome)_
- _browserVersion (версия браузера, по умолчанию 160.0)_
- _browserSize (размер окна браузера, по умолчанию 1920x1080)_
- _headless (без открытия браузера, по умолчанию false)_
- _baseUrl (адрес тестируемого веб-сайта, по умолчанию https://demoqa.com)_
- _remote (хост удалённого сервера Selenoid, например selenoid.qa.guru)_


## ▶️ Команда для запуска из терминала

Удаленный запуск с использованием Jenkins+Selinoid(требуется логин и пароль):
```bash  
gradle clean test -Denv=remote
```


## 📈 Интеграция с Allure Report

### *Основная страница отчёта*

<p align="center">  
<img title="Allure Overview Dashboard" src="images/screen/allure-jenkins.png" width="850">  
</p>  

### *Тест-кейсы*

<p align="center">  
<img title="Allure Tests" src="images/screen/allure-test.png" width="850">  
</p>


## 📊 Интеграция с Allure TestOps


### Allure TestOps Dashboard

<p align="center">  
<img title="Allure TestOps Dashboard" src="images/screen/TestOps Dashboard.png" width="850">  
</p>  

### Авто и Ручные тест-кейсы

<p align="center">  
<img title="Allure Tests" src="images/screen/Allure Tests.png" width="850">

</p>

## 🎫 Интеграция с Jira

<p align="center">  
  <img title="Jira — задача по созданию тестов" src="images/screen/jira.png" width="850">

</p>


## 📨 Уведомление в Telegram при помощи бота

После каждой сборки бот отправляет информацию с результатами выполненных тестов

<p align="center">  
  <img src="images/screen/telegram.png" width="450">

</p>

## 🎬 Пример видео выполнения тестов на Selenoid

Видео каждой сессии пишется Selenoid и прикрепляется к тесту в отчёте. Пример:

<p align="center">  
  <img src="images/screen/test.gif" width="850">
</p>
