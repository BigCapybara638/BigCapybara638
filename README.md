# Семён Павлов · Kotlin-разработчик

Разрабатываю Android-приложения и серверные интеграции. В Axentris пишу на Kotlin и Ktor систему, которая собирает остатки с Ozon и Wildberries и помогает планировать поставки. В команде EmTalk работал над экраном донатов и общими компонентами интерфейса на Compose.

**Москва · открыт к работе в офисе и гибридном формате · Android / JVM Backend**

## Три проекта для знакомства с кодом

### [KnowledgeBase](https://github.com/BigCapybara638/KnowledgeBase) · Go, SQLite, Tiptap

Два автора могут начать править одну статью. Если один опубликует изменения раньше, второй сохранит свой текст в личном черновике. Этому поведению и задержкам ответа посвящены [4 браузерных сценария](https://github.com/BigCapybara638/KnowledgeBase/blob/main/tests/e2e/conflicts.spec.ts).

[Проверка версии при публикации](https://github.com/BigCapybara638/KnowledgeBase/blob/main/internal/articles/publish.go) · [Нагрузочный тест на 5 000 статей, 50 читателей и 5 авторов](https://github.com/BigCapybara638/KnowledgeBase/blob/main/docs/validation.md)

### [TaskManager](https://github.com/BigCapybara638/TaskManager) · Kotlin Multiplatform, Compose, Supabase

Менеджер задач для Android, iOS и Desktop. В общем модуле лежат **50 из 59 Kotlin-файлов**, включая экраны, состояние задач и работу с категориями. У каждой платформы свой HTTP-движок.

[Общая часть приложения](https://github.com/BigCapybara638/TaskManager/tree/master/composeApp/src/commonMain) · [Состояние экрана задач](https://github.com/BigCapybara638/TaskManager/blob/master/composeApp/src/commonMain/kotlin/com/example/testkmp/presentation/HomeViewModel.kt)

### [CryptoAssistant](https://github.com/BigCapybara638/CryptoAssistantApp) · Android, Coroutines, Retrofit, Room

Главный экран параллельно запрашивает два списка — до **20 валют** и **10 новостей**. При сбое запроса котировок приложение читает последние сохранённые данные из локальной базы.

[Параллельная загрузка](https://github.com/BigCapybara638/CryptoAssistantApp/blob/master/app/src/main/java/com/example/cryptoassistant/presentation/ui/home/HomeViewModel.kt) · [Чтение из кеша](https://github.com/BigCapybara638/CryptoAssistantApp/blob/master/app/src/main/java/com/example/cryptoassistant/data/repository/CryptoRepositoryImpl.kt)

## Ещё два примера Android-разработки

- [IntervalProTrainer](https://github.com/BigCapybara638/IntervalProTrainerApp) — фоновый таймер с уведомлением и чередованием рабочих интервалов и отдыха.
- [WordsApp](https://github.com/BigCapybara638/WordsApp) — выборка до 20 разных карточек из личного словаря с учётом предыдущих ответов.
