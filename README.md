# CChurn
Этот проект посвящен анализу оттока клиентов в телекоммуникационной компании с использованием методов машинного обучения. Мы применили два популярных алгоритма: Случайный Лес и XGBoost. Цель проекта — предсказать вероятность оттока клиентов и выявить факторы, влияющие на это.

Описание

Отток клиентов является одной из ключевых проблем для компаний, предоставляющих телекоммуникационные услуги. Чтобы минимизировать потери, важно предсказать, какие клиенты могут покинуть компанию, и принять меры для их удержания. В этом проекте мы использовали Случайный Лес и XGBoost для решения задачи классификации и предсказания вероятности оттока.

Основные Этапы Проекта
Предобработка данных:
Считывание данных и их очистка с помощью библиотеки pandas.
Удаление ненужных столбцов.
Кодирование категориальных переменных с помощью LabelEncoder.
Разделение данных:
Разделение данных на обучающий и тестовый наборы (75% для обучения и 25% для тестирования).
Преобразование признаков с помощью StandardScaler для улучшения производительности моделей.
Модели Машинного Обучения:
Обучение моделей Случайного Леса и XGBoost.
Оценка моделей с помощью метрик точности и F1-меры.
Оценка Результатов:
Прогнозирование оттока клиентов с использованием обученных моделей.
Сравнение производительности моделей и выбор наиболее подходящей.
Установки и Зависимости

Для запуска проекта необходимо установить следующие библиотеки:

pip install numpy==1.22.4
pip install pandas==1.5.0
pip install seaborn
pip install matplotlib
pip install xgboost
pip install scikit-learn==1.1.1
Структура Проекта
Импорт библиотек: Модули для работы с данными и машинным обучением.
Обработка данных: Функции для чтения и предобработки данных.
Обучение моделей: Разделение данных и обучение моделей Случайный Лес и XGBoost.
Оценка моделей: Оценка производительности моделей с помощью метрик точности и F1-меры.
Выводы: Сравнение моделей и анализ причин оттока клиентов.

Результаты
Модель XGBoost: Точность — 86,36%.
Модель Случайного Леса: Точность — 83,12%.
Заключение

Использование методов машинного обучения, таких как Случайный Лес и XGBoost, позволяет с высокой точностью предсказать отток клиентов. В рамках проекта мы показали, как эти методы могут быть использованы для анализа поведения клиентов и разработки стратегии их удержания.


Customer Churn Analysis Using Machine Learning Models

This project focuses on analyzing customer churn in a telecommunications company using machine learning techniques. We used two popular algorithms: Random Forest and XGBoost. The goal of the project is to predict the likelihood of customer churn and identify the factors influencing it.

Description

Customer churn is one of the critical problems for companies providing telecommunication services. To minimize losses, it’s essential to predict which customers are likely to leave the company and take actions to retain them. In this project, we applied Random Forest and XGBoost for classification and churn probability prediction.

Key Steps in the Project
Data Preprocessing:
Data loading and cleaning using the pandas library.
Removal of unnecessary columns.
Encoding categorical variables using LabelEncoder.
Data Splitting:
Splitting the data into training and testing sets (75% for training, 25% for testing).
Feature scaling using StandardScaler to improve model performance.
Machine Learning Models:
Training Random Forest and XGBoost models.
Evaluating models using accuracy and F1 score metrics.
Result Evaluation:
Predicting customer churn using the trained models.
Comparing model performance and selecting the most suitable one.
Setup and Dependencies

To run the project, you need to install the following libraries:

pip install numpy==1.22.4
pip install pandas==1.5.0
pip install seaborn
pip install matplotlib
pip install xgboost
pip install scikit-learn==1.1.1
Project Structure
Library Imports: Modules for data processing and machine learning.
Data Preprocessing: Functions to read and preprocess the data.
Model Training: Splitting the data and training Random Forest and XGBoost models.
Model Evaluation: Evaluating model performance using accuracy and F1 score metrics.
Conclusions: Model comparison and analysis of factors causing customer churn.

Results
XGBoost Model: Accuracy — 86.36%.
Random Forest Model: Accuracy — 83.12%.
Conclusion

Using machine learning techniques like Random Forest and XGBoost allows for high accuracy in predicting customer churn. This project demonstrated how these methods can be applied to analyze customer behavior and develop retention strategies.
