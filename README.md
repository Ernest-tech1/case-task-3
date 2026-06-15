# case-task-3
def sum_negatives_between_min_max(arr):
    """
    Находит сумму отрицательных элементов, расположенных между 
    максимальным и минимальным элементами массива.
    Если между ними нет отрицательных элементов, возвращает 0.
    """
    if len(arr) <= 2:
        return 0

    # Находим индексы максимального и минимального элементов
    max_idx = arr.index(max(arr))
    min_idx = arr.index(min(arr))

    # Определяем границы диапазона "между"
    left = min(max_idx, min_idx) + 1
    right = max(max_idx, min_idx)

    # Если между нет элементов (например, они соседи), срез будет пустым
    if left >= right:
        return 0

    # Суммируем отрицательные элементы в диапазоне
    total = 0
    for x in arr[left:right]:
        if x < 0:
            total += x

    return total


# Примеры тестов
if __name__ == "__main__":
    print(sum_negatives_between_min_max([3, -1, -2, 5, -3, 0, 2]))  # между 5 и -3: [-1, -2] => -3
    print(sum_negatives_between_min_max([10, -5, -7, 3]))           # между 10 и 3: [-5, -7] => -12
    print(sum_negatives_between_min_max([5, 1, 9]))                 # между 9 и 1: [5] => 0 (нет отрицательных)
    print(sum_negatives_between_min_max([-1, -2]))                 # длина <= 2 => 0
