# 📝 Конспект: Expo (StickerSmash)

> Учебное пособие React Native + Expo. Все 8 глав + учебные ресурсы.

---

# Глава 1. Создание первого приложения

> Цель: создать новый проект Expo с нуля и запустить его на Android, iOS и в вебе,
> используя единую кодовую базу.

## 0. Предварительные требования

- Знание основ **TypeScript** (типизация над JavaScript) и **React** (библиотека
  для построения интерфейсов из компонентов)
- Установленные **Node.js** (LTS-версия) и npm
- Редактор кода — рекомендуется **VS Code**
- Терминал (командная строка)
- Приложение **Expo Go** на смартфоне (Android — Google Play, iOS — App Store)

> 💡 **Expo** — набор инструментов и сервисов над React Native: готовая сборка,
> библиотеки (Expo SDK), облачные сервисы. Избавляет от ручной настройки
> Xcode/Android Studio.

## 1. Инициализация проекта

`create-expo-app` — официальный CLI-инструмент для создания нового проекта
React Native/Expo:

```bash
npx create-expo-app@latest StickerSmash
# при вопросе выбрать: Latest (SDK 58)
cd StickerSmash
```

**Что делает команда:**
1. Создаёт директорию `StickerSmash` со всем кодом проекта.
2. Устанавливает зависимости (`node_modules`) по шаблону по умолчанию.
3. Настраивает TypeScript, Expo Router и Expo UI.

**Шаблон по умолчанию включает:**
- Заготовочный код (boilerplate) с примерами экранов
- **Expo Router** — файловую навигацию (каждый файл в `app/` = отдельный экран)
- **Expo UI** — нативные компоненты: на Android Material 3, на iOS — стиль SwiftUI
- Совместимость с **Expo Go** — приложением для быстрого тестирования без сборки

> ⚠️ SDK (Software Development Kit) — версия набора библиотек Expo.
> Новые проекты всегда создают на последней (Latest) версии.

## 2. Загрузка ресурсов

1. Скачать архив ресурсов со страницы урока.
2. Распаковать и **заменить стандартные** файлы в каталоге `assets/images`.
3. Открыть проект в редакторе кода (VS Code).

> 📁 `assets/` — каталог статических файлов: изображения, шрифты, иконки
> приложения и экрана загрузки (splash screen).

## 3. Сброс шаблонного кода (reset-project)

Урок учит строить приложение **с нуля**, поэтому шаблонные экраны удаляются:

```bash
npm run reset-project
```

**Что делает скрипт:**
- Спрашивает: переместить существующие файлы в каталог-пример или удалить?
  → нажимаем **Enter** (переместить — файлы не теряются).
- Прежние каталоги `components`, `constants`, `hooks` из `src` и каталог
  `scripts` переносятся в `example/`.
- В рабочей директории `src/app` остаются только два файла:
  - `index.tsx` — главный экран (открывается по адресу `/`)
  - `_layout.tsx` — общий каркас (layout) для всех экранов

> 📌 Свои каталоги и компоненты будем создавать по ходу работы.

## 4. Запуск приложения

```bash
npx expo start
```

**Что происходит после запуска:**
- Поднимается **сервер разработки** (Metro bundler) — он отдаёт код приложению.
- В терминале печатается **QR-код** и список команд-клавиш.
- Приложение на телефоне загружает код с сервера и **живо обновляется**
  при каждом сохранении файла (hot reload).

**Способы открыть приложение:**

| Платформа | Как открыть |
|---|---|
| Android | Expo Go → кнопка «Сканировать QR-код» |
| iOS | стандартное приложение камеры → уведомление откроет Expo Go |
| Веб | нажать **W** в терминале → откроется браузер по умолчанию |
| Эмулятор Android | клавиша **A** (нужен Android Studio) |
| iOS Simulator | клавиша **I** (только macOS) |

**Условия работы:**
- Телефон и компьютер должны быть в **одной Wi-Fi сети**.
- ⚠️ На физическом iPhone Expo Go открывает проект, только если Expo CLI
  и Expo Go авторизованы под **одной учётной записью Expo**.
  Решение: `npx expo login` на компьютере + войти в Expo Go под той же записью.

## 5. Редактирование главного экрана

Файл `src/app/index.tsx` определяет **первый экран** приложения.

**Базовые компоненты React Native:**
- `View` — контейнер-блок, аналог `<div>` в вебе
- `Text` — текст; в RN любой текст выводится **только** внутри `<Text>`

**Ключевая идея стилизации:** стили — это **объекты JavaScript**, а не CSS-файлы.
Свойства пишутся в camelCase (`backgroundColor` вместо `background-color`),
но по смыслу многие совпадают с CSS. Почти каждый компонент принимает
проп `style`.

### Задание — три изменения в `index.tsx`:

1. В `styles.container` добавить `backgroundColor: '#25292e'` — тёмный фон.
2. Заменить текст по умолчанию на **«Главный экран»**.
3. Добавить новый стиль `styles.text` с `color: '#fff'` и передать его в `<Text>`.

```tsx
import { Text, View, StyleSheet } from 'react-native';

export default function Index() {
  return (
    <View style={styles.container}>
      <Text style={styles.text}>Главный экран</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,                    // занять всю высоту экрана
    backgroundColor: '#25292e', // тёмный фон
    alignItems: 'center',       // по центру горизонтали
    justifyContent: 'center',   // по центру вертикали
  },
  text: {
    color: '#fff',              // белый текст
  },
});
```

**Разбор стилей:**
- `flex: 1` — контейнер растягивается на всё доступное место
  (по умолчанию направление — сверху вниз, `column`)
- `alignItems` и `justifyContent` — центрирование по двум осям Flexbox
- `StyleSheet.create` — helper: даёт автодополнение и проверку имён свойств

### Форматы цветов в React Native

- **hex-триплеты**: `#fff`, `#25292e` (с альфа-каналом: `#25292e80`)
- **`rgba(...)`** — цвет с прозрачностью
- **`hsl(...)`** — тон, насыщенность, светлота
- **именованные цвета**: `red`, `green`, `blue`, `peru`, `papayawhip` и др.

### ✅ Итог главы 1

| Умение | Команда / файл |
|---|---|
| Создать проект | `npx create-expo-app@latest Имя` |
| Перейти в проект | `cd Имя` |
| Сбросить шаблон | `npm run reset-project` |
| Запустить сервер разработки | `npx expo start` |
| Открыть веб-версию | клавиша `W` |
| Войти в аккаунт Expo | `npx expo login` |
| Главный экран | `src/app/index.tsx` |
| Общий каркас экранов | `src/app/_layout.tsx` |
| Стили | `StyleSheet.create({...})` |

> 💡 **Hot reload:** сохранённые изменения автоматически применяются
> ко всем запущенным приложениям, подключённым к серверу разработки.

---

# Глава 2. Добавление навигации (Expo Router)

> Цель: освоить основы Expo Router — файловую маршрутизацию и стековую
> навигацию между экранами.

## 0. Что такое Expo Router

**Expo Router** — файловый фреймворк маршрутизации для React Native и веб-приложений.
Он управляет навигацией между экранами и использует **одни и те же компоненты
на всех платформах** (Android, iOS, веб).

Главный принцип: **маршрут = файл**.

### Ключевые соглашения

| Понятие | Что это |
|---|---|
| **Каталог приложения** (`src/app/`) | Специальный каталог, содержащий только маршруты и их макеты. Любой файл в нём становится **экраном** в нативном приложении и **страницей** в веб-версии |
| **Корневой макет** (`src/app/_layout.tsx`) | Определяет общие элементы UI (заголовки, вкладки), согласованные между всеми маршрутами |
| **Именование файлов** | Файл `index.tsx` соответствует родительскому каталогу без сегмента пути: `src/app/index.tsx` → маршрут `/` |
| **Экспорт компонента** | В файле маршрута компонент React экспортируется **по умолчанию** (`export default`); расширения: `.js`, `.jsx`, `.ts`, `.tsx` |

> 💡 Пример соответствия:
> - `src/app/index.tsx` → маршрут `/`
> - `src/app/about.tsx` → маршрут `/about`
> - `src/app/user/profile.tsx` → маршрут `/user/profile`

## 1. Добавляем новый экран в стек

Создаём файл `src/app/about.tsx`:

```tsx
import { Text, View, StyleSheet } from 'react-native';

export default function AboutScreen() {
  return (
    <View style={styles.container}>
      <Text style={styles.text}>About screen</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#25292e',
    justifyContent: 'center',
    alignItems: 'center',
  },
  text: {
    color: '#fff',
  },
});
```

**Имя функции (`AboutScreen`) на маршрут не влияет** — путь определяется
именем файла.

### Настройка заголовков в корневом макете

В `src/app/_layout.tsx` добавляем `<Stack.Screen />` с `options`:

```tsx
import { Stack } from 'expo-router';

export default function RootLayout() {
  return (
    <Stack>
      <Stack.Screen name="index" options={{ title: 'Home' }} />
      <Stack.Screen name="about" options={{ title: 'About' }} />
    </Stack>
  );
}
```

**Разбор:**
- `Stack` — стековый навигатор: экраны кладутся «один на другой», как стопка
  карточек. Переход вперёд — новый экран сверху, назад — возврат к предыдущему
  (системная кнопка «назад» на Android, свайп с левого края на iOS).
- `<Stack.Screen name="about" />` — привязка к файлу `about.tsx`.
  Имя `name` **обязано совпадать с именем файла** (без расширения).
- `options={{ title: 'About' }}` — заголовок в шапке (header) экрана.
- Свойство `name` — обязательное; `options` — необязательное.

> 📌 `Stack.Screen` не рендерит сам экран — он лишь описывает его параметры
> (заголовок, видимость шапки и т.д.) для навигатора.

## 2. Перемещение между экранами

Для переходов используем компонент **`Link`** из Expo Router. Это React-компонент,
который отображает `<Text>` с заданным маршрутом через свойство `href`.

```tsx
import { Text, View, StyleSheet } from 'react-native';
import { Link } from 'expo-router';

export default function Index() {
  return (
    <View style={styles.container}>
      <Text style={styles.text}>Home screen</Text>
      <Link href="/about" style={styles.button}>
        Go to About screen
      </Link>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#25292e',
    alignItems: 'center',
    justifyContent: 'center',
  },
  text: {
    color: '#fff',
  },
  button: {
    fontSize: 20,
    textDecorationLine: 'underline', // подчёркивание — как у ссылки
    color: '#fff',
  },
});
```

**Как это работает:** `Link` по тапу отправляет пользователя на маршрут
`/about` — экран из файла `src/app/about.tsx`. Обратно — кнопкой «назад»
в шапке экрана (её добавил навигатор `Stack`).

### ✅ Итог главы 2

| Понятие | Что запомнить |
|---|---|
| Expo Router | Файловая маршрутизация: файл в `src/app/` = экран |
| `_layout.tsx` | Общий макет: заголовки, вкладки для всех маршрутов |
| `index.tsx` | Маршрут `/` (главный экран) |
| `Stack` | Стековая навигация «стопкой» экранов |
| `Stack.Screen` | Настройка экрана: `name` (обязательно), `options.title` |
| `Link` | Переход по маршруту через `href="/about"` |
| `href` | Адрес маршрута, совпадает с именем файла |

---

# Глава 3. Создание экрана

> Цель: создать первый экран StickerSmash — картинка сверху и две кнопки снизу —
> с помощью `Pressable`, `expo-image` и Expo UI.

## 1. Разбиваем экран на элементы

Два основных блока:
- **Большое изображение** в верхней половине экрана
- **Две кнопки** в нижней половине

Первая кнопка сложнее: жёлтый фон, внутри — иконка и текст.

## 2. Отображаем изображение

Библиотека **`expo-image`** даёт кроссплатформенный компонент `Image`.
Источник может быть **статическим ресурсом** (`require` из `assets/`) или
**URL** (свойство `uri`).

Ключевые моменты:
- `SafeAreaView` из `react-native-safe-area-context` — контент остаётся
  **ниже строки состояния** на Android и iOS (встроенные вкладки не добавляют
  заголовок).
- `Platform.select({ web: 96, default: 20 })` — в вебе список вкладок сверху,
  поэтому картинке нужно больше отступа.

```tsx
import { Platform, View, StyleSheet } from 'react-native';
import { Image } from 'expo-image';
import { SafeAreaView } from 'react-native-safe-area-context';

const PlaceholderImage = require('@/assets/images/background-image.png');

export default function Index() {
  return (
    <SafeAreaView style={styles.container}>
      <View style={styles.imageContainer}>
        <Image source={PlaceholderImage} style={styles.image} />
      </View>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, backgroundColor: '#25292e', alignItems: 'center' },
  imageContainer: { flex: 1, paddingTop: Platform.select({ web: 96, default: 20 }) },
  image: { width: 320, height: 440, borderRadius: 18 },
});
```

## 3. Выносим компонент в отдельный файл

Создаём каталог `src/components` и файл `image-viewer.tsx`:

```tsx
import { StyleSheet } from 'react-native';
import { Image, type ImageSource } from 'expo-image';

type Props = {
  imgSource: ImageSource;
};

export default function ImageViewer({ imgSource }: Props) {
  return <Image source={imgSource} style={styles.image} />;
}

const styles = StyleSheet.create({
  image: { width: 320, height: 440, borderRadius: 18 },
});
```

> 📌 Почему не в `src/app`? Каждый файл в `src/app` — маршрут или макет.
> Переиспользуемые компоненты живут вне этого каталога.
>
> Оператор `@/` — псевдоним пути к каталогу `src` (настраивается в шаблоне).

## 4. Кнопки через Pressable

`<Pressable>` — рекомендуемый компонент для обработки касаний: умеет
одиночные нажатия, длительные нажатия, отдельные события при нажатии
и отпускании.

Многоразовый компонент `button.tsx`:

```tsx
import { StyleSheet, View, Pressable, Text } from 'react-native';

type Props = {
  label: string;
  onPress?: () => void;
};

export default function Button({ label, onPress }: Props) {
  return (
    <View style={styles.buttonContainer}>
      <Pressable style={styles.button} onPress={onPress}>
        <Text style={styles.buttonLabel}>{label}</Text>
      </Pressable>
    </View>
  );
}

const styles = StyleSheet.create({
  buttonContainer: {
    width: 320,
    height: 68,
    alignItems: 'center',
    justifyContent: 'center',
  },
  button: {
    height: 48,
    paddingHorizontal: 20,
    borderRadius: 24,
    alignItems: 'center',
    justifyContent: 'center',
    flexDirection: 'row',
    gap: 8,
  },
  buttonLabel: { color: '#fff', fontSize: 16 },
});
```

Проп **`onPress`** позволяет экрану решать, что произойдёт при нажатии —
логика остаётся снаружи компонента.

Подключаем две кнопки на экран:

```tsx
<View style={styles.footerContainer}>
  <Button label="Choose a photo" onPress={() => alert('You pressed a button.')} />
  <Button label="Use this photo" onPress={() => alert('You pressed a button.')} />
</View>
```

## 5. Улучшаем кнопку: theme и иконка

Добавляем проп `theme?: 'primary'` и иконку через `SymbolView` из `expo-symbols`:
на Android и в вебе — иконка **Material Symbols**, на iOS — **SF Symbols**.

```tsx
import { StyleSheet, View, Pressable, Text } from 'react-native';
import { SymbolView } from 'expo-symbols';

type Props = {
  label: string;
  theme?: 'primary';
  onPress?: () => void;
};

export default function Button({ label, theme, onPress }: Props) {
  if (theme === 'primary') {
    return (
      <View style={styles.buttonContainer}>
        <Pressable style={[styles.button, styles.primaryButton]} onPress={onPress}>
          <SymbolView
            name={{ ios: 'photo', android: 'image', web: 'image' }}
            size={18}
            tintColor="#25292e"
          />
          <Text style={[styles.buttonLabel, { color: '#25292e' }]}>{label}</Text>
        </Pressable>
      </View>
    );
  }
  // ... обычная кнопка без темы
}
```

**Важные приёмы:**
- **Массив стилей** `[styles.button, styles.primaryButton]` — применяется
  по порядку, `primaryButton` (жёлтый фон) перекрывает базовые свойства.
- **Встроенный стиль** `{ color: '#25292e' }` — перекрывает цвет из
  `buttonLabel` прямо в месте использования.
- Проп `name` у `SymbolView` принимает иконку **для каждой платформы**:
  `photo` для iOS, `image` для Android и веба.

## 6. Нативные кнопки через Expo UI

Кнопка на React Native выглядит одинаково на всех платформах. **Expo UI**
даёт настоящие нативные компоненты: Jetpack Compose на Android, SwiftUI на iOS
(пакет `@expo/ui`, работает в Expo Go).

**Платформенные расширения файлов:** если рядом лежат `button.tsx`,
`button.android.tsx` и `button.ios.tsx`, Metro автоматически берёт файл
текущей платформы при импорте `@/components/button`. Веб всегда использует
`button.tsx`.

Установка набора иконок (сервер разработки должен быть **остановлен** —
Ctrl+C):

```bash
npx expo install @expo/material-symbols
```

> ⚠️ Если добавить платформенные файлы при работающем сервере, Metro может
> продолжить использовать `button.tsx`. В этом случае перезапустите сервер.

На Android — `ComposeButton` из `@expo/ui/jetpack-compose` с `Icon` из
Material Symbols; на iOS — `SwiftUIButton` из `@expo/ui/swift-ui`
с модификаторами (`buttonStyle`, `controlSize`, `tint`, `foregroundStyle`).

Оба файла сохраняют **те же пропы** (`label`, `theme`, `onPress`), что и
`button.tsx` — экран при этом не меняется. Итоговая структура:

```
src/components
  button.android.tsx   — Android
  button.ios.tsx       — iOS
  button.tsx           — веб
  image-viewer.tsx
```

### ✅ Итог главы 3

| Понятие | Что запомнить |
|---|---|
| `expo-image` | Компонент `Image`: статический ресурс или `{ uri: ... }` |
| `SafeAreaView` | Отступ под строку состояния (notch) |
| `Platform.select()` | Разные значения для разных платформ |
| `Pressable` | Рекомендуемый компонент нажимаемых элементов, проп `onPress` |
| `theme` | Паттерн вариаций одного компонента (primary/обычная) |
| `SymbolView` | Иконки: SF Symbols на iOS, Material Symbols на Android/веб |
| `.android/.ios/.tsx` | Платформенные файлы: Metro выбирает нужный сам |

---

# Глава 4. Выбор изображения (expo-image-picker)

> Цель: дать пользователю выбрать фото из медиатеки устройства и показать его
> вместо картинки-заполнителя.

## 1. Установка

`expo-image-picker` даёт доступ к **системному UI** выбора изображений и видео
из медиатеки устройства:

```bash
npx expo install expo-image-picker
```

> 💡 `npx expo install` устанавливает библиотеку **и добавляет её в зависимости**
> в `package.json`. Совет: перед установкой любой новой библиотеки остановите
> сервер разработки (Ctrl+C), после — запустите заново (`npx expo start`).

## 2. Функция выбора изображения

Метод `launchImageLibraryAsync()` открывает системный интерфейс выбора.
Создаём асинхронную функцию `pickImageAsync()`:

```tsx
import * as ImagePicker from 'expo-image-picker';

const pickImageAsync = async () => {
  const result = await ImagePicker.launchImageLibraryAsync({
    mediaTypes: ['images'],
    allowsEditing: true,
    quality: 1,
  });

  if (!result.canceled) {
    console.log(result);
  } else {
    alert('You did not select any image.');
  }
};
```

**Параметры (ImagePickerOptions):**
- `mediaTypes: ['images']` — только изображения
- `allowsEditing: true` — пользователь может **обрезать** фото в процессе
  выбора на Android и iOS. **В вебе — окно выбора файлов браузера
  открывается без этапа обрезки**
- `quality: 1` — максимальное качество (шкала 0–1)

## 3. Привязываем кнопку

Проп `onPress` уже есть в нашем `Button` — просто передаём функцию:

```tsx
<Button theme="primary" label="Choose a photo" onPress={pickImageAsync} />
```

## 4. Структура результата

`launchImageLibraryAsync()` возвращает объект `result`. Ключевое:

```js
{
  "assets": [
    {
      "fileName": "ea574eaa-....jpeg",
      "fileSize": 4513577,
      "height": 4570,
      "width": 2854,
      "mimeType": "image/jpeg",
      "type": "image",
      "uri": "file:///data/user/0/.../ImagePicker/....jpeg"
      // ...
    }
  ],
  "canceled": false
}
```

- `result.canceled` — **сначала проверяем, не отменил ли пользователь выбор**.
- `result.assets[0].uri` — путь к выбранному файлу.

## 5. Сохраняем URI в состояние

Хук **`useState`** хранит URI выбранного изображения:

```tsx
import { useState } from 'react';

const [selectedImage, setSelectedImage] = useState<string | undefined>(undefined);

const pickImageAsync = async () => {
  const result = await ImagePicker.launchImageLibraryAsync({
    mediaTypes: ['images'],
    allowsEditing: true,
    quality: 1,
  });

  if (!result.canceled) {
    setSelectedImage(result.assets[0].uri);
  } else {
    alert('You did not select any image.');
  }
};
```

## 6. Отображаем выбранное изображение

`ImageViewer` получает второй проп `selectedImage` и выбирает источник
**условным оператором**:

```tsx
import { StyleSheet } from 'react-native';
import { Image, type ImageSource } from 'expo-image';

type Props = {
  imgSource: ImageSource;
  selectedImage?: string;
};

export default function ImageViewer({ imgSource, selectedImage }: Props) {
  const imageSource = selectedImage ? { uri: selectedImage } : imgSource;

  return <Image source={imageSource} style={styles.image} />;
}

const styles = StyleSheet.create({
  image: { width: 320, height: 440, borderRadius: 18 },
});
```

**Почему `{ uri: ... }`:** выбранное изображение — это **строка URI**
(локальный файл кеша), а не локальный ресурс, как картинка-заполнитель.
Поэтому в `source` передаём объект с полем `uri`.

### ✅ Итог главы 4

| Понятие | Что запомнить |
|---|---|
| `expo-image-picker` | Библиотека для системного выбора фото/видео |
| `launchImageLibraryAsync()` | Открывает медиатеку, возвращает промис |
| `result.canceled` | Первая проверка после выбора |
| `result.assets[0].uri` | Путь к выбранному файлу |
| `useState` | Хранение URI выбранного изображения |
| `{ uri: ... }` | Формат источника для файла по ссылке |
| Установка библиотек | Остановить сервер → `npx expo install` → запустить |

---

# Глава 5. Модальное окно (выбор эмодзи)

> Цель: создать средство выбора эмодзи — нижнюю панель (bottom sheet) —
> и отображать выбранные эмодзи как стикеры.

**Модальное окно** отображает контент поверх остальной части приложения.
**Нижний экран (bottom sheet)** — тип модального окна, которое выдвигается
снизу.

## 1. Переключатель showAppOptions

Три новые кнопки видны **после** выбора изображения. Управляем логической
переменной состояния `showAppOptions`:

```tsx
const [showAppOptions, setShowAppOptions] = useState<boolean>(false);

const pickImageAsync = async () => {
  // ...
  if (!result.canceled) {
    setSelectedImage(result.assets[0].uri);
    setShowAppOptions(true);
  }
  // ...
};

// кнопка "Use this photo":
<Button label="Use this photo" onPress={() => setShowAppOptions(true)} />
```

Условный рендер через тернарный оператор: пока `false` — экран выбора,
после выбора — блок с тремя кнопками.

## 2. Кнопки Reset / плюс / Save

Ряд из трёх кнопок (`optionsRow` с `flexDirection: 'row'`):

- **`CircleButton`** — кнопка «плюс» по центру, открывает выбор эмодзи.
  На Android — `FloatingActionButton` (Material 3) с модификаторами
  `size(84, 84)` и `clip(Shapes.Circle)`; на iOS — `Button` со стилем `plain`
  и иконкой SF Symbols в жёлтом круге; в вебе — `Pressable` + `SymbolView`.
- **`IconButton`** — иконка над текстовой меткой. Пропы:
  - `icon` — **отдельная иконка для каждой платформы** (Android: XML из
    `@expo/material-symbols`, iOS: имя SF Symbols, веб: имя Material Symbols)
  - `label` — текст
  - `onPress` — обработчик нажатия

```tsx
const onReset = () => {
  setShowAppOptions(false);   // вернуть экран выбора фото
};

const onAddSticker = () => {
  setIsModalVisible(true);    // открыть нижнюю панель
};

const onSaveImageAsync = async () => {
  // реализуем в главе про скриншоты
};
```

Каждая кнопка — **три файла** (по платформам), все с одинаковыми пропами.

## 3. EmojiPicker (BottomSheet)

Компонент из `@expo/ui`. На Android показывает нижнюю панель Material 3,
на iOS — панель SwiftUI, в вебе — панель внизу страницы.

```tsx
import { PropsWithChildren } from 'react';
import { StyleSheet, Text, View } from 'react-native';
import { BottomSheet, RNHostView } from '@expo/ui';

type Props = PropsWithChildren<{
  isVisible: boolean;
  onClose: () => void;
}>;

export default function EmojiPicker({ isVisible, children, onClose }: Props) {
  return (
    <BottomSheet
      isPresented={isVisible}
      onDismiss={onClose}
      snapPoints={['half']}
      containerColor="#25292e">
      <RNHostView>
        <View>
          <Text style={styles.title}>Choose a sticker</Text>
          {children}
        </View>
      </RNHostView>
    </BottomSheet>
  );
}
```

**Пропы BottomSheet:**

| Проп | Назначение |
|---|---|
| `isPresented` | Виден ли нижний лист (`isVisible`) |
| `onDismiss` | Вызывается, когда пользователь закрыл панель |
| `snapPoints` | Высота панели: `'half'` — примерно половина экрана |
| `containerColor` | Цвет фона панели |

**Как закрывается панель:** свайп вниз или тап снаружи; на Android — также
кнопка «Назад»; в вебе — клавиша `Esc`.

`RNHostView` позволяет рендерить React Native-элементы (`View`, `Text`)
внутри нативного нижнего листа.

Подключение на экране:

```tsx
const [isModalVisible, setIsModalVisible] = useState<boolean>(false);

const onModalClose = () => {
  setIsModalVisible(false);
};

// внизу разметки:
<EmojiPicker isVisible={isModalVisible} onClose={onModalClose}>
  {/* список эмодзи появится здесь */}
</EmojiPicker>
```

## 4. EmojiList (FlatList)

Сетка эмодзи через компонент **`FlatList`** из React Native:

```tsx
import { FlatList, Pressable, StyleSheet } from 'react-native';
import { Image, type ImageSource } from 'expo-image';

type Props = {
  onSelect: (image: ImageSource) => void;
  onCloseModal: () => void;
};

const emoji: ImageSource[] = [
  require('@/assets/images/emoji1.png'),
  require('@/assets/images/emoji2.png'),
  require('@/assets/images/emoji3.png'),
  require('@/assets/images/emoji4.png'),
  require('@/assets/images/emoji5.png'),
  require('@/assets/images/emoji6.png'),
];

export default function EmojiList({ onSelect, onCloseModal }: Props) {
  return (
    <FlatList
      data={emoji}
      numColumns={3}
      columnWrapperStyle={styles.row}
      renderItem={({ item }) => (
        <Pressable
          onPress={() => {
            onSelect(item);
            onCloseModal();
          }}>
          <Image source={item} style={styles.image} />
        </Pressable>
      )}
    />
  );
}
```

**Разбор:**
- Массив `emoji` объявлен **вне компонента** — его значение никогда не меняется.
- `data` — массив, `renderItem` — как отрисовать каждый элемент
  (`Image` внутри `Pressable`).
- **`numColumns={3}`** — сетка из трёх столбцов; `columnWrapperStyle` —
  стиль каждой строки.
- При нажатии: `onSelect(item)` сохраняет эмодзи, `onCloseModal()` закрывает
  панель.

Состояние для выбранного эмодзи:

```tsx
const [pickedEmoji, setPickedEmoji] = useState<ImageSource | undefined>(undefined);

<EmojiPicker isVisible={isModalVisible} onClose={onModalClose}>
  <EmojiList onSelect={setPickedEmoji} onCloseModal={onModalClose} />
</EmojiPicker>
```

## 5. EmojiSticker — отображение стикера

```tsx
import { View } from 'react-native';
import { Image, type ImageSource } from 'expo-image';

type Props = {
  imageSize: number;
  stickerSource: ImageSource;
};

export default function EmojiSticker({ imageSize, stickerSource }: Props) {
  return (
    <View style={{ top: -350 }}>
      <Image source={stickerSource} style={{ width: imageSize, height: imageSize }} />
    </View>
  );
}
```

- `imageSize` — размер стикера (в следующей главе будет меняться по нажатию)
- `stickerSource` — источник выбранного эмодзи

Условный рендер: стикер показываем, только если эмодзи выбрано
(паттерн **«условие && компонент»**):

```tsx
{pickedEmoji && <EmojiSticker imageSize={40} stickerSource={pickedEmoji} />}
```

### ✅ Итог главы 5

| Понятие | Что запомнить |
|---|---|
| Модальное окно / bottom sheet | Контент поверх приложения / выдвигается снизу |
| `BottomSheet` | Нативная нижняя панель Expo UI на всех платформах |
| `isPresented` / `onDismiss` | Управление видимостью и закрытием |
| `snapPoints` | Высота панели (`'half'` — половина экрана) |
| `FlatList` | Списки/сетки: `data`, `renderItem`, `numColumns` |
| `условие && <Компонент />` | Условный рендер стикера |
| `RNHostView` | React Native-элементы внутри нативного листа |

---

# Глава 6. Жесты и анимация стикера

> Цель: двойное касание меняет размер стикера, перетаскивание двигает его
> в пределах изображения. Библиотеки: React Native Gesture Handler + Reanimated.

## 0. Общие сведения

- **Gesture Handler** распознаёт панорамирование, касание, вращение и другие
  жесты, используя **встроенную систему обработки касаний платформы**.
- **Reanimated** анимирует переходы между состояниями жестов.
- Обе библиотеки уже включены в шаблон по умолчанию.

Два жеста:
1. **Двойное касание** — увеличивает стикер; повторное — уменьшает обратно.
2. **Перетаскивание** — стикер перемещается в любое место изображения,
   но не выходит за его границы.

## 1. GestureHandlerRootView

Жесты распознаются **только внутри** этого представления. Оборачиваем
`<Stack>` в `src/app/_layout.tsx`:

```tsx
import { Stack } from 'expo-router';
import { GestureHandlerRootView } from 'react-native-gesture-handler';

export default function RootLayout() {
  return (
    <GestureHandlerRootView>
      <Stack>
        <Stack.Screen name="(tabs)" options={{ headerShown: false }} />
      </Stack>
    </GestureHandlerRootView>
  );
}
```

По умолчанию `<GestureHandlerRootView>` использует стиль `flex: 1`.

## 2. Анимированные компоненты и позиционирование

Reanimated экспортирует анимированные версии компонентов: `<Animated.View>`,
`<Animated.Text>`, `<Animated.ScrollView>` и др. Используем `<Animated.View>`
для стикера.

Стикер должен оставаться **на изображении**. Вместо отрицательного `top`
располагаем его относительно картинки:

- В `index.tsx` оборачиваем `ImageViewer` и `EmojiSticker` в общий `<View>`
  размером с изображение.
- В `emoji-sticker.tsx` заменяем `<View>` на `<Animated.View>` с
  `position: 'absolute'` в верхнем левом углу; `Image` заполняет его целиком.

```tsx
import { StyleSheet } from 'react-native';
import Animated from 'react-native-reanimated';
import { Image, type ImageSource } from 'expo-image';

export default function EmojiSticker({ imageSize, stickerSource }: Props) {
  return (
    <Animated.View style={[styles.sticker, { width: imageSize, height: imageSize }]}>
      <Image source={stickerSource} style={styles.image} />
    </Animated.View>
  );
}

const styles = StyleSheet.create({
  sticker: { position: 'absolute', top: 0, left: 0 },
  image: { width: '100%', height: '100%' },
});
```

## 3. Жест касания (двойной тап)

**Общее значение (shared value)** — данные, изменение которых запускает
анимацию. Читается методом `get()`, меняется методом `set()`
(с React Compiler Reanimated рекомендует `get()`/`set()` вместо чтения
и записи свойства напрямую).

```tsx
const scaleImage = useSharedValue(imageSize);

const doubleTap = useTapGesture({
  numberOfTaps: 2,
  onActivate: () => {
    scaleImage.set(scaleImage.get() === imageSize ? imageSize * 2 : imageSize);
  },
});
```

- `numberOfTaps: 2` — требуется два касания
- `onActivate` — срабатывает, когда жест распознан: размер удваивается
  или возвращается к исходному

**Пружинная анимация** `withSpring()` — основана на физических принципах
работы пружины, поэтому выглядит реалистично. Стиль связывается с общим
значением через хук `useAnimatedStyle()`:

```tsx
const stickerStyle = useAnimatedStyle(() => {
  return {
    width: withSpring(scaleImage.get()),
    height: withSpring(scaleImage.get()),
  };
});

return (
  <GestureDetector gesture={doubleTap}>
    <Animated.View style={[styles.sticker, stickerStyle]}>
      <Image source={stickerSource} style={styles.image} />
    </Animated.View>
  </GestureDetector>
);
```

`GestureDetector` принимает жест в проп `gesture` и передаёт его дочернему
`Animated.View`.

## 4. Жест панорамирования (перетаскивание)

Два новых общих значения хранят позицию стикера (0 — верхний левый угол
изображения):

```tsx
const translateX = useSharedValue(0);
const translateY = useSharedValue(0);
```

Жест перетаскивания: `onUpdate` срабатывает **во время движения пальца**,
`event.changeX/changeY` — изменение позиции с момента последнего события.
Функция **`clamp()`** ограничивает значение между минимумом и максимумом,
чтобы стикер не вышел за границы изображения (320×440):

```tsx
const IMAGE_WIDTH = 320;
const IMAGE_HEIGHT = 440;

const drag = usePanGesture({
  onUpdate: event => {
    translateX.set(clamp(translateX.get() + event.changeX, 0, IMAGE_WIDTH - scaleImage.get()));
    translateY.set(clamp(translateY.get() + event.changeY, 0, IMAGE_HEIGHT - scaleImage.get()));
  },
});
```

При двойном тапе позиция тоже **фиксируется после изменения размера** —
стикер, увеличившийся вдвое у края, останется внутри изображения:

```tsx
const doubleTap = useTapGesture({
  numberOfTaps: 2,
  onActivate: () => {
    const size = scaleImage.get() === imageSize ? imageSize * 2 : imageSize;
    scaleImage.set(size);
    translateX.set(clamp(translateX.get(), 0, IMAGE_WIDTH - size));
    translateY.set(clamp(translateY.get(), 0, IMAGE_HEIGHT - size));
  },
});
```

**Оба жеста одновременно** — хук `useSimultaneousGestures()`:

```tsx
const gesture = useSimultaneousGestures(drag, doubleTap);
```

Стиль движения — свойство `transform` со смещениями:

```tsx
const stickerStyle = useAnimatedStyle(() => {
  return {
    width: withSpring(scaleImage.get()),
    height: withSpring(scaleImage.get()),
    transform: [{ translateX: translateX.get() }, { translateY: translateY.get() }],
  };
});
```

**Подводный камень веба:** свойство `pointerEvents: 'none'` на `Image`.
Без него в браузере перетаскивание мышью начинается при нажатии на картинку
и отменяет жест панорамирования. С этим стилем события указателя получает
`<Animated.View>`.

```tsx
const styles = StyleSheet.create({
  sticker: { position: 'absolute', top: 0, left: 0 },
  image: { width: '100%', height: '100%', pointerEvents: 'none' },
});
```

### ✅ Итог главы 6

| Понятие | Что запомнить |
|---|---|
| `GestureHandlerRootView` | Обязательная обёртка — жесты работают только внутри |
| `useSharedValue` | Общее значение: `get()` / `set()`, триггерит анимацию |
| `useTapGesture` | Жест касания; `numberOfTaps`, `onActivate` |
| `usePanGesture` | Перетаскивание; `onUpdate`, `event.changeX/Y` |
| `clamp()` | Ограничение значения — стикер не выходит за картинку |
| `withSpring()` | Пружинная анимация (физика пружины) |
| `useAnimatedStyle` | Связывает общие значения со стилями |
| `useSimultaneousGestures` | Два жеста одновременно |
| `pointerEvents: 'none'` | Иначе мышь в вебе перехватывает жест |

---

# Глава 7. Скриншот и сохранение

> Цель: сделать снимок экрана через `react-native-view-shot`, сохранить его
> в медиатеку через `expo-media-library` (Android, iOS) и скачать файл в вебе.

## 0. Библиотеки

- **`react-native-view-shot`** — захват скриншота `<View>` в виде изображения.
  В веб-браузере использует `html2canvas-pro`.
- **`expo-media-library`** — сохранение изображения в медиатеку устройства.
- В браузерах нет доступа к медиатеке — там скриншот **скачивается как файл**.

```bash
npx expo install react-native-view-shot html2canvas-pro expo-media-library
```

## 1. Запрос разрешений

Доступ к медиатеке — чувствительная информация, требуется **разрешение**.
Хук `usePermissions()` возвращает `permissionResponse` и метод
`requestPermission()`:

```tsx
import { useEffect, useState } from 'react';
import { usePermissions } from 'expo-media-library';

const [permissionResponse, requestPermission] = usePermissions({ writeOnly: true });

useEffect(() => {
  if (!permissionResponse?.granted) {
    requestPermission();
  }
}, []);
```

- `writeOnly: true` — приложение **только сохраняет** изображения,
  поэтому просим доступ на запись без доступа на чтение.
- При первой загрузке статус не задан — `permissionResponse` равен `null`.
- После предоставления доступа `permissionResponse.granted` становится `true`.

## 2. Ссылка на представление (ref)

Захватываем `<View>`, который оборачивает `ImageViewer` и `EmojiSticker`:

```tsx
import { useEffect, useRef, useState, type ComponentRef } from 'react';
import { captureRef } from 'react-native-view-shot';

const imageRef = useRef<ComponentRef<typeof View>>(null);

// в разметке:
<View ref={imageRef} collapsable={false}>
  <ImageViewer imgSource={PlaceholderImage} selectedImage={selectedImage} />
  {pickedEmoji && <EmojiSticker imageSize={40} stickerSource={pickedEmoji} />}
</View>
```

**`collapsable={false}`** — без него Android может «схлопнуть» (оптимизировать)
`View`, и скриншот не получится. Свойство гарантирует, что снимутся
фоновое изображение и стикер.

## 3. Сохранение на Android и iOS

`captureRef()` возвращает **промис** с URI скриншота; аргументом можно передать
область захвата (`width`, `height`). Затем `Asset.create()` сохраняет файл
в медиатеку:

```tsx
const onSaveImageAsync = async () => {
  try {
    const localUri = await captureRef(imageRef, {
      height: 440,
      quality: 1,
    });

    await Asset.create(localUri);
    alert('Saved!');
  } catch (e) {
    console.log(e);
  }
};
```

## 4. Сохранение в веб-версии

`expo-media-library` работает **только на Android и iOS**. В вебе —
скачивание файла. Проверяем платформу через `Platform.OS`:

```tsx
if (Platform.OS !== 'web') {
  try {
    const localUri = await captureRef(imageRef, { height: 440, quality: 1 });
    await Asset.create(localUri);
    alert('Saved!');
  } catch (e) {
    console.log(e);
  }
} else {
  try {
    const dataUrl = await captureRef(imageRef, {
      format: 'jpg',
      quality: 0.95,
      result: 'data-uri',
    });

    const link = document.createElement('a');
    link.download = 'sticker-smash.jpeg';
    link.href = dataUrl;
    link.click();
  } catch (e) {
    console.log(e);
  }
}
```

**Как это работает в вебе:**
- `result: 'data-uri'` — `captureRef()` возвращает скриншот в виде
  **URL данных** (data URL).
- Создаём элемент ссылки `a`, задаём имя файла (`download`) и адрес (`href`),
  программно «нажимаем» её (`link.click()`) — браузер скачивает изображение.

### ✅ Итог главы 7

| Понятие | Что запомнить |
|---|---|
| `react-native-view-shot` | Скриншот `View` через `captureRef()` |
| `collapsable={false}` | Обязательно на Android — иначе снимок не снимется |
| `usePermissions({ writeOnly: true })` | Минимально необходимое разрешение |
| `useEffect` | Запрос разрешения при первом запуске |
| `Asset.create(uri)` | Сохранение в медиатеку (Android, iOS) |
| `Platform.OS` | Разделение логики по платформам |
| `result: 'data-uri'` | Формат для веба: URL данных |
| Скачивание в вебе | `document.createElement('a')` + `link.click()` |

---

# Глава 8. Строка состояния, значок и заставка

> Цель: настроить детали приложения перед публикацией в магазине приложений.

## 1. Строка состояния

Библиотека **`expo-status-bar`** предустановлена в каждом проекте,
созданном через `create-expo-app`. Компонент `StatusBar` настраивает стиль
строки состояния.

В файле `src/app/_layout.tsx`:

- импортировать `StatusBar` из `expo-status-bar`;
- добавить компонент **после** `<Stack>`, внутри `<GestureHandlerRootView>`;
- задать `style="light"` — текст и значки в строке состояния **светлые**
  на тёмном фоне.

```tsx
import { Stack } from 'expo-router';
import { GestureHandlerRootView } from 'react-native-gesture-handler';
import { StatusBar } from 'expo-status-bar';

export default function RootLayout() {
  return (
    <GestureHandlerRootView>
      <Stack>
        <Stack.Screen name="(tabs)" options={{ headerShown: false }} />
      </Stack>
      <StatusBar style="light" />
    </GestureHandlerRootView>
  );
}
```

## 2. Значок приложения

В папке `assets/images` находится `icon.png` — иконка приложения,
размер **1024×1024 пикселей**.

Свойство `"icon"` в файле `app.json` задаёт путь к значку. По умолчанию
в новом проекте Expo там уже указан правильный путь
`"./assets/images/icon.png"`.

**Платформенные свойства имеют приоритет** над общим `"icon"`:

- **Android:** `"android.adaptiveIcon"` использует файлы
  `android-icon-foreground.png`, `android-icon-background.png`,
  `android-icon-monochrome.png` из `assets/images`. Загруженные ресурсы
  урока уже заменили эти файлы — менять ничего не нужно.
- **iOS:** `"ios.icon"` указывает на стандартную иконку Expo из файла
  `assets/expo.icon`. Чтобы использовать наш `icon.png` на iOS, **удалите**
  это свойство из `app.json`:

```json
{
  "expo": {
    "icon": "./assets/images/icon.png",
    "ios": {
      "icon": "./assets/expo.icon"
    }
  }
}
```

> ⚠️ **Expo Go не отображает значок приложения.** Увидим его на устройстве
> только после сборки приложения. При сборке для магазинов приложений
> Expo Services возьмёт это изображение и создаст оптимизированные значки
> для каждого устройства.

## 3. Заставка (splash screen)

Заставка отображается **перед загрузкой** содержимого приложения:
уменьшенное изображение (например, значок) по центру. Скрывается, как только
контент готов.

Плагин **`expo-splash-screen`** уже предустановлен и настроен в `app.json`
на использование значка приложения как изображения заставки.
Цвет фона по умолчанию — синий Expo (`#208AEF`). Меняем на `#25292e`,
чтобы заставка совпадала с тёмным фоном приложения и значком:

```json
{
  "plugins": [
    [
      "expo-splash-screen",
      {
        "backgroundColor": "#25292e",
        "image": "./assets/images/splash-icon.png",
        "imageWidth": 76
      }
    ]
  ]
}
```

**Пропции конфигурации:**
- `backgroundColor` — цвет фона заставки
- `image` — путь к изображению (значок приложения)
- `imageWidth` — ширина изображения на заставке (в пикселях)

> ⚠️ **Тестирование:** заставку нельзя проверить в Expo Go или отладочной
> сборке. Нужна **предварительная (preview) или производственная сборка**
> приложения.

### ✅ Итог главы 8

| Понятие | Что запомнить |
|---|---|
| `expo-status-bar` | Компонент `StatusBar`, `style="light"` для светлых значков на тёмном фоне |
| `icon.png` | 1024×1024, путь в `app.json` → `"icon"` |
| `android.adaptiveIcon` | Три файла: foreground, background, monochrome |
| `"ios.icon"` | Приоритетнее общего `icon` — удалить, если нужен свой `icon.png` |
| `expo-splash-screen` | Плагин заставки в `app.json` |
| Тест заставки | Только preview/production сборка, не Expo Go |

---

# Учебные ресурсы

Пример приложения готов. Что изучать дальше:

**Expo и инструменты**
- Инструменты разработки — справочник инструментов Expo
- Сборки для разработки — полный контроль процесса сборки, тестирование
  на устройстве или симуляторе
- Обзор разработки — ключевые концепты Expo и основной цикл разработки

**Навигация и UI**
- **Expo Router** — документация по маршрутизации
- **Expo UI** — справочники по универсальным компонентам, Jetpack Compose
  и SwiftUI
- Значок приложения и заставка — руководства по настройке, справочник
  по конфигурации `app.json`

**Релиз**
- Распространение и отправка приложений в магазины приложений

**Отладка**
- Инструменты отладки для поиска и исправления ошибок

**React**
- Быстрый старт и раздел «Хуки» в документации React

**React Native**
- Руководство по основам React Native
- Справочники API: View, Text, платформенный код, отображение данных
  в виде списка
- Высота и ширина, макет с использованием Flexbox

**Жесты и анимация**
- React Native Gesture Handler
- React Native Reanimated

---

# 📌 Общая шпаргалка по конспекту

| Глава | Ключевая идея | Главные команды / API |
|---|---|---|
| 1. Проект | Expo = RN + инструменты | `create-expo-app`, `reset-project`, `expo start`, `W` — веб |
| 2. Навигация | Файл = маршрут | `Stack`, `Stack.Screen`, `Link`, `href` |
| 3. Экран | Разметка из компонентов | `View`, `Text`, `Image`, `Pressable`, платформенные файлы |
| 4. Изображение | Системный выбор фото | `expo-image-picker`, `launchImageLibraryAsync`, `useState` |
| 5. Модалка | Нижняя панель + сетка | `BottomSheet`, `FlatList`, `numColumns`, условный рендер |
| 6. Жесты | Тап + перетаскивание | `GestureHandlerRootView`, `useTapGesture`, `usePanGesture`, `withSpring`, `clamp` |
| 7. Сохранение | Скриншот и медиатека | `captureRef`, `usePermissions`, `Asset.create`, data-uri |
| 8. Финал | Оформление перед релизом | `StatusBar`, `icon`, `expo-splash-screen` |

## ❓ Общие вопросы на защиту

1. **Чем Expo отличается от React Native?** RN — фреймворк, Expo — надстройка
   с готовыми инструментами, библиотеками SDK и облачными сервисами.
2. **Что такое файловая навигация?** Экран определяется файлом в каталоге
   `app/`, а не конфигом.
3. **Что делает `Platform.select()`?** Даёт разные значения для разных
   платформ (веб / мобильные).
4. **Зачем `collapsable={false}`?** Чтобы Android не оптимизировал `View`
   и скриншот работал.
5. **Почему в вебе нет обрезки фото?** Браузер открывает своё окно выбора
   файлов без этапа редактирования.
6. **Почему Media Library не используется на вебе?** Браузеры не дают доступ
   к медиатеке — вместо сохранения файл скачивается.
