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
