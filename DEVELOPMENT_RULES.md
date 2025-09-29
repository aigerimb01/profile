# Правила разработки Air Astana Corporate Portal

> Стандарты и лучшие практики для разработки корпоративного портала Air Astana

---

## 📋 СОДЕРЖАНИЕ

1. [Общие принципы разработки](#общие-принципы-разработки)
2. [Стандарты кодирования](#стандарты-кодирования)
3. [Git workflow и управление версиями](#git-workflow-и-управление-версиями)
4. [Качество кода и тестирование](#качество-кода-и-тестирование)
5. [Производительность и оптимизация](#производительность-и-оптимизация)
6. [Безопасность](#безопасность)
7. [Доступность](#доступность)
8. [Документирование](#документирование)
9. [Процесс разработки](#процесс-разработки)
10. [Инструменты разработки](#инструменты-разработки)

---

## 🎯 ОБЩИЕ ПРИНЦИПЫ РАЗРАБОТКИ

### 1. Принцип чистого кода
- **Понятность**: Код должен быть самодокументируемым
- **Простота**: Предпочитать простые решения сложным
- **Согласованность**: Следовать единому стилю во всем проекте
- **DRY**: Don't Repeat Yourself - избегать дублирования

### 2. Архитектурные принципы
- **Модульность**: Разбивать функциональность на независимые модули
- **Слабая связанность**: Минимизировать зависимости между компонентами
- **Высокая сплоченность**: Группировать связанную функциональность
- **Принцип единственной ответственности**: Один компонент - одна задача

### 3. Пользовательский опыт
- **Mobile First**: Начинать дизайн с мобильных устройств
- **Прогрессивное улучшение**: Базовая функциональность доступна всем
- **Производительность**: Оптимизировать время загрузки < 2 секунд
- **Доступность**: Соблюдать стандарты WCAG 2.2 AA

---

## 💻 СТАНДАРТЫ КОДИРОВАНИЯ

### HTML5

#### Обязательные требования:
```html
<!-- ✅ Правильно -->
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Описательный заголовок страницы</title>
</head>
<body>
    <header role="banner">
        <nav role="navigation" aria-label="Основная навигация">
            <!-- Навигация -->
        </nav>
    </header>
    <main role="main">
        <!-- Основной контент -->
    </main>
    <footer role="contentinfo">
        <!-- Подвал -->
    </footer>
</body>
</html>
```

#### Правила именования:
- **Классы**: kebab-case (`user-profile`, `nav-item`)
- **ID**: kebab-case (`user-dashboard`, `main-content`)
- **Атрибуты data**: kebab-case (`data-user-role`, `data-widget-type`)

#### Семантические теги:
- Использовать `<article>`, `<section>`, `<aside>`, `<nav>`
- Правильная иерархия заголовков (`h1` → `h2` → `h3`)
- Использовать `<button>` для интерактивных элементов
- Применять ARIA атрибуты для улучшения доступности

### CSS3

#### Архитектура стилей:
```css
/* ✅ Правильная структура CSS */
:root {
    /* Переменные */
    --primary-color: #012A48;
    --font-family: 'Arial', sans-serif;
    --border-radius: 12px;
}

/* Базовые стили */
*,
*::before,
*::after {
    box-sizing: border-box;
}

/* Компонентные стили */
.widget-card {
    /* Свойства в алфавитном порядке */
    background: var(--white);
    border-radius: var(--border-radius);
    padding: 1.5rem;
}

/* Модификаторы */
.widget-card--highlighted {
    box-shadow: 0 4px 16px rgba(0, 0, 0, 0.15);
}

/* Медиа-запросы */
@media (max-width: 768px) {
    .widget-card {
        padding: 1rem;
    }
}
```

#### Правила написания CSS:
- **BEM методология**: `.block__element--modifier`
- **CSS переменные**: Использовать для всех повторяющихся значений
- **Mobile First**: Медиа-запросы от мобильных к десктопным
- **Избегать !important**: Использовать только в исключительных случаях
- **Flexbox/Grid**: Современные методы верстки
- **Единицы измерения**: rem для шрифтов, px для границ, % или vw/vh для размеров

### JavaScript ES6+

#### Современный синтаксис:
```javascript
// ✅ Правильно - использование современного синтаксиса
class PortalApp {
    constructor() {
        this.currentRole = 'employee';
        this.widgets = new Map();
    }

    // Стрелочные функции для методов
    updateRole = (newRole) => {
        if (!this.isValidRole(newRole)) {
            throw new Error(`Invalid role: ${newRole}`);
        }
        
        this.currentRole = newRole;
        this.updateInterface();
    };

    // Async/await для асинхронных операций
    async loadUserData(userId) {
        try {
            const response = await fetch(`/api/users/${userId}`);
            const userData = await response.json();
            return userData;
        } catch (error) {
            console.error('Failed to load user data:', error);
            throw error;
        }
    }

    // Деструктуризация и spread оператор
    updateWidget({ widgetId, ...config }) {
        const widget = this.widgets.get(widgetId);
        if (!widget) return;

        this.widgets.set(widgetId, {
            ...widget,
            ...config,
            lastUpdated: Date.now()
        });
    }
}
```

#### Правила JavaScript:
- **const/let**: Никогда не использовать `var`
- **Template literals**: Для строковых шаблонов
- **Arrow functions**: Для коротких функций и методов
- **Деструктуризация**: Для работы с объектами и массивами
- **Async/await**: Вместо промисов и колбэков
- **Модули ES6**: Для организации кода
- **Строгий режим**: `'use strict';` в начале файлов

#### Именование в JavaScript:
- **Переменные и функции**: camelCase (`userName`, `updateProfile`)
- **Константы**: UPPER_SNAKE_CASE (`API_ENDPOINT`, `MAX_RETRY_COUNT`)
- **Классы**: PascalCase (`PortalApp`, `UserManager`)
- **Приватные свойства**: начинать с _ (`_privateMethod`)

---

## 🔄 GIT WORKFLOW И УПРАВЛЕНИЕ ВЕРСИЯМИ

### Структура веток

```
main (производство)
├── develop (разработка)
│   ├── feature/user-authentication
│   ├── feature/booking-system
│   └── feature/role-management
├── hotfix/critical-security-fix
└── release/v1.2.0
```

### Типы веток:

#### 1. **main** - Продакшн ветка
- Только стабильный, протестированный код
- Каждый коммит = релиз в продакшн
- Защищена от прямых коммитов

#### 2. **develop** - Интеграционная ветка
- Код готовый к следующему релизу
- Интеграция всех feature веток
- Автоматические тесты перед мержем

#### 3. **feature/** - Ветки функций
- Одна ветка = одна функция/задача
- Создается от develop
- Мержится в develop через Pull Request

#### 4. **hotfix/** - Критические исправления
- Создается от main для срочных исправлений
- Мержится в main и develop
- Быстрое исправление продакшн багов

#### 5. **release/** - Подготовка релиза
- Финальные исправления перед релизом
- Создается от develop
- Мержится в main и develop

### Соглашения о коммитах (Conventional Commits)

```bash
# Формат: <тип>(<область>): <описание>
# 
# <тело коммита>
# 
# <подвал>

# Примеры:
feat(auth): add user role-based access control

Implement four-tier role system:
- Guest: limited access to public content
- Employee: full access to personal features  
- Manager: additional approval workflows
- Former Employee: restricted to certificates only

Closes #123

fix(ui): resolve widget alignment issues on mobile devices

- Fixed flexbox layout in popular links widget
- Adjusted responsive breakpoints for tablets
- Improved touch targets for accessibility

Breaking change: Widget CSS classes renamed for consistency

docs(readme): update installation instructions

- Add Node.js version requirements
- Include troubleshooting section
- Update development workflow steps
```

#### Типы коммитов:
- **feat**: Новая функциональность
- **fix**: Исправление ошибки
- **docs**: Изменения в документации
- **style**: Форматирование кода (не влияет на функциональность)
- **refactor**: Рефакторинг без изменения функциональности
- **test**: Добавление или изменение тестов
- **chore**: Обновление зависимостей, конфигурации

### Процесс разработки:

#### 1. Создание feature ветки:
```bash
git checkout develop
git pull origin develop
git checkout -b feature/new-awesome-feature
```

#### 2. Разработка:
```bash
# Частые коммиты с описательными сообщениями
git add .
git commit -m "feat(widgets): add achievement progress visualization"

# Пуш в remote ветку
git push origin feature/new-awesome-feature
```

#### 3. Pull Request:
```markdown
## Описание изменений
Краткое описание того, что было сделано

## Тип изменений
- [ ] Исправление ошибки (fix)
- [x] Новая функциональность (feature)
- [ ] Критическое изменение (breaking change)
- [ ] Документация (docs)

## Как тестировать
1. Перейти на страницу достижений
2. Проверить отображение прогресс-баров
3. Убедиться в корректной анимации

## Скриншоты
[Приложить скриншоты интерфейса]

## Чек-лист
- [x] Код соответствует стандартам проекта
- [x] Добавлены/обновлены тесты
- [x] Документация обновлена
- [x] Проверено на мобильных устройствах
```

---

## 🔍 КАЧЕСТВО КОДА И ТЕСТИРОВАНИЕ

### Настройка линтеров

#### ESLint конфигурация (.eslintrc.json):
```json
{
  "env": {
    "browser": true,
    "es2021": true
  },
  "extends": [
    "eslint:recommended",
    "@typescript-eslint/recommended"
  ],
  "parser": "@typescript-eslint/parser",
  "parserOptions": {
    "ecmaVersion": 12,
    "sourceType": "module"
  },
  "rules": {
    "no-console": "warn",
    "no-unused-vars": "error",
    "prefer-const": "error",
    "no-var": "error",
    "eqeqeq": "error",
    "curly": "error"
  }
}
```

#### Prettier конфигурация (.prettierrc):
```json
{
  "semi": true,
  "trailingComma": "es5",
  "singleQuote": true,
  "printWidth": 80,
  "tabWidth": 2,
  "useTabs": false
}
```

### Стратегия тестирования

#### 1. Unit тесты (70%)
```javascript
// Пример unit теста для утилитарной функции
import { isValidRole, formatDate } from '../src/utils';

describe('Role validation', () => {
  test('should accept valid roles', () => {
    expect(isValidRole('employee')).toBe(true);
    expect(isValidRole('manager')).toBe(true);
    expect(isValidRole('guest')).toBe(true);
    expect(isValidRole('former-employee')).toBe(true);
  });

  test('should reject invalid roles', () => {
    expect(isValidRole('admin')).toBe(false);
    expect(isValidRole('')).toBe(false);
    expect(isValidRole(null)).toBe(false);
  });
});
```

#### 2. Integration тесты (20%)
```javascript
// Пример интеграционного теста компонента
import { render, screen, fireEvent } from '@testing-library/dom';
import { PortalApp } from '../src/main';

describe('Role switching integration', () => {
  test('should update widget visibility when role changes', () => {
    const app = new PortalApp();
    app.init();
    
    // Переключение на роль гостя
    const roleSelector = screen.getByRole('combobox', { name: /роль/i });
    fireEvent.change(roleSelector, { target: { value: 'guest' } });
    
    // Проверка, что employee-only виджеты скрыты
    const employeeWidget = screen.queryByText('Мои заявки');
    expect(employeeWidget).not.toBeVisible();
    
    // Проверка, что гостевые виджеты видимы
    const newsWidget = screen.getByText('Последние новости');
    expect(newsWidget).toBeVisible();
  });
});
```

#### 3. End-to-End тесты (10%)
```javascript
// Пример E2E теста с Playwright
import { test, expect } from '@playwright/test';

test('user can submit vacation request', async ({ page }) => {
  await page.goto('/');
  
  // Переключение на роль сотрудника
  await page.selectOption('#role-selector', 'employee');
  
  // Открытие формы заявки
  await page.click('[data-page="submit-request"]');
  
  // Заполнение формы
  await page.selectOption('#request-type', 'vacation');
  await page.fill('#vacation-start', '2025-09-01');
  await page.fill('#vacation-end', '2025-09-15');
  await page.fill('#vacation-reason', 'Семейный отдых');
  
  // Отправка заявки
  await page.click('#submit-request-btn');
  
  // Проверка успешной отправки
  await expect(page.locator('.success-message')).toContainText('Заявка успешно отправлена');
});
```

### Покрытие кода
- **Минимальное покрытие**: 80%
- **Критические функции**: 95%
- **Утилитарные функции**: 90%
- **UI компоненты**: 75%

---

## ⚡ ПРОИЗВОДИТЕЛЬНОСТЬ И ОПТИМИЗАЦИЯ

### Core Web Vitals (2025)

#### Целевые метрики:
- **LCP (Largest Contentful Paint)**: < 2.5 секунд
- **INP (Interaction to Next Paint)**: < 200 миллисекунд
- **CLS (Cumulative Layout Shift)**: < 0.1

### Оптимизация изображений

```html
<!-- ✅ Правильно - современные форматы и responsive images -->
<picture>
  <source srcset="hero-image.avif" type="image/avif">
  <source srcset="hero-image.webp" type="image/webp">
  <img 
    src="hero-image.jpg" 
    alt="Описательный альтернативный текст"
    width="800" 
    height="400"
    loading="lazy"
  >
</picture>
```

### Оптимизация CSS

```css
/* ✅ Правильно - оптимизированный CSS */
.widget-card {
    /* Используем transform вместо изменения position */
    transform: translateY(0);
    transition: transform 0.3s ease;
    
    /* Содержание видимости для оптимизации рендеринга */
    content-visibility: auto;
    contain-intrinsic-size: 300px;
}

.widget-card:hover {
    transform: translateY(-2px);
}

/* Критический CSS инлайн, остальной async */
@media (min-width: 768px) {
    .dashboard-grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
        gap: 1.5rem;
    }
}
```

### Оптимизация JavaScript

```javascript
// ✅ Правильно - ленивая загрузка и оптимизация
class PortalApp {
    constructor() {
        this.observers = new Map();
        this.intersectionObserver = null;
    }

    // Ленивая инициализация компонентов
    async initializeWidget(widgetElement) {
        const widgetType = widgetElement.dataset.widget;
        
        // Динамическая загрузка модулей
        const { default: WidgetClass } = await import(`./widgets/${widgetType}.js`);
        
        return new WidgetClass(widgetElement);
    }

    // Использование Intersection Observer для performance
    setupLazyLoading() {
        this.intersectionObserver = new IntersectionObserver(
            (entries) => {
                entries.forEach(async (entry) => {
                    if (entry.isIntersecting) {
                        await this.initializeWidget(entry.target);
                        this.intersectionObserver.unobserve(entry.target);
                    }
                });
            },
            { rootMargin: '50px' }
        );

        document.querySelectorAll('[data-widget]').forEach(widget => {
            this.intersectionObserver.observe(widget);
        });
    }

    // Дебаунс для оптимизации обработчиков событий
    handleResize = this.debounce(() => {
        this.updateLayout();
    }, 250);

    debounce(func, wait) {
        let timeout;
        return function executedFunction(...args) {
            const later = () => {
                clearTimeout(timeout);
                func(...args);
            };
            clearTimeout(timeout);
            timeout = setTimeout(later, wait);
        };
    }
}
```

### Кэширование

```javascript
// Service Worker для кэширования
const CACHE_NAME = 'air-astana-portal-v1.5';
const STATIC_ASSETS = [
    '/',
    '/styles/main.css',
    '/scripts/main.js',
    '/unnamed.png'
];

self.addEventListener('install', (event) => {
    event.waitUntil(
        caches.open(CACHE_NAME)
            .then((cache) => cache.addAll(STATIC_ASSETS))
    );
});

self.addEventListener('fetch', (event) => {
    event.respondWith(
        caches.match(event.request)
            .then((response) => {
                // Возвращаем кэшированную версию или загружаем с сервера
                return response || fetch(event.request);
            })
    );
});
```

---

## 🔒 БЕЗОПАСНОСТЬ

### Content Security Policy (CSP)

```html
<meta http-equiv="Content-Security-Policy" 
      content="
        default-src 'self'; 
        script-src 'self' 'unsafe-inline' https://cdnjs.cloudflare.com; 
        style-src 'self' 'unsafe-inline' https://cdnjs.cloudflare.com;
        img-src 'self' data: https:;
        font-src 'self' https://cdnjs.cloudflare.com;
        connect-src 'self' https://api.air-astana.com;
        frame-ancestors 'none';
        base-uri 'self';
        form-action 'self';
      ">
```

### Защита от XSS

```javascript
// ✅ Правильно - санитизация пользовательского ввода
import DOMPurify from 'dompurify';

class SecurityUtils {
    static sanitizeHTML(dirty) {
        return DOMPurify.sanitize(dirty, {
            ALLOWED_TAGS: ['b', 'i', 'em', 'strong', 'a'],
            ALLOWED_ATTR: ['href']
        });
    }

    static escapeHTML(text) {
        const div = document.createElement('div');
        div.textContent = text;
        return div.innerHTML;
    }

    // Валидация пользовательского ввода
    static validateInput(input, type) {
        const patterns = {
            email: /^[^\s@]+@[^\s@]+\.[^\s@]+$/,
            phone: /^\+?[\d\s\-\(\)]{10,}$/,
            name: /^[a-zA-Zа-яёА-ЯЁ\s\-]{2,50}$/
        };

        return patterns[type]?.test(input) ?? false;
    }
}

// Использование
const userComment = SecurityUtils.sanitizeHTML(rawInput);
const userName = SecurityUtils.escapeHTML(userInput);
```

### Защита данных

```javascript
// ✅ Правильно - безопасное хранение данных
class DataStorage {
    static setSecureData(key, value) {
        // Никогда не храним чувствительные данные в localStorage
        if (this.isSensitiveData(key)) {
            console.warn(`Attempting to store sensitive data: ${key}`);
            return false;
        }

        try {
            localStorage.setItem(key, JSON.stringify({
                value,
                timestamp: Date.now(),
                checksum: this.generateChecksum(value)
            }));
            return true;
        } catch (error) {
            console.error('Storage error:', error);
            return false;
        }
    }

    static getSecureData(key) {
        try {
            const stored = JSON.parse(localStorage.getItem(key));
            if (!stored) return null;

            // Проверка целостности данных
            if (this.generateChecksum(stored.value) !== stored.checksum) {
                console.warn('Data integrity check failed');
                localStorage.removeItem(key);
                return null;
            }

            // Проверка срока действия (24 часа)
            if (Date.now() - stored.timestamp > 24 * 60 * 60 * 1000) {
                localStorage.removeItem(key);
                return null;
            }

            return stored.value;
        } catch (error) {
            console.error('Storage retrieval error:', error);
            return null;
        }
    }

    static isSensitiveData(key) {
        const sensitiveKeys = ['password', 'token', 'ssn', 'credit-card'];
        return sensitiveKeys.some(sensitive => 
            key.toLowerCase().includes(sensitive)
        );
    }

    static generateChecksum(data) {
        // Простая проверка целостности (в реальном проекте использовать crypto API)
        return btoa(JSON.stringify(data)).slice(0, 10);
    }
}
```

### HTTPS и безопасные заголовки

```javascript
// Проверка HTTPS в production
if (location.protocol !== 'https:' && location.hostname !== 'localhost') {
    location.replace(`https:${location.href.substring(location.protocol.length)}`);
}

// Защита от clickjacking
if (top !== self) {
    top.location = self.location;
}
```

---

## ♿ ДОСТУПНОСТЬ

### WCAG 2.2 AA Стандарты

#### 1. Семантическая разметка:
```html
<!-- ✅ Правильно - семантические элементы и ARIA -->
<nav role="navigation" aria-label="Основная навигация">
    <ul>
        <li><a href="#dashboard" aria-current="page">Главная</a></li>
        <li><a href="#requests">Заявки</a></li>
        <li><a href="#news">Новости</a></li>
    </ul>
</nav>

<main role="main" aria-labelledby="main-heading">
    <h1 id="main-heading">Корпоративный портал Air Astana</h1>
    
    <section aria-labelledby="widgets-heading">
        <h2 id="widgets-heading">Виджеты пользователя</h2>
        
        <div class="widget-card" role="region" aria-labelledby="requests-widget">
            <h3 id="requests-widget">Мои заявки</h3>
            <button 
                type="button"
                aria-expanded="false" 
                aria-controls="requests-content"
                aria-describedby="requests-description"
            >
                Показать заявки
            </button>
            <div id="requests-content" aria-hidden="true">
                <!-- Контент заявок -->
            </div>
            <p id="requests-description" class="sr-only">
                Нажмите для просмотра списка ваших заявок
            </p>
        </div>
    </section>
</main>
```

#### 2. Цветовой контраст:
```css
/* ✅ Правильно - соблюдение контраста 4.5:1 */
:root {
    /* Основные цвета с проверенным контрастом */
    --text-primary: #1E293B;    /* Контраст: 13.8:1 с белым */
    --text-secondary: #64748B;  /* Контраст: 6.4:1 с белым */
    --link-color: #014066;      /* Контраст: 8.2:1 с белым */
    --success-color: #065F46;   /* Контраст: 7.1:1 с белым */
    --error-color: #DC2626;     /* Контраст: 5.9:1 с белым */
}

/* Состояния для интерактивных элементов */
.btn:focus-visible {
    outline: 2px solid var(--link-color);
    outline-offset: 2px;
}

.form-control:focus {
    border-color: var(--link-color);
    box-shadow: 0 0 0 3px rgba(1, 64, 102, 0.1);
}
```

#### 3. Клавиатурная навигация:
```javascript
// ✅ Правильно - управление фокусом
class AccessibilityManager {
    constructor() {
        this.focusTrap = null;
        this.setupKeyboardNavigation();
    }

    setupKeyboardNavigation() {
        document.addEventListener('keydown', (event) => {
            // Escape для закрытия модальных окон
            if (event.key === 'Escape') {
                this.closeActiveModal();
            }

            // Tab navigation для dropdown меню
            if (event.key === 'Tab') {
                this.handleTabNavigation(event);
            }

            // Arrow keys для виджетной навигации
            if (['ArrowUp', 'ArrowDown', 'ArrowLeft', 'ArrowRight'].includes(event.key)) {
                this.handleArrowNavigation(event);
            }
        });
    }

    // Ловушка фокуса для модальных окон
    trapFocus(container) {
        const focusableElements = container.querySelectorAll(
            'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
        );
        
        const firstElement = focusableElements[0];
        const lastElement = focusableElements[focusableElements.length - 1];

        container.addEventListener('keydown', (event) => {
            if (event.key === 'Tab') {
                if (event.shiftKey) {
                    if (document.activeElement === firstElement) {
                        lastElement.focus();
                        event.preventDefault();
                    }
                } else {
                    if (document.activeElement === lastElement) {
                        firstElement.focus();
                        event.preventDefault();
                    }
                }
            }
        });

        // Фокус на первый элемент при открытии
        firstElement.focus();
    }

    // Объявления для скрин-ридеров
    announce(message, priority = 'polite') {
        const announcement = document.createElement('div');
        announcement.setAttribute('aria-live', priority);
        announcement.setAttribute('aria-atomic', 'true');
        announcement.className = 'sr-only';
        announcement.textContent = message;
        
        document.body.appendChild(announcement);
        
        // Удаляем через 1 секунду
        setTimeout(() => {
            document.body.removeChild(announcement);
        }, 1000);
    }
}
```

#### 4. Адаптация для различных потребностей:
```css
/* Поддержка prefers-reduced-motion */
@media (prefers-reduced-motion: reduce) {
    *,
    *::before,
    *::after {
        animation-duration: 0.01ms !important;
        animation-iteration-count: 1 !important;
        transition-duration: 0.01ms !important;
    }
}

/* Поддержка высокого контраста */
@media (prefers-contrast: high) {
    :root {
        --text-primary: #000000;
        --background-primary: #FFFFFF;
        --border-color: #000000;
    }
    
    .widget-card {
        border: 2px solid var(--border-color);
    }
}

/* Поддержка крупного шрифта */
@media (min-resolution: 144dpi) {
    body {
        font-size: 1.1rem;
    }
    
    .btn {
        min-height: 48px;
        min-width: 48px;
    }
}

/* Скрытые элементы для скрин-ридеров */
.sr-only {
    position: absolute;
    width: 1px;
    height: 1px;
    padding: 0;
    margin: -1px;
    overflow: hidden;
    clip: rect(0, 0, 0, 0);
    white-space: nowrap;
    border: 0;
}
```

---

## 📚 ДОКУМЕНТИРОВАНИЕ

### Документирование кода

#### 1. JSDoc комментарии:
```javascript
/**
 * Управляет ролями пользователей и видимостью виджетов
 * @class PortalApp
 */
class PortalApp {
    /**
     * Создает экземпляр приложения
     * @param {Object} config - Конфигурация приложения
     * @param {string} config.containerId - ID контейнера для рендеринга
     * @param {string} [config.defaultRole='employee'] - Роль по умолчанию
     */
    constructor(config = {}) {
        this.containerId = config.containerId || 'app';
        this.currentRole = config.defaultRole || 'employee';
        this.widgets = new Map();
    }

    /**
     * Обновляет роль пользователя и интерфейс
     * @param {string} newRole - Новая роль пользователя
     * @param {Object} [options] - Дополнительные параметры
     * @param {boolean} [options.saveToStorage=true] - Сохранять ли в localStorage
     * @throws {Error} Если роль недействительна
     * @returns {Promise<void>}
     * 
     * @example
     * // Смена роли на менеджера
     * await app.updateRole('manager');
     * 
     * @example  
     * // Смена роли без сохранения
     * await app.updateRole('guest', { saveToStorage: false });
     */
    async updateRole(newRole, options = {}) {
        if (!this.isValidRole(newRole)) {
            throw new Error(`Недействительная роль: ${newRole}`);
        }

        this.currentRole = newRole;
        
        if (options.saveToStorage !== false) {
            localStorage.setItem('userRole', newRole);
        }

        await this.updateInterface();
        this.emit('roleChanged', { oldRole: this.currentRole, newRole });
    }
}
```

#### 2. CSS комментарии:
```css
/**
 * Виджеты - переисользуемые компоненты интерфейса
 * =====================================================
 * 
 * Базовый класс .widget-card используется для всех виджетов.
 * Модификаторы добавляют специфические стили:
 * 
 * .widget-card--highlighted - Подсвеченный виджет (важные уведомления)
 * .widget-card--compact     - Компактная версия для мобильных устройств
 * .widget-card--loading     - Состояние загрузки данных
 * 
 * @example
 * <div class="widget-card widget-card--highlighted">
 *   <h3>Важное уведомление</h3>
 * </div>
 */
.widget-card {
    /* Layout */
    display: flex;
    flex-direction: column;
    
    /* Visual */
    background: var(--surface-color);
    border-radius: var(--border-radius-md);
    box-shadow: var(--shadow-sm);
    
    /* Spacing */
    padding: var(--space-lg);
    margin-bottom: var(--space-md);
    
    /* Interaction */
    transition: box-shadow 0.2s ease, transform 0.2s ease;
    cursor: pointer;
}

/* Hover состояние для лучшего UX */
.widget-card:hover {
    box-shadow: var(--shadow-md);
    transform: translateY(-1px);
}

/**
 * Модификатор для выделения важных виджетов
 * Использует золотой акцентный цвет Air Astana
 */
.widget-card--highlighted {
    border-left: 4px solid var(--accent-gold);
    background: linear-gradient(135deg, var(--surface-color) 0%, rgba(164, 140, 100, 0.05) 100%);
}
```

### README и документация проекта

#### Структура документации:
```
docs/
├── README.md                 # Основная документация
├── DEVELOPMENT_RULES.md      # Этот файл - правила разработки
├── DEPLOYMENT.md            # Инструкции по развертыванию
├── API.md                   # Документация API
├── COMPONENTS.md            # Документация компонентов
├── TROUBLESHOOTING.md       # Решение проблем
└── CHANGELOG.md             # История изменений
```

### Комментарии в HTML:
```html
<!-- Основная навигация портала -->
<nav class="sidebar" role="navigation" aria-label="Основная навигация">
    <!-- Логотип и брендинг -->
    <div class="sidebar-header">
        <img src="unnamed.png" alt="Air Astana" class="logo">
    </div>
    
    <!-- 
        Переключатель ролей
        Доступные роли: guest, employee, manager, former-employee
        Изменение роли обновляет видимость виджетов через JavaScript
    -->
    <div class="role-selector">
        <label for="role-selector">Роль:</label>
        <select id="role-selector" aria-describedby="role-help">
            <option value="guest">Гость</option>
            <option value="employee" selected>Сотрудник</option>
            <option value="manager">Руководитель</option>
            <option value="former-employee">Бывший сотрудник</option>
        </select>
        <div id="role-help" class="help-text">
            Выберите роль для тестирования различных уровней доступа
        </div>
    </div>
</nav>
```

---

## 🔄 ПРОЦЕСС РАЗРАБОТКИ

### Workflow разработчика

#### 1. Планирование задачи (Planning):
```markdown
## Описание задачи
Добавить систему уведомлений для информирования пользователей о статусе заявок

## Приоритет: Высокий
## Время выполнения: 3 дня  
## Ответственный: [Имя разработчика]

## Функциональные требования:
- [ ] Показывать уведомления при изменении статуса заявки
- [ ] Поддерживать 4 типа уведомлений (успех, предупреждение, ошибка, информация)
- [ ] Автоматически скрывать уведомления через 5 секунд
- [ ] Предусмотреть ручное закрытие уведомлений
- [ ] Адаптивный дизайн для мобильных устройств

## Технические требования:
- [ ] Использовать CSS анимации для появления/скрытия
- [ ] Обеспечить доступность (ARIA attributes)
- [ ] Поддержка keyboard navigation
- [ ] Покрытие тестами 85%+

## Definition of Done:
- [ ] Код соответствует стандартам проекта
- [ ] Добавлены unit тесты
- [ ] Добавлены интеграционные тесты
- [ ] Обновлена документация
- [ ] Code review пройден
- [ ] Проверено на мобильных устройствах
- [ ] Тестирование доступности пройдено
```

#### 2. Создание ветки и разработка:
```bash
# Создание feature ветки
git checkout develop
git pull origin develop
git checkout -b feature/notification-system

# Разработка с частыми коммитами
git add src/components/Notification.js
git commit -m "feat(notifications): add basic notification component structure"

git add src/styles/notifications.css  
git commit -m "style(notifications): add notification component styles with animations"

git add tests/components/Notification.test.js
git commit -m "test(notifications): add unit tests for notification component"

# Пуш для backup и раннего feedback
git push origin feature/notification-system
```

#### 3. Code Review процесс:
```markdown
## Pull Request: Система уведомлений

### Описание изменений
Добавлена система уведомлений для информирования пользователей о статусе заявок.

### Ключевые изменения
- ✨ Новый компонент `NotificationManager` для управления уведомлениями
- 🎨 CSS анимации для плавного появления/скрытия уведомлений  
- ♿ Полная поддержка accessibility с ARIA атрибутами
- 📱 Адаптивный дизайн для мобильных устройств
- ✅ Покрытие тестами 87%

### Как тестировать
1. Откройте страницу заявок
2. Измените статус любой заявки
3. Проверьте появление соответствующего уведомления
4. Убедитесь в автоматическом скрытии через 5 секунд
5. Протестируйте клавиатурную навигацию (Tab, Enter, Escape)

### Скриншоты/GIF
[Приложить визуальные материалы]

### Чек-лист автора
- [x] Код следует стилю проекта
- [x] Добавлены/обновлены тесты (87% coverage)
- [x] Все тесты проходят
- [x] Документация обновлена
- [x] Проверено на разных устройствах
- [x] Accessibility протестировано
- [x] Performance профилировано

### Чек-лист для ревьюера
- [ ] Архитектура решения подходящая
- [ ] Код читаемый и поддерживаемый
- [ ] Тесты покрывают основные сценарии
- [ ] Нет очевидных проблем с производительностью
- [ ] UI/UX соответствует дизайн-системе
- [ ] Accessibility требования соблюдены
```

#### 4. Процедура Code Review:

**Автор PR:**
- Создает подробное описание изменений
- Самостоятельно проверяет код перед отправкой на ревью
- Отвечает на комментарии в течение рабочего дня
- Вносит исправления по результатам ревью

**Ревьюер:**
- Проводит ревью в течение 24 часов
- Фокусируется на архитектуре, читаемости, тестах
- Оставляет конструктивные комментарии
- Тестирует функциональность локально

```javascript
// ❌ Плохой комментарий в ревью
"Этот код плохой, переделай"

// ✅ Хороший комментарий в ревью  
"Рассмотрите использование Map вместо Object для хранения уведомлений,
так как это даст лучшую производительность при частых добавлениях/удалениях.
Также это упростит итерацию по уведомлениям.

Пример:
```javascript
class NotificationManager {
  constructor() {
    this.notifications = new Map(); // Вместо {}
  }
}
```"
```

### Релизный процесс

#### 1. Подготовка релиза:
```bash
# Создание release ветки от develop
git checkout develop
git pull origin develop
git checkout -b release/v1.6.0

# Обновление версии в package.json
npm version minor

# Финальное тестирование и фиксы
git commit -m "chore(release): prepare v1.6.0 release"
git push origin release/v1.6.0
```

#### 2. Merge в main и develop:
```bash
# Merge в main (production)
git checkout main
git merge release/v1.6.0
git tag -a v1.6.0 -m "Release v1.6.0: notification system and performance improvements"
git push origin main --tags

# Merge обратно в develop
git checkout develop  
git merge release/v1.6.0
git push origin develop

# Удаление release ветки
git branch -d release/v1.6.0
git push origin --delete release/v1.6.0
```

#### 3. CHANGELOG.md обновление:
```markdown
# Changelog

## [1.6.0] - 2025-08-13

### Добавлено
- ✨ Система уведомлений для статусов заявок
- 📱 Улучшена адаптивность для мобильных устройств
- ♿ Полная поддержка WCAG 2.2 AA стандартов

### Изменено
- 🎨 Обновлен дизайн виджетов согласно новому брендингу
- ⚡ Улучшена производительность загрузки страницы на 23%
- 🔧 Оптимизированы CSS анимации

### Исправлено
- 🐛 Исправлена ошибка с отображением виджетов для бывших сотрудников
- 🐛 Решена проблема с выравниванием элементов в популярных ссылках
- 🐛 Исправлена клавиатурная навигация в модальных окнах

### Технические изменения
- 📦 Обновлены зависимости до последних версий
- 🧪 Увеличено покрытие тестами до 89%
- 📚 Обновлена техническая документация
```

---

## 🛠️ ИНСТРУМЕНТЫ РАЗРАБОТКИ

### Обязательные инструменты

#### 1. VS Code с расширениями:
```json
// .vscode/extensions.json
{
    "recommendations": [
        "esbenp.prettier-vscode",
        "dbaeumer.vscode-eslint", 
        "bradlc.vscode-tailwindcss",
        "ms-vscode.vscode-typescript-next",
        "formulahendry.auto-rename-tag",
        "christian-kohler.path-intellisense",
        "ms-vscode.vscode-json",
        "redhat.vscode-yaml",
        "streetsidesoftware.code-spell-checker"
    ]
}
```

#### 2. VS Code настройки:
```json
// .vscode/settings.json
{
    "editor.formatOnSave": true,
    "editor.codeActionsOnSave": {
        "source.fixAll.eslint": true
    },
    "editor.defaultFormatter": "esbenp.prettier-vscode",
    "files.associations": {
        "*.css": "css"
    },
    "emmet.includeLanguages": {
        "javascript": "javascriptreact"
    },
    "editor.rulers": [80, 120],
    "files.trimTrailingWhitespace": true,
    "files.insertFinalNewline": true
}
```

### Package.json скрипты:
```json
{
  "scripts": {
    "dev": "vite --open",
    "build": "vite build",
    "preview": "vite preview",
    "lint": "eslint src --ext .js,.ts --fix",
    "format": "prettier --write \"src/**/*.{js,ts,css,html}\"",
    "test": "vitest",
    "test:coverage": "vitest --coverage",
    "test:e2e": "playwright test",
    "type-check": "tsc --noEmit",
    "validate": "npm run type-check && npm run lint && npm run test:coverage",
    "prepare": "husky install"
  },
  "husky": {
    "hooks": {
      "pre-commit": "lint-staged",
      "commit-msg": "commitlint -E HUSKY_GIT_PARAMS"
    }
  },
  "lint-staged": {
    "*.{js,ts}": ["eslint --fix", "prettier --write"],
    "*.{css,html}": ["prettier --write"]
  }
}
```

### Инструменты качества кода

#### 1. Husky + lint-staged:
```bash
npm install --save-dev husky lint-staged
npx husky install
npx husky add .husky/pre-commit "npx lint-staged"
```

#### 2. Commitlint настройка:
```javascript
// commitlint.config.js
module.exports = {
  extends: ['@commitlint/config-conventional'],
  rules: {
    'type-enum': [
      2,
      'always',
      [
        'build', 'chore', 'ci', 'docs', 'feat', 'fix',
        'perf', 'refactor', 'revert', 'style', 'test'
      ]
    ],
    'scope-enum': [
      2,
      'always',
      [
        'auth', 'ui', 'api', 'widgets', 'roles', 'booking',
        'notifications', 'performance', 'accessibility', 'docs'
      ]
    ]
  }
};
```

### Continuous Integration

#### GitHub Actions (.github/workflows/ci.yml):
```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main, develop ]

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v4
    
    - name: Setup Node.js
      uses: actions/setup-node@v4
      with:
        node-version: '18'
        cache: 'npm'
    
    - name: Install dependencies
      run: npm ci
    
    - name: Run linter
      run: npm run lint
    
    - name: Run type check
      run: npm run type-check
    
    - name: Run unit tests
      run: npm run test:coverage
    
    - name: Run E2E tests
      run: npm run test:e2e
    
    - name: Upload coverage reports
      uses: codecov/codecov-action@v3
    
  build:
    needs: test
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v4
    
    - name: Setup Node.js
      uses: actions/setup-node@v4
      with:
        node-version: '18'
        cache: 'npm'
    
    - name: Install dependencies
      run: npm ci
    
    - name: Build production
      run: npm run build
    
    - name: Upload build artifacts
      uses: actions/upload-artifact@v3
      with:
        name: dist
        path: dist/

  lighthouse:
    needs: build
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v4
    
    - name: Run Lighthouse CI
      run: |
        npm install -g @lhci/cli@0.12.x
        lhci autorun
```

---

## 📋 ЧЕК-ЛИСТЫ

### Чек-лист перед коммитом:
- [ ] Код прошел локальное тестирование
- [ ] Все тесты проходят успешно  
- [ ] Linting ошибок нет
- [ ] Код отформатирован (Prettier)
- [ ] Добавлены необходимые комментарии
- [ ] Обновлена документация (если нужно)
- [ ] Проверена accessibility
- [ ] Протестировано на мобильных устройствах

### Чек-лист перед Pull Request:
- [ ] Ветка синхронизирована с develop
- [ ] Конфликты разрешены
- [ ] Добавлены/обновлены тесты
- [ ] Coverage не упал ниже порогового значения
- [ ] README.md обновлен (если нужно)
- [ ] CHANGELOG.md обновлен
- [ ] Скриншоты/GIF добавлены в PR
- [ ] Self-review проведен

### Чек-лист перед релизом:
- [ ] Все критические задачи завершены
- [ ] Regression тестирование пройдено
- [ ] Performance тесты пройдены
- [ ] Security scan выполнен
- [ ] Browser compatibility проверена
- [ ] CHANGELOG.md обновлен
- [ ] Версия в package.json обновлена
- [ ] Migration scripts подготовлены (если нужно)
- [ ] Deployment инструкции обновлены

---

## 🚀 РАЗВЕРТЫВАНИЕ И ПРОИЗВОДСТВО

### Окружения

#### 1. Development (Разработка):
- **URL**: `http://localhost:3000`
- **Цель**: Локальная разработка
- **Особенности**: Hot reload, подробное логирование, dev tools

#### 2. Staging (Тестирование):
- **URL**: `https://staging-portal.air-astana.com`
- **Цель**: Финальное тестирование перед продакшном
- **Особенности**: Продакшн-подобная среда, тестовые данные

#### 3. Production (Продакшн):
- **URL**: `https://portal.air-astana.com`
- **Цель**: Рабочая версия для пользователей
- **Особенности**: Оптимизированная сборка, мониторинг, логирование

### Production готовность:

```javascript
// Production конфигурация
const config = {
  // Отключаем console.log в production
  enableLogging: process.env.NODE_ENV !== 'production',
  
  // API endpoints
  apiBaseUrl: process.env.NODE_ENV === 'production' 
    ? 'https://api.air-astana.com' 
    : 'http://localhost:3001',
  
  // Feature flags
  features: {
    enableNotifications: true,
    enableAdvancedAnalytics: process.env.NODE_ENV === 'production',
    enableBetaFeatures: false
  },
  
  // Performance настройки
  performance: {
    enableServiceWorker: true,
    enableLazyLoading: true,
    enableImageOptimization: true
  }
};
```

---

## ⚠️ ВАЖНЫЕ НАПОМИНАНИЯ

### Что НИКОГДА нельзя делать:
- ❌ Коммитить секретные ключи или пароли
- ❌ Пушить напрямую в main ветку
- ❌ Игнорировать failing tests
- ❌ Использовать `any` тип в TypeScript
- ❌ Оставлять `console.log` в продакшне  
- ❌ Пропускать code review
- ❌ Нарушать принципы accessibility
- ❌ Игнорировать performance метрики

### Что ВСЕГДА нужно делать:
- ✅ Писать тесты для новой функциональности
- ✅ Обновлять документацию
- ✅ Следовать conventional commits
- ✅ Проверять accessibility
- ✅ Тестировать на мобильных устройствах
- ✅ Проводить self-review перед PR
- ✅ Отвечать на code review в течение дня
- ✅ Держать PR маленькими (< 200 строк)

---

## 📞 КОНТАКТЫ И РЕСУРСЫ

### Команда разработки:
- **Tech Lead**: [Имя] - [email] - [Slack/Teams]
- **Senior Developer**: [Имя] - [email] - [Slack/Teams]  
- **QA Engineer**: [Имя] - [email] - [Slack/Teams]
- **UX/UI Designer**: [Имя] - [email] - [Slack/Teams]

### Полезные ссылки:
- 📖 **Confluence**: Техническая документация
- 🎯 **Jira**: Управление задачами
- 💬 **Slack**: #air-astana-portal канал
- 🔧 **GitHub**: Репозиторий проекта
- 📊 **Grafana**: Мониторинг производительности

### Поддержка:
- **Вопросы по коду**: #dev-help канал в Slack
- **Проблемы с инфраструктурой**: #devops-support
- **UX/UI вопросы**: #design-system
- **Срочные проблемы**: Звонить Tech Lead

---

## 📝 ИСТОРИЯ ВЕРСИЙ

- **v1.0** - 13.08.2025 - Первая версия правил разработки
- **v1.1** - [Дата] - Добавлены правила accessibility
- **v1.2** - [Дата] - Обновлены стандарты тестирования

---

**© 2025 Air Astana. Все права защищены.**

> Эти правила являются живым документом и должны регулярно обновляться в соответствии с изменениями в технологиях и лучших практиках индустрии.