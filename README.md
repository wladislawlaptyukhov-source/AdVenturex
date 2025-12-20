README.md
# **Название проекта**

Краткое описание проекта, его цели и основные возможности

Ссылки на репозитории сервера и клиента

---

## **Содержание**

1. [Архитектура](#Архитектура)
	1. [C4-модель](#C4-модель)
	2. [Схема данных](#Схема_данных)
2. [Функциональные возможности](#Функциональные_возможности)
	1. [Диаграмма вариантов использования(#Диаграмма_вариантов_использования)]
	2. [User-flow диаграммы](#User-flow_диаграммы)
3. [Детали реализации](#Детали_реализации)
	1. [UML-диаграммы](#UML-диаграммы)
	2. [Спецификация API](#Спецификация_API)
	3. [Безопасность](#Безопасность)
	4. [Оценка качества кода](#Оценка_качества_кода)
4. [Тестирование](#Тестирование)
	1. [Unit-тесты](#Unit-тесты)
	2. [Интеграционные тесты](#Интеграционные_тесты)
5. [Установка и  запуск](#installation)
	1. [Манифесты для сборки docker образов](#Манифесты_для_сборки_docker_образов)
	2. [Манифесты для развертывания k8s кластера](#Манифесты_для_развертывания_k8s_кластера)
6. [Лицензия](#Лицензия)
7. [Контакты](#Контакты)

---
## **Архитектура**

### C4-модель

Иллюстрация и описание архитектура ПС

### Схема данных

<img width="1252" height="813" alt="image" src="https://github.com/user-attachments/assets/273733e9-26ee-49f3-add0-857469f1c664" />


Описание отношений и структур данных, используемых в ПС. Также представить скрипт (программный код), который необходим для генерации БД

---

## **Функциональные возможности**

### Диаграмма вариантов использования
<img width="831" height="1270" alt="image" src="https://github.com/user-attachments/assets/19befd55-a488-4073-a265-a5613457761b" />

Диаграмма вариантов использования и ее описание

### User-flow диаграммы
<img width="940" height="574" alt="image" src="https://github.com/user-attachments/assets/fc8a285d-9099-4be9-b783-88f023a27989" />
<img width="940" height="540" alt="image" src="https://github.com/user-attachments/assets/2a35cd45-dc50-4e90-85e9-e5d5f8556246" />


Описание переходов между части ПС для всех ролей из диаграммы ВИ (название ролей должны совпадать с тем, что указано на c4-модели и диаграмме вариантов использования)


---

## **Детали реализации**

### UML-диаграммы
<img width="662" height="877" alt="image" src="https://github.com/user-attachments/assets/27330cd8-5f55-465d-8623-26eba47a4755" />
<img width="745" height="744" alt="image" src="https://github.com/user-attachments/assets/f2ac2b3e-e377-48c6-b378-59d0456d04bd" />
<img width="790" height="415" alt="image" src="https://github.com/user-attachments/assets/14caa7c2-524e-4927-8d17-c7cbec8bec08" />


Представить все UML-диаграммы , которые позволят более точно понять структуру и детали реализации ПС

### Спецификация API

Представить описание реализованных функциональных возможностей ПС с использованием Open API (можно представить либо полный файл спецификации, либо ссылку на него)

### Безопасность

Описать подходы, использованные для обеспечения безопасности, включая описание процессов аутентификации и авторизации с примерами кода из репозитория сервера

### Оценка качества кода

10/10

---

## **Тестирование**

### Unit-тесты
1 Тест корректности расчёта бюджета с учётом регионального распределения.

@Test
void testCalculateRegionalBudget() {
    BudgetService service = new BudgetService();
    
    double result = service.calculateRegionalBudget(10000, 30); // 30% на регион
    assertEquals(3000, result);
}
Данный тест проверяет корректность распределения общего бюджета по регионам. Метод должен корректно выделять указанный процент бюджета для конкретного региона, что критично для финансового планирования кампаний.



2	Тест расчёта прогнозируемого ROI кампании.

@Test
void testCalculateForecastROI() {
    AnalyticsService service = new AnalyticsService();
    
    double roi = service.calculateROI(5000, 15000); // расходы 5000, доход 15000
    assertEquals(200, roi); // ROI = ((15000-5000)/5000)*100 = 200%
}

Метод определяет прогнозируемую рентабельность инвестиций на основе плановых расходов и ожидаемого дохода. Тест проверяет корректность расчётов, что важно для оценки эффективности кампаний.

3 Тест обработки некорректных параметров кампании.

@Test
void testInvalidCampaignBudgetThrowsException() {
    CampaignService service = new CampaignService();
    
    assertThrows(IllegalArgumentException.class, () ->
        service.validateCampaignBudget(-5000)
    );
}

Тест проверяет негативный сценарий: если указан отрицательный или нулевой бюджет кампании, метод обязан выбросить исключение. Это предотвращает некорректные финансовые операции.
4 Тест вычисления KPI эффективности кампании.

@Test
void testCalculateCampaignKPI() {
    PerformanceService service = new PerformanceService();
    
    double kpi = service.calculateKPI(1000, 50, 10); // 1000 показов, 50 кликов, 10 конверсий
    assertEquals(2.0, kpi); // CTR = 5%, CR = 20%
}
Этот тест проверяет корректный расчёт ключевых показателей эффективности (CTR, конверсии). Метод используется для анализа результатов кампаний.
5 Тест проверки корректности временного диапазона кампании

@Test
void testValidateCampaignDates() {
    CampaignService service = new CampaignService();
    
    LocalDate start = LocalDate.of(2025, 6, 1);
    LocalDate end = LocalDate.of(2025, 6, 30);
    
    assertTrue(service.validateCampaignDates(start, end));
}
Этот тест проверяет логику валидации дат кампании. Дата начала должна быть раньше даты окончания, а длительность кампании должна соответствовать бизнес-правилам.


### Интеграционные тесты

1 Тест получения списка кампаний через API.

@SpringBootTest
@AutoConfigureMockMvc
class CampaignIntegrationTest {

    @Autowired
    MockMvc mockMvc;

    @Test
    void testGetCampaigns() throws Exception {
        mockMvc.perform(get("/api/campaigns"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$[0].budget").value(10000));
    }
}

Тест отправляет HTTP-запрос к endpoint /api/campaigns и проверяет структуру ответа. Это подтверждает, что контроллер корректно работает, возвращает список рекламных кампаний и данные проходят все слои приложения.
2 Тест успешного создания кампании.

@SpringBootTest
@AutoConfigureMockMvc
class CampaignCreateIntegrationTest {

    @Autowired
    MockMvc mockMvc;

    @Test
    void testCreateCampaign() throws Exception {
        mockMvc.perform(post("/api/campaigns")
                .param("name", "Q4 Campaign")
                .param("budget", "50000")
                .param("startDate", "2025-10-01"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.status").value("active"))
                .andExpect(jsonPath("$.budget").value(50000));
    }
}
Проверяется корректность цепочки: контроллер – сервис – расчёт бюджета – создание кампании – ответ API. Тест моделирует реальный запрос на создание новой рекламной кампании.
3 Тест ошибки при создании кампании с некорректными данными.

@Test
void testCreateCampaignInvalidBudget() throws Exception {
    mockMvc.perform(post("/api/campaigns")
            .param("name", "Test Campaign")
            .param("budget", "-1000")
            .param("startDate", "2025-10-01"))
            .andExpect(status().isBadRequest());
}
Проверяется, что API корректно обрабатывает неверные входные данные (отрицательный бюджет) и возвращает клиенту соответствующий статус ошибки.
4  Тест получения одной кампании по ID.

@Test
void testGetSingleCampaign() throws Exception {
    mockMvc.perform(get("/api/campaigns/1"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.id").value(1))
            .andExpect(jsonPath("$.name").exists());
}
Этот тест проверяет работу маршрута получения конкретной кампании по её идентификатору. Такой функционал является обязательным для детального просмотра и управления кампаниями.
5 Тест фильтрации кампаний по статусу.

@Test
void testFilterCampaignsByStatus() throws Exception {
    mockMvc.perform(get("/api/campaigns/filter")
            .param("status", "active"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$[0].status").value("active"));
}
Проверяет работу эндпоинта, выполняющего фильтрацию кампаний по статусу. Тест подтверждает корректность фильтрации на уровне контроллера, сервиса и репозитория.


---

## **Установка и  запуск**

### Манифесты для сборки docker образов

Представить весь код манифестов или ссылки на файлы с ними (при необходимости снабдить комментариями)

### Манифесты для развертывания k8s кластера

Представить весь код манифестов или ссылки на файлы с ними (при необходимости снабдить комментариями)

---

## **Лицензия**

Этот проект лицензирован по лицензии MIT - подробности представлены в файле [[License.md|LICENSE.md]]

---

## **Контакты**

Автор: email
