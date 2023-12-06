# Описание работы в GitHub организации

Наша организация использует три ветки: `dev`, `test`, и `master`, а также GitHub Actions для автоматизации CI/CD и теги для маркировки релизов.

### 1. **Dev:**
   - Создайте ветку `dev` как основную ветку разработки.
   - Все новые функции и исправления создаются в ветке `dev`.
   - После завершения разработки, делается коммит в `dev`.
   - GitHub Actions должен автоматически выполнять CI-тестирование при комите.

```bash
# Создание и переключение на ветку dev
git checkout -b dev
```

### 2. **Test:**
   - Создайте ветку `test` для предварительного тестирования.
   - Новые функции и исправления объединяются из ветки `dev` в `test` для тестирования перед окончательным включением в `master`.
   - После завершения тестирования ветка объединяется обратно в `dev`.
   - GitHub Actions должен выполнять CI-тестирование при объединении изменений из `dev` в `test`.

```bash
# Создание и переключение на ветку test
git checkout -b test
```

### 3. **Master:**
   - Ветка `master` представляет стабильную версию вашего проекта, готовую к выпуску.
   - Новые версии программного обеспечения объединяются в `master` после успешного тестирования и подготовки к релизу.
   - Создайте тег с версией при каждом релизе.

```bash
# Создание и переключение на ветку master
git checkout -b master
```

### Использование тегов:

```bash
# Создание тега для релиза
git tag -a v1.0.0 -m "Release 1.0.0"
```

### Commits:
   - Коммиты делаются в ветки test/dev 
   - Название коммитов должно соответствовать и описывать внесенные изменения
   - Частота коммитов неограничена
   - В конце рабочего дня/работы по проекту обязательно коммитить все изменения

### GitHub Actions:
   - Создайте файл `.github/workflows/main.yml` для настройки вашего workflow.
   - Пример workflow для тестирования (`test.yml`):

```yaml
name: Test

on:
  pull_request:
    branches:
      - dev

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout code
      uses: actions/checkout@v2

    - name: Set up Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '14'

    - name: Install dependencies
      run: npm install

    - name: Run tests
      run: npm test
```

### Пример GitHub Actions для CI/CD (`deploy.yml`):

```yaml
name: Deploy

on:
  push:
    branches:
      - master

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout code
      uses: actions/checkout@v2

    - name: Set up Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '14'

    - name: Install dependencies
      run: npm install

    - name: Deploy to production
      run: |
        # Your deployment script or commands here
```

Обратите внимание, что вам нужно адаптировать эти файлы под свои потребности и используемые технологии. Вероятно, вам также придется настроить секреты GitHub для хранения конфиденциальной информации, такой как ключи API и токены доступа для релизов.

### Пример GitHub Actions для CI/CD и релизов Electron App (`deploy.yml`):

```name: Build Electron App

on:
  push:
    branches:
      - master # Замените на вашу основную ветку
env:
  GH_TOKEN: ${{ secrets.GH_TOKEN }} # GH_TOKEN для создания релизов
  CSC_IDENTITY_AUTO_DISCOVERY : false # Переменная для отмены лицензирования софта на macOS
jobs:
  build:
    runs-on: macos-latest # windows-latest, ubuntu-latest

    steps:
    - name: Checkout Repository
      uses: actions/checkout@v2

    - name: Set up Node.js
      uses: actions/setup-node@v4
      with:
        node-version: '14'

    - name: Install Dependencies
      run: |
        npm install

    - name: Build react-scripts
      run: |
        CI=false npm run build

    - name: Build Electron App
      run: |
        npx electron-builder --mac --win --publish always 

    - name: Upload Artifacts
      uses: actions/upload-artifact@v2
      with:
        name: release
        path: ./dist # Измените на путь к вашим собранным файлам
```
### Оптимизация размеров артефактов GitHub Actions:

Для економии используемого пространства с дистрибутивов выбираем только установочные файлы приложений, и указываем сохранение 14 дней в настройках Actions

```
 ...
 - name: Install zip
      run: sudo apt-get install zip -y

    - name: Create artifacts zip
      run: |
        find ./dist -type f \( -name "*.exe" -o -name "*.dmg" \) -exec zip ./artifacts.zip {} +

    - name: Upload Artifacts
      uses: actions/upload-artifact@v2
      with:
        name: release
        path: ./artifacts.zip
 ...