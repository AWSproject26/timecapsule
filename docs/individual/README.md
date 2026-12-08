# Индивидуальная лабораторная работа: Автоматизированный анализ изображений с использованием Amazon Rekognition

* **Студент:** Рогалин Павел IA2404

* **Вариант:** A (Практическая реализация сценария на базе нового сервиса AWS)

* **Выбранный сервис:** Amazon Rekognition

* **Регион развёртывания:** `eu-central-1` (Europe / Frankfurt)

* **Конвенция именования и тегирования:** префикс `ind-`, тег `Lab = individual`


## 1. Описание сервиса и архитектура решения

### 1.1. Назначение Amazon Rekognition

**Amazon Rekognition** — это полностью управляемый сервис компьютерного зрения на базе глубокого обучения, позволяющий интегрировать анализ изображений и видео в приложения через готовые API без необходимости обучать собственные ML-модели или управлять инфраструктурой GPU.

В рамках работы использованы два ключевых метода Image API:

* `DetectLabels` — автоматическое определение объектов, сцен, концепций и действий на изображении с оценкой уровня уверенности (`Confidence`).

* `DetectText` — оптическое распознавание печатного и рукописного текста (OCR) на изображениях с разделением на строки (`LINE`) и слова (`WORD`).

### 1.2. Схема взаимодействия компонентов

Реализована бессерверная (Serverless) событийно-ориентированная архитектура:

```
[Загрузка файла в S3] ──(S3 Event: ObjectCreated)──▶ [AWS Lambda: ind-image-analyzer]
                                                               │
                        ┌──────────────────────────────────────┴──────────────────────────────────────┐
                        ▼                                                                             ▼
     [Amazon Rekognition API]                                                       [Amazon CloudWatch Logs]
     (DetectLabels + DetectText)                                                    (Логирование результатов и ошибок)

```

**Принцип работы:**

1. Пользователь загружает файл в бакет Amazon S3 (`ind-rekognition-images-17-2026`).

2. Событие создания объекта (`All object create events`) автоматически инициирует запуск функции AWS Lambda (`ind-image-analyzer`).

3. Lambda-функция извлекает имя бакета и URL-декодированный ключ объекта из события, после чего вызывает `rekognition.detect_labels()` и `rekognition.detect_text()`.

4. Распознанные метки и текстовые строки (либо диагностическое сообщение об ошибке формата) записываются в поток логов Amazon CloudWatch (`/aws/lambda/ind-image-analyzer`).

### 1.3. Созданные ресурсы AWS

Все ресурсы созданы в регионе **`eu-central-1`** (Europe / Frankfurt) с соблюдением префикса `ind-` и обязательного тега `Lab = individual`:

| Тип ресурса | Имя / Идентификатор | Регион | Теги | Назначение | 
| ----- | ----- | ----- | ----- | ----- | 
| **Amazon S3 Bucket** | `ind-rekognition-images-17-2026` | `eu-central-1` | `Lab = individual` | Хранилище входных файлов для автоматического анализа | 
| **IAM Role** | `ind-rekognition-lambda-role` | Global (IAM) | `Lab = individual` | Роль выполнения Lambda с правами минимальных привилегий | 
| **AWS Lambda Function** | `ind-image-analyzer` | `eu-central-1` | `Lab = individual` | Обработчик событий S3 и клиент вызова Amazon Rekognition (Python 3.x / `boto3`) | 
| **CloudWatch Log Group** | `/aws/lambda/ind-image-analyzer` | `eu-central-1` | `Lab = individual` | Хранение журналов выполнения и диагностических сообщений | 

> **Скриншот 1:** ![alt text](Screenshot_4.png)
>
> `![Ресурсы с тегом Lab=individual](screenshots/01_tagged_resources.png)`

### 1.4. Расчёт стоимости (AWS Pricing Calculator)

Оценка затрат выполнена в **AWS Pricing Calculator** (`ind-rekognition-estimate`, группа `ind-rekognition-group`, регион `EU (Frankfurt)` / `eu-central-1`, тариф `Before Discount`):

* **Модель тарификации Amazon Rekognition Image:** оплата по факту использования (`Pay-as-you-go`) за количество обработанных изображений. Базовая ставка в регионе `eu-central-1` составляет **\$0.0012** за 1 изображение (для первого 1 млн изображений в месяц).

* **AWS Free Tier:** в течение первых 12 месяцев предоставляется **1 000 бесплатных изображений в месяц** для операций Group 2 (`DetectLabels`, `DetectText` и др.).

* **Расчёт для учебного профиля нагрузки (10 обработанных изображений в месяц):**

  * Расчётная стоимость в калькуляторе без учёта Free Tier: **`$0.01 USD / мес.`** (`10 × $0.0012 = $0.012`).

  * Фактическая стоимость к оплате с учётом Free Tier: **`$0.00 USD / мес.`**

* **Сопутствующие сервисы (S3, Lambda, CloudWatch):** укладываются в постоянный или 12-месячный бесплатный лимит AWS (1 млн запросов Lambda в месяц, 400 000 ГБ-секунд вычислений и 5 ГБ хранилища S3).

> **Скриншот 2:** ![alt text](Screenshot_3.png)
>
> `![Расчёт стоимости в AWS Pricing Calculator](screenshots/02_pricing_calculator.png)`

## 2. Безопасность и права доступа (IAM)

В соответствии с принципом минимальных привилегий (Principle of Least Privilege) для функции `ind-image-analyzer` создана выделенная роль `ind-rekognition-lambda-role`, к которой подключены:

1. Управляемая политика AWS **`AWSLambdaBasicExecutionRole`** — разрешение на создание групп/потоков логов и запись событий в Amazon CloudWatch.

2. Встроенная политика (Inline policy) **`ind-rekognition-s3-access`**, ограничивающая чтение объектов исключительно целевым S3-бакетом и разрешающая вызов двух методов анализа изображений:

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::ind-rekognition-images-17-2026/*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "rekognition:DetectLabels",
        "rekognition:DetectText"
      ],
      "Resource": "*"
    }
  ]
}

```

## 3. Реализация обработчика (AWS Lambda)

Функция `ind-image-analyzer` реализована на языке **Python** с использованием стандартной библиотеки AWS SDK (`boto3`). Код принимает событие от триггера S3, выполняет проверку и анализ изображения, а также перехватывает ошибки некорректного формата файла:

```
import urllib.parse
import boto3
from botocore.exceptions import ClientError

rekognition = boto3.client('rekognition', region_name='eu-central-1')


def lambda_handler(event, context):
    for record in event.get('Records', []):
        bucket = record['s3']['bucket']['name']
        key = urllib.parse.unquote_plus(record['s3']['object']['key'])
        print(f"Processing file: s3://{bucket}/{key}")

        try:
            labels_response = rekognition.detect_labels(
                Image={'S3Object': {'Bucket': bucket, 'Name': key}},
                MaxLabels=10,
                MinConfidence=80.0
            )
            labels = [
                f"{label['Name']} ({label['Confidence']:.1f}%)"
                for label in labels_response.get('Labels', [])
            ]
            print("Detected Labels:", labels)

            text_response = rekognition.detect_text(
                Image={'S3Object': {'Bucket': bucket, 'Name': key}}
            )
            texts = [
                item['DetectedText']
                for item in text_response.get('TextDetections', [])
                if item.get('Type') == 'LINE'
            ]
            print("Detected Text:", texts)

        except ClientError as e:
            error_code = e.response['Error']['Code']
            error_msg = e.response['Error']['Message']
            print(f"[ERROR] Rekognition failed for '{key}' ({error_code}): {error_msg}")
        except Exception as e:
            print(f"[ERROR] Unexpected error processing '{key}': {str(e)}")

    return {'statusCode': 200, 'body': 'Analysis complete'}

```

## 4. Ход выполнения и тестирование

### 4.1. Успешный сценарий: распознавание объектов и текста

**Порядок действий:**

1. В бакет `ind-rekognition-images-17-2026` через консоль Amazon S3 загружено тестовое изображение (формата `.jpg` / `.png`), содержащее физические объекты и читаемый текст.

2. Настроенный триггер S3 (`All object create events`) автоматически инициировал вызов функции `ind-image-analyzer`.

3. Выполнена проверка журналов выполнения в **Amazon CloudWatch → Log groups → `/aws/lambda/ind-image-analyzer`**.

**Полученный результат:**

* Функция отработала без ошибок со статусом `200`.

* В логах CloudWatch зафиксированы распознанные метки объектов со степенью уверенности `Confidence >= 80%` и извлечённые текстовые строки (`Detected Text`).

> **Скриншот 3:** ![alt text](Screenshot_1.png)
>
> `![Успешный анализ изображения в CloudWatch](screenshots/03_cloudwatch_success.png)`

### 4.2. Проверка граничного случая («Что будет, если…»)

**Гипотеза и сценарий проверки:** проверить устойчивость архитектуры при загрузке в бакет файла неподдерживаемого формата — обычного текстового файла `bad.txt` вместо растрового изображения.

**Порядок действий:**

1. В бакет `ind-rekognition-images-17-2026` загружен текстовый файл `bad.txt`.

2. Триггер S3 передал событие в Lambda-функцию `ind-image-analyzer`.

**Фактическое поведение системы:**

* При передаче `bad.txt` в метод `rekognition.detect_labels()` сервис Amazon Rekognition отклонил запрос с исключением `InvalidImageFormatException` (*Request has invalid image format*).

* Блок `try ... except ClientError` в коде Lambda корректно перехватил исключение, записал понятное диагностическое сообщение `[ERROR] Rekognition failed for 'bad.txt' (InvalidImageFormatException)` в CloudWatch Logs и завершил выполнение штатно, предотвратив бесконечные повторные попытки вызова (retries) со стороны S3/Lambda.

> **Скриншот 4:** ![alt text](Screenshot_2.png)
>
> `![Обработка ошибки формата в CloudWatch](screenshots/04_cloudwatch_error.png)`

## 5. Очистка ресурсов после тестирования

Для предотвращения случайных начислений и поддержания порядка в учебном аккаунте после снятия всех контрольных скриншотов выполняется удаление созданных ресурсов в следующем порядке:

1. Удаление триггера S3 и функции AWS Lambda (`ind-image-analyzer`).

2. Очистка содержимого и удаление бакета Amazon S3 (`ind-rekognition-images-17-2026`).

3. Удаление группы логов в CloudWatch (`/aws/lambda/ind-image-analyzer`).

4. Удаление роли IAM (`ind-rekognition-lambda-role`).


## 6. Ответы на контрольные вопросы

1. Какую задачу решает сервис и как её решали бы без него?

    Задача: автоматическое распознавание объектов, сцен (DetectLabels) и текста (DetectText) на изображениях через готовое API без обучения собственных ML-моделей.

    Без сервиса: пришлось бы самим собирать и размечать датасеты, обучать нейросети, арендовать GPU-серверы (EC2) и поддерживать ML-инфраструктуру вручную.

2. За что вы платили в практике и что станет самым дорогим при росте нагрузки?

    В практике: заплатил $0.00 благодаря AWS Free Tier (до 1 000 бесплатных изображений в месяц для DetectLabels/DetectText, плюс бесплатные лимиты S3, Lambda и CloudWatch). Без Free Tier тестовый объём (10 вызовов в eu-central-1) стоит около $0.01.

    При росте нагрузки: самым дорогим станет сам Amazon Rekognition, так как оплата начисляется за каждое обработанное изображение и каждый вызванный API-метод отдельно (например, DetectLabels + DetectText = 2 платных вызова на одну картинку). Далее по затратам идут хранение/трафик S3 и объём логов CloudWatch.


## 7. Выводы и рекомендации по эксплуатации

1. **Преимущества бессерверной интеграции:** связка `Amazon S3 + AWS Lambda + Amazon Rekognition` обеспечивает полностью автоматическую обработку файлов по мере их поступления без необходимости администрировать серверы и оплачивать простой вычислительных ресурсов.

2. **Оптимизация затрат на уровне триггера:** в продакшн-среде рекомендуется настроить **фильтрацию суффиксов** (`.jpg`, `.jpeg`, `.png`) непосредственно в конфигурации триггера S3, чтобы исключить нецелевые запуски Lambda при загрузке неподдерживаемых файлов.

3. **Учёт ограничений API:** при передаче изображений через S3 размер файла не должен превышать **15 МБ** (и **5 МБ** при прямой передаче байтов), а поддерживаемые форматы ограничены `JPEG` и `PNG`.

4. **Контроль бюджета:** для защиты от непредвиденного роста расходов при массовой загрузке файлов рекомендуется настроить оповещения в **AWS Budgets** при достижении порога в 80% от бесплатного лимита Free Tier (800 изображений в месяц).