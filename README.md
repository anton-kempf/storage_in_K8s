# Домашнее задание «Хранение в K8s»

В каталоге собраны манифесты и скриншоты по трём практическим сценариям работы с хранилищами в Kubernetes:

1. обмен данными между контейнерами внутри одного Pod через `Volume`;
2. работа с вручную созданными `PersistentVolume` и `PersistentVolumeClaim`;
3. использование `PersistentVolumeClaim` через `StorageClass`.

## Состав каталога

- `containers-data-exchange.yaml` — задание 1, общий `emptyDir` для двух контейнеров.
- `pv-pvc.yaml` — задание 2, ручное создание `PV` и `PVC`, подключение в `Deployment`.
- `sc.yaml` — задание 3, `PVC` и `Deployment` с использованием `StorageClass`.
- `img/` — скриншоты выполнения.

## Задание 1. Volume: обмен данными между контейнерами в Pod

### Описание

Создан `Deployment` `data-exchange` с двумя контейнерами:

- `busybox-writer` монтирует каталог `/shared` и записывает данные в файл `data.txt`;
- `busybox-reader` монтирует тот же каталог `/shared` и читает этот файл.

Для обмена данными используется `Volume` типа `emptyDir`.

В текущем манифесте `busybox-writer` создаёт файл с датой и затем остаётся запущенным через `sleep`.

### Применение

```bash
kubectl apply -f containers-data-exchange.yaml
kubectl get pods
kubectl describe pod -l app=data-exchange
kubectl logs -f deploy/data-exchange -c busybox-reader
```

### Скриншоты

- Описание Pod: [описание пода с контейнерами1](img/описание%20пода%20с%20контейнерами1.png)
- Дополнительный скриншот Pod: [описание пода с контейнерами2](img/описание%20пода%20с%20контейнерами2.png)
- Чтение общего файла: [tail -f общего файла](img/вывод%20команды%20чтения%20файла%20%28tail%20-f%20%3Cимя%20общего%20файла%3E%29.png)

## Задание 2. PV и PVC

### Описание

В файле `pv-pvc.yaml` описаны:

- `PersistentVolume` `local-pv` размером `1Gi`;
- `PersistentVolumeClaim` `local-pvc` размером `500Mi`;
- `Deployment` `pv-demo` с контейнерами `busybox` и `multitool`.

`PV` использует:

- `hostPath: /data/pv-data`
- `storageClassName: manual`
- `persistentVolumeReclaimPolicy: Retain`

Контейнер `busybox` пишет дату в `/data/output.txt` каждые 5 секунд, контейнер `multitool` читает этот же файл.

### Применение

```bash
kubectl apply -f pv-pvc.yaml
kubectl get pv,pvc,pods
kubectl logs -f deploy/pv-demo -c multitool
```

### Проверка удаления ресурсов

```bash
kubectl delete deployment pv-demo
kubectl delete pvc local-pvc
kubectl describe pv local-pv
kubectl delete pv local-pv
```

### Что происходит после удаления `Deployment` и `PVC`

После удаления `Deployment` и `PVC` том `PV` не удаляется автоматически и обычно переходит в состояние `Released`.

Причина:

- у тома задана политика `persistentVolumeReclaimPolicy: Retain`;
- Kubernetes сохраняет сам том и данные на нём;
- `PV` не возвращается сразу в `Available`, потому что остаётся информация о предыдущем `claim`.

### Что происходит с файлом на ноде

Файл на локальном диске ноды сохраняется и после удаления `PVC`, и после удаления объекта `PV`.

Причина:

- используется `hostPath`, то есть обычная директория на локальной ноде;
- удаление объекта `PV` удаляет ресурс из Kubernetes, но не очищает каталог на хосте;
- при политике `Retain` данные сохраняются для возможного ручного восстановления или повторного использования.

### Скриншоты

- Создание `PV` и `PVC`: [создать PV и PVC](img/скриншот%20Создать%20PV%20и%20PVC%20для%20подключения%20папки%20на%20локальной%20ноде.png)
- Чтение данных из смонтированной директории: [multitool читает данные](img/скриншот%20Продемонстрировать%2C%20что%20контейнер%20multitool%20может%20читать%20данные.png)
- Состояние `PV` после удаления `Deployment` и `PVC`: [PV после удаления PVC](img/скриншотУдалить%20Deployment%20и%20PVC.%20Продемонстрировать%2C%20что%20после%20этого%20произошло%20с%20PV%20.png)
- Файл сохранился на ноде: [файл на локальном диске](img/скриншот%20родемонстрировать%2C%20что%20файл%20сохранился%20на%20локальном%20диске%20ноды.png)
- Удаление `PV`: [удаление PV](img/скриншот%20удаления%20PV.png)
- Файлы после удаления `PV`: [файлы остались на месте](img/%D0%A1%D0%BA%D1%80%D0%B8%D0%BD%D1%88%D0%BE%D1%82%20%D0%BF%D0%BE%D1%81%D0%BB%D0%B5%20%D1%83%D0%B4%D0%B0%D0%BB%D0%B5%D0%BD%D0%B8%D1%8F%20Pv%20%D1%84%D0%B0%D0%B9%D0%BB%D1%8B%20%D0%BD%D0%B0%20%D0%BC%D0%B5%D1%81%D1%82%D0%B5.png)

## Задание 3. StorageClass

### Описание

В файле `sc.yaml` описаны:

- `PersistentVolumeClaim` `sc-pvc`;
- `Deployment` `sc-demo` с контейнерами `busybox` и `multitool`.

В текущем варианте используется существующий `StorageClass` `microk8s-hostpath`, через который `PVC` получает хранилище динамически.

Контейнер `busybox` пишет дату в `/data/output.txt` каждые 5 секунд, контейнер `multitool` читает этот файл из той же смонтированной директории.

### Применение

```bash
kubectl apply -f sc.yaml
kubectl get pvc,pv,pods
kubectl logs -f deploy/sc-demo -c multitool
```

### Скриншоты

- Создание `PVC` через `StorageClass`: [SC и PVC](img/%D0%A1%D0%BE%D1%81%D0%BA%D1%80%D0%B8%D0%BD%D1%88%D0%BE%D1%82%20%D0%B7%D0%B4%D0%B0%D1%82%D1%8C%20SC%20%D0%B8%20PVC%20%D0%B4%D0%BB%D1%8F%20%D0%BF%D0%BE%D0%B4%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%BD%D0%B8%D1%8F%20%D0%BF%D0%B0%D0%BF%D0%BA%D0%B8%20%D0%BD%D0%B0%20%D0%BB%D0%BE%D0%BA%D0%B0%D0%BB%D1%8C%D0%BD%D0%BE%D0%B9%20%D0%BD%D0%BE%D0%B4%D0%B5.png)
- Чтение данных из тома: [multitool читает данные из файла](img/скриншот%20Продемонстрировать%2C%20что%20контейнер%20multitool%20может%20читать%20данные%20из%20файла%20в%20смонтированной%20директор.png)

## Итог

В рамках задания продемонстрированы:

- обмен данными между контейнерами через `emptyDir`;
- сохранение данных вне жизненного цикла Pod с помощью `PV` и `PVC`;
- динамическое выделение хранилища через `StorageClass`.
