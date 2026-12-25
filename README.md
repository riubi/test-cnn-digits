# Базовая CNN и один эксперимент с ней

Ruslan Papina, группа М25-555

ДЗ №2 по свёрточным сетям. Обучаю маленькую CNN на цифрах 8x8 из `load_digits`, меняю в ней только число каналов и смотрю, стало ли лучше.

## Что где

- `cnn_digits.ipynb` - всё решение, ноутбук уже выполнен
- `figures/` - кривые обучения, confusion matrix, ошибки на test
- `requirements.txt` - зависимости

## Результаты

Обе модели учил 400 эпох на одинаковых батчах. В таблице лучшая эпоха по val loss, seed 42:

| модель | параметров | лучшая эпоха | val loss | val accuracy |
|---|---:|---:|---:|---:|
| базовая (8, 16) | 3658 | 205 | 0.0905 | 0.9688 |
| широкая (16, 32) | 9258 | 249 | 0.0279 | 0.9965 |

Широкая лучше на всех пяти seed, средний val loss 0.021 против 0.073. Разбиение при этом одно и то же.

На test считал только её: accuracy 0.9778, macro-F1 0.9776, 8 ошибок из 360.

![кривые обучения](figures/curves.png)

![ошибки](figures/errors.png)

## Как запустить

Python 3.11, хватает CPU. Данные идут вместе со scikit-learn.

```bash
python3.11 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=-1 cnn_digits.ipynb
```

У меня ноутбук считался около 25 минут на загруженном компьютере.
