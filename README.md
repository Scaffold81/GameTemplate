# 🎮 Unity Game Template

Современный, масштабируемый шаблон Unity проекта с архитектурой на основе сервисов, реактивного программирования и dependency injection.

## 📋 Оглавление

- [Стек технологий](#-стек-технологий)
- [Архитектура проекта](#-архитектура-проекта)
- [Структура проекта](#-структура-проекта)
- [Основные сервисы](#-основные-сервисы)
- [Конфигурация](#-конфигурация)
- [Dependency Injection](#-dependency-injection)
- [Примеры использования](#-примеры-использования)
- [Схема архитектуры](#-схема-архитектуры)

## 🛠️ Стек технологий

### Основные пакеты
- **Unity 2023.3+** - игровой движок
- **Zenject** - Dependency Injection контейнер
- **UniTask** - асинхронное программирование для Unity
- **R3** - реактивное программирование (ReactiveX для Unity)
- **DOTween** - система анимаций и твининга
- **Unity Localization Package** - многоязычная поддержка
- **Universal Render Pipeline (URP)** - современный рендер пайплайн
- **Input System** - новая система ввода Unity

### Дополнительные библиотеки
- **Newtonsoft.Json** - JSON сериализация
- **ObservableCollections** - реактивные коллекции
- **NuGet for Unity** - управление пакетами

## 🏗️ Архитектура проекта

### Основные принципы
- **Service Layer Architecture** - модульная архитектура на основе сервисов
- **Dependency Injection** - инверсия управления через Zenject
- **Interface-Based Design** - программирование против интерфейсов
- **Reactive Programming** - реактивное программирование через R3
- **Configuration-Driven** - настройка через ScriptableObject

### Паттерны проектирования
- **Service Locator** - централизованный доступ к сервисам
- **Observer Pattern** - через реактивные свойства
- **Factory Pattern** - GameFactory для создания объектов
- **Object Pooling** - для оптимизации производительности
- **Repository Pattern** - для работы с конфигурациями

## 📁 Структура проекта

```
Assets/Project/
├── Scripts/
│   ├── Core/                      # Основная логика игры
│   │   ├── Services/              # Сервисный слой
│   │   │   ├── Audio/             # Аудио сервис
│   │   │   ├── Localization/      # Локализация
│   │   │   ├── ObjectPool/        # Пулинг объектов
│   │   │   ├── Save/              # Сохранение данных
│   │   │   ├── Scene/             # Управление сценами
│   │   │   ├── Settings/          # Настройки игры
│   │   │   ├── UI/                # UI управление
│   │   │   ├── PlayerData/        # Данные игрока
│   │   │   └── Factory/           # Фабрика объектов
│   │   ├── Config/                # ScriptableObject конфиги
│   │   │   ├── Audio/             # Аудио конфигурация
│   │   │   └── Localization/      # Локализация конфиги
│   │   ├── Installers/            # DI инсталлеры
│   │   ├── Controllers/           # Контроллеры
│   │   └── Enums/                 # Перечисления
│   └── UI/                        # UI компоненты
│       └── Base/                  # Базовые UI классы
├── Configs/                       # Asset файлы конфигураций
├── Scenes/                        # Игровые сцены
├── Prefabs/                       # Префабы
├── Audio/                         # Аудио ресурсы
├── Art/                           # Графические ресурсы
└── Resources/                     # Ресурсы Unity
```

## 🔧 Основные сервисы

### AudioService
**Файлы:** `IAudioService.cs`, `AudioService.cs`

Комплексное управление аудиосистемой игры.

**Возможности:**
- Управление музыкой с fade переходами
- Звуковые эффекты с позиционированием
- UI звуки
- Объектный пулинг аудио источников
- Реактивные настройки громкости
- Интеграция с Audio Mixer

```csharp
// Основные методы
void PlayMusic(AudioClip clip, bool loop = true, float fadeTime = 1f);
AudioSource PlaySFX(AudioClip clip, float volume = 1f, float pitch = 1f);
void PlayUISound(AudioClip clip, float volume = 1f);
void SetMasterVolume(float volume);
```

### LocalizationService
**Файлы:** `ILocalizationService.cs`, `UnityLocalizationService.cs`

Многоязычная поддержка на базе Unity Localization Package.

**Возможности:**
- Автоопределение системного языка
- Реактивное отслеживание смены языков
- Fallback на английский язык
- Интеграция с Unity Addressables

```csharp
// Основные методы
void ChangeLanguageTo(SystemLanguage language);
string Localize(string id);
ReadOnlyReactiveProperty<SystemLanguage> CurrentLanguage { get; }
```

### ObjectPoolService
**Файлы:** `IObjectPoolService.cs`, `ObjectPoolService.cs`, `ObjectPool.cs`

Эффективное управление памятью через пулинг объектов.

**Возможности:**
- Generic пулинг для любых Component
- Автоматическое управление жизненным циклом
- Статистика использования пулов
- События создания/возврата объектов

```csharp
// Основные методы
void CreatePool<T>(string poolName, T prefab, int initialSize, int maxSize = 100);
T Get<T>(string poolName);
void Return<T>(T obj);
Dictionary<string, (int active, int inactive, int total)> GetPoolStats();
```

### SaveService
**Файлы:** `ISaveService.cs`, `SaveService.cs`

Система сохранения с поддержкой слотов и JSON сериализации.

**Возможности:**
- Множественные слоты сохранения
- JSON сериализация объектов
- Метаданные слотов
- Управление активным слотом

```csharp
// Основные методы
void Save(string key, string value);
string Load(string key);
void SaveJson(string key, object data);
T LoadJson<T>(string key);
void CreateSlot(int slotId, string slotName = \"\");
```

### SettingsService
**Файлы:** `ISettingsService.cs`, `SettingsService.cs`

Централизованное управление настройками игры.

**Возможности:**
- Реактивные настройки через ReactiveProperty
- Категоризация настроек (Audio, Graphics, Gameplay, System)
- Автоматическое сохранение
- Generic методы для кастомных настроек
- Сброс к дефолтным значениям

```csharp
// Основные свойства
ReactiveProperty<float> MasterVolume { get; }
ReactiveProperty<int> GraphicsQuality { get; }
ReactiveProperty<SystemLanguage> Language { get; }

// Основные методы
T GetSetting<T>(string key, T defaultValue = default);
void SetSetting<T>(string key, T value);
void ResetToDefaults();
```

### SceneManagerService
**Файлы:** `ISceneManagerService.cs`, `SceneManagerService.cs`

Управление загрузкой и переключением сцен.

```csharp
// Основные методы
void LoadSceneAsync(SceneId scene);
SceneId TargetSceneId { get; }
```

### PlayerDataService
**Файлы:** `IPlayerDataService.cs`, `PlayerDataService.cs`

Управление данными игрока.

### UIPageService
**Файлы:** `IUIPageService.cs`, `UIPageService.cs`

Управление UI страницами и переходами.

### GameFactory
**Файлы:** `IGameFactory.cs`, `GameFactory.cs`

Фабрика для создания игровых объектов.

## ⚙️ Конфигурация

### AudioConfig
**Файл:** `AudioConfig.cs`

ScriptableObject для настройки аудиосистемы.

**Содержит:**
- Все аудиоклипы игры с метаданными
- Audio Mixer настройки
- Дефолтные значения громкости
- Система поиска клипов по ID, типу, категории

```csharp
// Основные методы
AudioClip GetAudioClip(string id);
List<AudioClipData> GetAudioClipsByType(AudioType audioType);
AudioClip GetRandomAudioClip(AudioType audioType, string category = \"\");
```

### AudioClipData
**Файл:** `AudioClipData.cs`

Структура данных для аудиоклипов с метаданными.

## 🔌 Dependency Injection

### Installers

#### ProjectServiceInstaller
**Файл:** `ProjectServiceInstaller.cs`

Главный инсталлер сервисов проекта.

```csharp
// Регистрируемые сервисы
Container.Bind<ISaveService>().To<SaveService>().AsSingle();
Container.Bind<IObjectPoolService>().To<ObjectPoolService>().AsSingle();
Container.Bind<ISettingsService>().To<SettingsService>().AsSingle();
Container.Bind<IAudioService>().To<AudioService>().AsSingle().NonLazy();
Container.Bind<ILocalizationService>().To<UnityLocalizationService>().AsSingle();
// ... другие сервисы
```

#### GlobalConfigInstaller
**Файл:** `GlobalConfigInstaller.cs`

Инсталлер конфигураций и их репозиториев.

```csharp
// Регистрируемые конфиги
Container.Bind<AudioConfig>().FromInstance(audioConfig).AsSingle();
Container.Bind<IAudioConfigRepository>().To<AudioConfigRepository>().AsSingle();
```

## 🎨 UI Система

### PageBase
**Файл:** `PageBase.cs`

Базовый класс для всех UI страниц с анимациями.

**Возможности:**
- DOTween анимации появления/скрытия
- Реактивное состояние видимости
- Управление CanvasGroup

```csharp
// Основные методы
void Show(float showTime = 0.1f);
void Hide(float hideTime = 0.1f);
void ShowAsLastSibling(float showTime = 0.1f);
```

## 📖 Примеры использования

### Работа с AudioService

```csharp
public class GameController : MonoBehaviour
{
    [Inject] private IAudioService audioService;
    
    void Start()
    {
        // Воспроизведение музыки с затуханием
        audioService.PlayMenuMusic(fadeTime: 2f);
        
        // Звуковой эффект
        audioService.PlaySFX(explosionClip, volume: 0.8f);
        
        // UI звук
        audioService.PlayUISound(buttonClickClip);
        
        // Подписка на изменения громкости
        audioService.OnMasterVolumeChanged
            .Subscribe(volume => Debug.Log($\"Master volume: {volume}\"));
    }
}
```

### Работа с SettingsService

```csharp
public class SettingsController : MonoBehaviour
{
    [Inject] private ISettingsService settingsService;
    [Inject] private IAudioService audioService;
    
    void Start()
    {
        // Синхронизация настроек аудио
        settingsService.MasterVolume
            .Subscribe(volume => audioService.SetMasterVolume(volume));
            
        // Изменение настроек
        settingsService.GraphicsQuality.Value = 3; // High quality
        settingsService.Language.Value = SystemLanguage.Russian;
        
        // Кастомные настройки
        settingsService.SetSetting(\"MyCustomSetting\", 42);
        var value = settingsService.GetSetting<int>(\"MyCustomSetting\", 0);
        
        // Сброс настроек
        settingsService.ResetCategory(\"audio\");
    }
}
```

### Работа с ObjectPoolService

```csharp
public class BulletController : MonoBehaviour
{
    [Inject] private IObjectPoolService poolService;
    
    void Start()
    {
        // Создание пула пуль
        poolService.CreatePool<Bullet>(\"BulletPool\", bulletPrefab, 50, 200);
    }
    
    void FireBullet()
    {
        // Получение пули из пула
        var bullet = poolService.Get<Bullet>(\"BulletPool\", firePoint.position, firePoint.rotation);
        
        // Настройка пули
        bullet.Initialize(damage, speed);
        
        // Автоматический возврат в пул через время
        StartCoroutine(ReturnBulletAfterTime(bullet, 5f));
    }
    
    IEnumerator ReturnBulletAfterTime(Bullet bullet, float time)
    {
        yield return new WaitForSeconds(time);
        poolService.Return(bullet); // Автоопределение пула
    }
}
```

### Работа с SaveService

```csharp
public class GameDataManager : MonoBehaviour
{
    [Inject] private ISaveService saveService;
    
    void SavePlayerProgress()
    {
        // Простое сохранение
        saveService.Save(\"PlayerLevel\", \"10\");
        saveService.Save(\"PlayerName\", \"John\");
        
        // JSON сохранение объекта
        var playerData = new PlayerData 
        { 
            level = 10, 
            experience = 1500,
            inventory = new List<string> { \"sword\", \"potion\" }
        };
        saveService.SaveJson(\"PlayerData\", playerData);
        
        // Работа со слотами
        saveService.CreateSlot(1, \"Main Save\");
        saveService.SaveJson(\"PlayerData\", playerData, 1);
    }
    
    void LoadPlayerProgress()
    {
        // Простая загрузка
        var level = saveService.Load(\"PlayerLevel\");
        
        // JSON загрузка объекта
        var playerData = saveService.LoadJson<PlayerData>(\"PlayerData\");
        
        // Загрузка из конкретного слота
        var slotData = saveService.LoadJson<PlayerData>(\"PlayerData\", 1);
    }
}
```

### Работа с LocalizationService

```csharp
public class LocalizationController : MonoBehaviour
{
    [Inject] private ILocalizationService localizationService;
    
    void Start()
    {
        // Подписка на смену языка
        localizationService.CurrentLanguage
            .Subscribe(language => Debug.Log($\"Language changed to: {language}\"));
            
        // Смена языка
        localizationService.ChangeLanguageTo(SystemLanguage.Russian);
        
        // Локализация текста
        var localizedText = localizationService.Localize(\"menu.start_game\");
        
        // Получение доступных языков
        var availableLanguages = localizationService.Languages;
    }
}
```

## 🗺️ Схема архитектуры

```
┌─────────────────────────────────────────────────────────────────┐
│                        UNITY GAME TEMPLATE                      │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   UI LAYER      │    │  GAME LAYER     │    │  DATA LAYER     │
│                 │    │                 │    │                 │
│ ┌─────────────┐ │    │ ┌─────────────┐ │    │ ┌─────────────┐ │
│ │  PageBase   │ │    │ │Controllers  │ │    │ │ScriptableO  │ │
│ │  UI Pages   │ │    │ │Game Logic   │ │    │ │Configs      │ │
│ │  Widgets    │ │    │ │Entities     │ │    │ │Assets       │ │
│ └─────────────┘ │    │ └─────────────┘ │    │ └─────────────┘ │
└─────────┬───────┘    └─────────┬───────┘    └─────────┬───────┘
          │                      │                      │
          └──────────────────────┼──────────────────────┘
                                 │
┌─────────────────────────────────┼─────────────────────────────────┐
│                       SERVICE LAYER                              │
│                                 │                                 │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐              │
│  │AudioService │  │SettingsServ│  │ObjectPoolSe │              │
│  │- Music      │  │- Graphics   │  │- Pooling    │              │
│  │- SFX        │  │- Audio      │  │- Lifecycle  │              │
│  │- UI Sounds  │  │- Gameplay   │  │- Statistics │              │
│  └─────────────┘  └─────────────┘  └─────────────┘              │
│                                                                  │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐              │
│  │LocalizationS│  │SaveService  │  │SceneManager │              │
│  │- Languages  │  │- JSON Data  │  │- Loading    │              │
│  │- Reactive   │  │- Slots      │  │- Transitions│              │
│  │- Unity L10n │  │- Metadata   │  │- Async      │              │
│  └─────────────┘  └─────────────┘  └─────────────┘              │
│                                                                  │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐              │
│  │PlayerDataSe │  │UIPageService│  │GameFactory  │              │
│  │- Profile    │  │- Navigation │  │- Prefabs    │              │
│  │- Progress   │  │- Animations │  │- Pooling    │              │
│  │- Stats      │  │- State      │  │- DI Inject  │              │
│  └─────────────┘  └─────────────┘  └─────────────┘              │
└─────────────────────────────────────────────────────────────────┘
                                 │
┌─────────────────────────────────┼─────────────────────────────────┐
│                    DEPENDENCY INJECTION                          │
│                          (ZENJECT)                               │
│                                 │                                 │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐  │
│  │ProjectService   │  │GlobalConfig     │  │LocalConfigs     │  │
│  │Installer        │  │Installer        │  │Installer        │  │
│  │                 │  │                 │  │                 │  │
│  │- Core Services  │  │- ScriptableObj  │  │- Scene Specific │  │
│  │- Singletons     │  │- Repositories   │  │- Temp Services  │  │
│  │- Interfaces     │  │- Global Config  │  │- Local Data     │  │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                                 │
┌─────────────────────────────────┼─────────────────────────────────┐
│                    REACTIVE LAYER (R3)                           │
│                                 │                                 │
│         ReactiveProperty<T> ←→ Observable<T> ←→ Events           │
│                                 │                                 │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │              DATA FLOW & EVENT SYSTEM                      │ │
│  │                                                             │ │
│  │  Settings Change → Audio Update → UI Refresh               │ │
│  │  Language Change → Text Update → Layout Adjust             │ │
│  │  Save Data → Validation → Storage → Confirmation           │ │
│  └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                      EXTERNAL INTEGRATIONS                      │
│                                                                 │
│  Unity Packages:        Libraries:           Tools:            │
│  ├─ Localization       ├─ Newtonsoft.Json   ├─ DOTween        │
│  ├─ Input System       ├─ R3 Reactive       ├─ NuGet          │
│  ├─ URP                ├─ ObservableColls   ├─ Addressables   │
│  ├─ Addressables       ├─ UniTask           └─ Analytics      │
│  └─ Audio Mixer        └─ Zenject                             │
└─────────────────────────────────────────────────────────────────┘
```

## 🚀 Преимущества архитектуры

- **🔧 Модульность** - четкое разделение ответственности
- **🧪 Тестируемость** - все зависимости инжектируются через интерфейсы  
- **📈 Масштабируемость** - легко добавлять новые сервисы
- **⚡ Производительность** - оптимизации через пулинг и реактивность
- **🛠️ Maintainability** - хорошо документированный код
- **🌍 Локализация** - готовая многоязычная поддержка
- **⚙️ Конфигурируемость** - настройка через ScriptableObject
- **🔄 Реактивность** - автоматические обновления UI и состояний

---

## 📞 Контакты

Проект создан как современный шаблон для разработки Unity игр с фокусом на архитектуру, производительность и расширяемость.
