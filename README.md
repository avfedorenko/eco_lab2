# Отчет по лабораторной работе №2
## Реализация компонента с использованием включения и агрегирования

### Задачи
* Требуется расширить функциональность ранее созданного компонента `EcoLab1`, добавив поддержку математических операций через механизмы включения и агрегирования.
* Компонент должен предоставлять интерфейсы `IEcoCalculatorX` (сложение и вычитание) и `IEcoCalculatorY` (умножение и деление), используя внутренние компоненты A/B и D/E соответственно.
* Также необходимо продемонстрировать корректную работу `QueryInterface` между всеми интерфейсами и выполнить тестирование.

### Описание реализации
Была модифицирована структура компонента `CEcoLab1`, в которую добавлены указатели на внутренние компоненты:
- `m_pIX` — для интерфейса `IEcoCalculatorX`
- `m_pIY` — для интерфейса `IEcoCalculatorY`  
- `m_pInnerUnknown` — для поддержки агрегирования

В функции `initCEcoLab1` реализована логика выбора внутренних компонентов через интерфейсную шину с приоритетом агрегирования для компонента B и включением компонента А в случае недоступности агрегирования:

```c
// Получение IEcoCalculatorY через включение
result = pIBus->pVTbl->QueryComponent(pIBus, &CID_EcoCalculatorE, 0, &IID_IEcoCalculatorY, (void**)&pCMe->m_pIY);
if (result != 0 || pCMe->m_pIY == 0) {
    result = pIBus->pVTbl->QueryComponent(pIBus, &CID_EcoCalculatorD, 0, &IID_IEcoCalculatorY, (void**)&pCMe->m_pIY);
}

// Получение IEcoCalculatorX через агрегирование
result = pIBus->pVTbl->QueryComponent(pIBus, &CID_EcoCalculatorB, pOuterUnknown, &IID_IEcoUnknown, (void**)&pCMe->m_pInnerUnknown);
if (result != 0 || pCMe->m_pInnerUnknown == 0) {
    // Fallback на включение компонента A
    result = pIBus->pVTbl->QueryComponent(pIBus, &CID_EcoCalculatorA, 0, &IID_IEcoCalculatorX, (void**)&pCMe->m_pIX);
}
```

Реализованы методы интерфейсов, которые делегируют вызовы внутренним компонентам. Пример:

```c
static int32_t ECOCALLMETHOD CEcoLab1_X_Addition(IEcoCalculatorXPtr_t me, int32_t a, int32_t b) {
    CEcoLab1* pCMe = (CEcoLab1*)((uint64_t)me - sizeof(IEcoUnknownPtr_t));
    if (pCMe->m_pIX != 0) {
        return pCMe->m_pIX->pVTbl->Addition(pCMe->m_pIX, a, b);
    }
    return 0;
}
```

### Тестирование
<img width="329" height="685" alt="image" src="https://github.com/user-attachments/assets/d6367aba-e997-4708-8dfa-8949916b696d" />

#### Тестирование арифметических операций
Проверены все четыре базовые операции:
- `IEcoCalculatorX->Addition(20, 4)`
- `IEcoCalculatorX->Subtraction(20, 4)` 
- `IEcoCalculatorY->Multiplication(16, 4)`
- `IEcoCalculatorY->Division(16, 4)`

Все операции выполняются корректно, результаты соответствуют ожидаемым.

#### Тестирование QueryInterface
Проведено комплексное тестирование доступности интерфейсов:

**Прямые запросы из IEcoLab1:**
- IEcoLab1 -> IEcoCalculatorX: SUCCESS
- IEcoLab1 -> IEcoCalculatorY: SUCCESS
- IEcoLab1 -> IEcoLab1: SUCCESS

**Запросы из интерфейсов калькуляторов:**
- IEcoCalculatorX -> IEcoCalculatorY: SUCCESS
- IEcoCalculatorX -> IEcoLab1: SUCCESS
- IEcoCalculatorY -> IEcoCalculatorX: SUCCESS
- IEcoCalculatorY -> IEcoLab1: SUCCESS
- IEcoCalculatorX -> IEcoCalculatorX: SUCCESS
- IEcoCalculatorY -> IEcoCalculatorY: SUCCESS

Все 9 тестов `QueryInterface` прошли успешно, что подтверждает корректную реализацию механизма запросов интерфейсов.

#### Тестирование TreeSort.
Тестирование функции `TreeSort` интерфейса `IEcoLab1` также прошло успешно. Это означает, что интерфейс не был изменён, а компонент сохранил полную работоспособность для клиентов, использующих его через `IEcoLab1`.

### Выводы
В ходе лабораторной работы был разработан гибкий и расширяемый механизм подключения компонентов (A, B, D, E) к `СEcoLab1`. Использование комбинации включения и агрегирования позволяет подключать разные реализации арифметических интерфейсов без изменений в коде, сохранять работоспособность при отсутствии отдельных компонентов и обеспечить полную взаимную доступность интерфейсов внутри компонента.

Полученная архитектура облегчает расширение функциональности в будущем и демонстрирует преимущества компонентного подхода АОМК.
