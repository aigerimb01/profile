# Air Astana Corporate Portal

## Описание проекта
Корпоративный портал для сотрудников авиакомпании Air Astana с системой ролей, функциональностью управления заявками, бронированием, достижениями и современной системой уведомлений.

## Архитектура
- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Иконки**: Font Awesome 6.5.1 + Unicode эмодзи для уведомлений
- **Дизайн**: Адаптивный дизайн с корпоративными цветами Air Astana
- **Безопасность**: Content Security Policy с поддержкой inline стилей
- **Уведомления**: Современная система toast-уведомлений с анимациями

## Структура файлов
```
air-astana-portal/
├── index.html              # Главная страница
├── styles/
│   └── main.css            # Основные стили
├── scripts/
│   └── main.js            # Основная логика
└── images/                # Изображения проекта
    ├── unnamed.png        # Логотип компании
    ├── Air_Astana_Airbus_A320_Petrov.jpg  # Баннер 1
    ├── hr.jpg             # Баннер 2
    ├── service.jpg        # Баннер 3
    └── airastana.jpg      # Дополнительные ресурсы
```

## Система ролей
Портал поддерживает четыре типа пользователей с различными правами доступа:

### 1. Гость (guest)
**Доступные функции:**
- Просмотр информации о компании
- Ограниченный доступ к общедоступным новостям
- Отсутствие доступа к внутренним системам

**Скрытые виджеты:**
- Мои заявки (полностью скрыт)
- Все employee-only виджеты
- Все manager-only виджеты

### 2. Сотрудник (employee) - **Основная роль**
**Доступные функции:**
- Подача заявок (отпуск, удаленная работа, фитнес, аванс)
- Бронирование переговорных и рабочих мест (OpenSpace, Conference)
- Просмотр достижений и геймификация
- Доступ к корпоративным новостям
- Популярные ссылки (льготные билеты, партнерские билеты, сообщества, оценка)

**Доступные виджеты:**
- Мои заявки (все категории кроме справок)
- Бронирование
- Мои достижения  
- Популярные ссылки
- Вакансии компании
- Последние новости
- Подача заявки
- Мое расписание

### 3. Руководитель (manager)
**Доступные функции:**
- Все функции сотрудника
- Управление заявками подчиненных
- Одобрение/отклонение заявок
- Самообслуживание руководителя
- Переход в кадровую систему
- Аналитика команды

**Дополнительные виджеты:**
- Заявки на утверждение
- Самообслуживание руководителя

**Скрытые виджеты:**
- Некоторые employee-only виджеты заменяются на manager-only

### 4. Бывший сотрудник (former-employee)
**Доступные функции:**
- Подача заявок только на справки с места работы
- Просмотр информации о компании
- Ограниченный набор ссылок

**Доступные виджеты:**
- Мои заявки (только категория "Справки")
- Доступные ссылки (О компании, Справка с места работы)

**Скрытые виджеты:**
- Бронирование
- Мои достижения
- Популярные ссылки (employee-only)
- Все manager-only виджеты

## Основные функции

### Система заявок
**Типы заявок по ролям:**
- **Сотрудники**: отпуск, удаленная работа, фитнес, аванс
- **Бывшие сотрудники**: справки с места работы
- **Руководители**: могут подавать заявки + управлять заявками подчиненных

**Статусы**: в обработке, одобрено, отклонено

### Система бронирования
- **OpenSpace**: бронирование рабочих мест в открытом пространстве
- **Conference**: бронирование переговорных комнат
- **Календарная система**: выбор даты, времени и участников
- **Доступность**: только для активных сотрудников и руководителей

### Система достижений
- **Геймификация**: прогресс выполнения задач
- **Достижения**: отслеживание успехов сотрудников
- **Статистика**: круговые диаграммы прогресса
- **Доступность**: только для активных сотрудников и руководителей

### Популярные ссылки
**Для активных сотрудников:**
- Льготные билеты
- Партнерские билеты
- Сообщества
- Ежегодная оценка

**Для бывших сотрудников:**
- О компании
- Справка с места работы

**Для гостей:**
- Только "О компании"

### Уведомления
- Система всплывающих уведомлений
- Информирование о недоступных функциях
- Контактная информация для поддержки

## Цветовая схема и стили

### Основная палитра
```css
/* Корпоративные цвета Air Astana */
--primary-blue: #012A48     /* Основной синий - заголовки, навигация, кнопки */
--secondary-blue: #014066   /* Вторичный синий - акценты, ховеры */
--accent-gold: #A48C64      /* Акцентный золотой - иконки, активные элементы */
--white: #FFFFFF           /* Белый - фон, карточки */
--light-gray: #F5F7FA      /* Светло-серый - фон виджетов, неактивные элементы */
--medium-gray: #E2E8F0     /* Средний серый - границы, разделители */
--dark-gray: #64748B       /* Темно-серый - второстепенный текст */
--text-dark: #1E293B       /* Темный текст - основной текст, заголовки */
--text-light: #64748B      /* Светлый текст - описания, подписи */
--success: #10B981         /* Успех - положительные действия, статусы */
--warning: #F59E0B         /* Предупреждение - требуют внимания */
--danger: #EF4444          /* Ошибка - отклонения, удаления */
```

### Типографика
```css
/* Основной шрифт */
font-family: 'Arial', 'Helvetica', sans-serif;

/* Размеры шрифтов */
--font-size-xs: 0.75rem;    /* 12px - мелкий текст, подписи */
--font-size-sm: 0.875rem;   /* 14px - обычный текст */
--font-size-base: 1rem;     /* 16px - базовый размер */
--font-size-lg: 1.125rem;   /* 18px - крупный текст */
--font-size-xl: 1.25rem;    /* 20px - заголовки h3 */
--font-size-2xl: 1.5rem;    /* 24px - заголовки h2 */
--font-size-3xl: 1.875rem;  /* 30px - заголовки h1 */

/* Толщина шрифтов */
--font-weight-normal: 400;   /* Обычный текст */
--font-weight-medium: 500;   /* Средняя толщина */
--font-weight-semibold: 600; /* Полужирный - заголовки виджетов */
--font-weight-bold: 700;     /* Жирный - основные заголовки */
```

### Размеры и отступы
```css
/* Радиусы скругления */
--border-radius-sm: 8px;     /* Мелкие элементы - теги, бейджи */
--border-radius-md: 12px;    /* Средние элементы - виджеты, кнопки */
--border-radius-lg: 16px;    /* Крупные элементы - модальные окна */

/* Отступы */
--spacing-xs: 0.25rem;       /* 4px */
--spacing-sm: 0.5rem;        /* 8px */
--spacing-md: 0.75rem;       /* 12px */
--spacing-lg: 1rem;          /* 16px */
--spacing-xl: 1.5rem;        /* 24px */
--spacing-2xl: 2rem;         /* 32px */

/* Тени */
--shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.05);
--shadow-md: 0 2px 8px rgba(0, 0, 0, 0.1);   /* Виджеты */
--shadow-lg: 0 4px 16px rgba(0, 0, 0, 0.15);  /* Модальные окна */
--shadow-xl: 0 8px 32px rgba(0, 0, 0, 0.2);   /* Дропдауны */
```

### Компоненты и элементы

#### Виджеты (widget-card)
```css
/* Стандартный виджет */
.widget-card {
    background: var(--white);
    border-radius: var(--border-radius-md);
    box-shadow: var(--shadow-md);
    padding: var(--spacing-xl);
    border: 1px solid transparent;
    transition: all 0.3s ease;
}

.widget-card:hover {
    box-shadow: var(--shadow-lg);
    transform: translateY(-2px);
}

/* Заголовок виджета */
.widget-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: var(--spacing-lg);
}

.widget-header h3 {
    font-size: var(--font-size-xl);
    font-weight: var(--font-weight-semibold);
    color: var(--text-dark);
    margin: 0;
}

.widget-icon {
    color: var(--accent-gold);
    font-size: var(--font-size-xl);
}
```

#### Кнопки
```css
/* Основная кнопка */
.btn-modern {
    background: var(--primary-blue);
    color: var(--white);
    border: none;
    border-radius: var(--border-radius-md);
    padding: var(--spacing-md) var(--spacing-xl);
    font-weight: var(--font-weight-medium);
    cursor: pointer;
    transition: all 0.3s ease;
}

.btn-modern:hover {
    background: var(--secondary-blue);
    transform: translateY(-1px);
}

/* Кнопка успеха */
.btn-approve {
    background: var(--success);
}

/* Кнопка предупреждения */
.btn-warning {
    background: var(--warning);
}

/* Кнопка опасности */
.btn-danger {
    background: var(--danger);
}
```

#### Формы
```css
/* Поля ввода */
.form-control {
    border: 1px solid var(--medium-gray);
    border-radius: var(--border-radius-sm);
    padding: var(--spacing-md);
    font-size: var(--font-size-sm);
    background: var(--white);
    transition: border-color 0.3s ease;
}

.form-control:focus {
    border-color: var(--primary-blue);
    outline: none;
    box-shadow: 0 0 0 3px rgba(1, 42, 72, 0.1);
}

/* Лейблы */
.form-label {
    font-weight: var(--font-weight-medium);
    color: var(--text-dark);
    margin-bottom: var(--spacing-sm);
}

/* Селекты */
select.form-control {
    cursor: pointer;
}
```

#### Навигация
```css
/* Боковое меню */
.sidebar {
    background: var(--primary-blue);
    color: var(--white);
    width: 280px;
    transition: transform 0.3s ease;
}

/* Элементы навигации */
.nav-link {
    color: var(--white);
    padding: var(--spacing-lg);
    border-radius: var(--border-radius-sm);
    transition: background-color 0.3s ease;
    text-decoration: none;
    display: flex;
    align-items: center;
    gap: var(--spacing-md);
}

.nav-link:hover, .nav-link.active {
    background: rgba(255, 255, 255, 0.1);
    color: var(--accent-gold);
}
```

#### Статусы и бейджи
```css
/* Статус в обработке */
.status-pending {
    background: var(--warning);
    color: var(--white);
    padding: var(--spacing-xs) var(--spacing-sm);
    border-radius: var(--border-radius-sm);
    font-size: var(--font-size-xs);
    font-weight: var(--font-weight-medium);
}

/* Статус одобрено */
.status-approved {
    background: var(--success);
    color: var(--white);
}

/* Статус отклонено */
.status-rejected {
    background: var(--danger);
    color: var(--white);
}
```

#### Модальные окна
```css
.modal {
    background: rgba(0, 0, 0, 0.5);
    backdrop-filter: blur(4px);
}

.modal-content {
    background: var(--white);
    border-radius: var(--border-radius-lg);
    box-shadow: var(--shadow-xl);
    max-width: 500px;
    padding: var(--spacing-2xl);
}

.modal-header {
    border-bottom: 1px solid var(--medium-gray);
    padding-bottom: var(--spacing-lg);
    margin-bottom: var(--spacing-xl);
}
```

### Адаптивность
```css
/* Мобильные устройства */
@media (max-width: 768px) {
    .widget-card {
        padding: var(--spacing-lg);
        margin-bottom: var(--spacing-lg);
    }
    
    .sidebar {
        width: 100%;
        transform: translateX(-100%);
    }
    
    .dashboard-grid {
        grid-template-columns: 1fr;
        gap: var(--spacing-lg);
    }
}

/* Планшеты */
@media (min-width: 769px) and (max-width: 1024px) {
    .dashboard-grid {
        grid-template-columns: repeat(2, 1fr);
    }
}

/* Десктоп */
@media (min-width: 1025px) {
    .dashboard-grid {
        grid-template-columns: repeat(3, 1fr);
    }
}
```

## Команды для разработки
- **Открыть файл**: `file:///C:/Users/ulan.b/air-astana-portal/index.html`
- **Тестирование ролей**: Использовать переключатель ролей в интерфейсе
- **Отладка**: Использовать DevTools браузера
- **Очистка кэша**: Ctrl+F5 для принудительного обновления стилей

## Техническая реализация

### Управление ролями
Основные функции в `scripts/main.js`:
- `updateWidgetVisibility()` - управление видимостью виджетов
- `updateRequestsWidgetVisibility()` - управление категориями заявок
- `updateFormerEmployeeWidgets()` - специальная логика для бывших сотрудников
- `updateRequestTypeOptions()` - управление опциями в формах

### CSS архитектура
- **Компонентный подход**: каждый виджет имеет свои стили
- **Responsive design**: адаптация под разные экраны
- **CSS Custom Properties**: использование переменных для цветов
- **Important declarations**: для принудительного применения стилей

### JavaScript функциональность
- **Модальные окна**: система бронирования и уведомлений
- **Календарь**: интерактивный выбор дат
- **Формы**: валидация и отправка заявок
- **Роли**: динамическое управление интерфейсом

## Особенности реализации
- **Адаптивный дизайн**: поддержка от 320px до 1920px+
- **Модульная архитектура**: разделение по функциональным блокам
- **Система ролей**: гранулярное управление доступом
- **Интерактивность**: богатый пользовательский интерфейс
- **Производительность**: оптимизированные стили и скрипты

## Техническая информация
- **Совместимость**: современные браузеры (Chrome 90+, Firefox 88+, Safari 14+, Edge 90+)
- **Разрешение**: от 320px (мобильные) до 1920px+ (десктоп)
- **Производительность**: время загрузки < 2 сек
- **Доступность**: соответствие базовым стандартам WCAG

## Система уведомлений

### Описание
Современная система toast-уведомлений с анимациями, появляющихся в правом верхнем углу экрана.

### Основные компоненты
- **NotificationSystem класс**: Основная логика создания и управления уведомлениями
- **safeNotify() функция**: Безопасная обертка для вызова уведомлений
- **CSS анимации**: Плавное появление справа и скрытие

### Типы уведомлений
- ✅ **Success**: Зеленая левая полоса (#10B981) - успешные операции
- ❌ **Error**: Красная левая полоса (#EF4444) - ошибки и проблемы
- ⚠️ **Warning**: Оранжевая левая полоса (#F59E0B) - предупреждения
- ℹ️ **Info**: Синяя левая полоса (#3B82F6) - информационные сообщения

### Использование в коде
```javascript
// Прямой вызов через NotificationSystem
window.notifications.success('Заголовок', 'Сообщение');

// Безопасный вызов через wrapper функцию
safeNotify('success', 'Заголовок', 'Сообщение');
window.notify('error', 'Ошибка', 'Описание ошибки'); // Псевдоним
```

### Особенности реализации
- **Позиционирование**: Fixed positioning в правом верхнем углу
- **Анимация**: CSS transitions с cubic-bezier easing
- **Автоскрытие**: Через 4 секунды (настраивается)
- **Кнопка закрытия**: Ручное закрытие пользователем
- **Fallback система**: Alert'ы если система недоступна
- **Безопасность**: Защита от XSS через textContent

## Виджет баннеров новостей

### Описание
Компактный виджет с 3 новостными баннерами и соответствующими индикаторами.

### Структура
```
Баннер 1: images/Air_Astana_Airbus_A320_Petrov.jpg - Новые рейсы в Дубай и Стамбул
Баннер 2: images/hr.jpg - Поступление Airbus A321XLR
Баннер 3: images/service.jpg - Новый VIP-зал в Нур-Султане
```

### Функциональность
- **Автоматическое переключение**: Каждые несколько секунд
- **Навигация**: Стрелки влево/вправо + клик по индикаторам
- **Модальные окна**: Клик по баннеру открывает полную новость
- **Соответствие изображений**: В модальном окне та же картинка, что в баннере

### JavaScript функции
- `initNewsBannersCarousel()`: Инициализация карусели
- `nextBanner()`, `previousBanner()`: Навигация
- `openNewsModal(newsId)`: Открытие модального окна новости
- `createIndicators()`: Создание индикаторов-кружочков

## История изменений
- **v1.0**: Базовая функциональность портала
- **v1.1**: Добавлена система бронирования
- **v1.2**: Реализована система ролей
- **v1.3**: Добавлены достижения и геймификация
- **v1.4**: Оптимизация для бывших сотрудников
- **v1.5**: Улучшения UI/UX и исправления багов
- **v1.6**: Восстановлена система уведомлений с анимациями
- **v1.7**: Оптимизирован виджет баннеров (3 новости)