# Создам файл tests_sorting.py с тестами для функции сортировки с использованием unittest:

python
import unittest

# Предположим, что у нас есть функция сортировки sort_list (замените на вашу)
def sort_list(arr):
    return sorted(arr)

class TestSorting(unittest.TestCase):
    def test_empty_list(self):
        """Проверяем сортировку пустого списка."""
        self.assertEqual(sort_list([]), [])

    def test_single_element(self):
        """Проверяем сортировку списка с одним элементом."""
        self.assertEqual(sort_list([1](https://xn--j1ahfl.xn--p1ai/library/sozdanie_i_analiz_testovoj_formi_v_yandeks_formah_121124.html)), [1](https://xn--j1ahfl.xn--p1ai/library/sozdanie_i_analiz_testovoj_formi_v_yandeks_formah_121124.html))

    def test_sorted_list(self):
        """Проверяем уже отсортированный список."""
        self.assertEqual(sort_list([1, 2, 3]), [1, 2, 3])

    def test_reverse_sorted_list(self):
        """Проверяем список, отсортированный в обратном порядке."""
        self.assertEqual(sort_list([3, 2, 1]), [1, 2, 3])

    def test_duplicates(self):
        """Проверяем сортировку списка с повторяющимися элементами."""
        self.assertEqual(sort_list([1, 1, 2, 2]), [1, 1, 2, 2])

    def test_mixed_numbers(self):
        """Проверяем сортировку списка с разными числами."""
        self.assertEqual(sort_list([-1, 5, 0, 3, -3]), [-3, -1, 0, 3, 5])

if __name__ == '__main__':
    unittest.main()
Шаг 2. Написание тестов на операции со структурами данных (из занятия 3)
Создам файл tests_data_structures.py для тестирования операций со списками, словарями и стеками:

python
import unittest

class TestDataStructures(unittest.TestCase):
    # Тесты для списка (list)
    def test_list_append_remove(self):
        lst = []
        lst.append(1)
        lst.append(2)
        self.assertEqual(lst, [1, 2])
        lst.remove(1)
        self.assertEqual(lst, [2](https://w3resource.com/python-exercises/unittest/python-unittest-exercise-2.php))

    def test_list_index(self):
        lst = ['a', 'b', 'c']
        self.assertEqual(lst.index('b'), 1)

    # Тесты для словаря (dict)
    def test_dict_operations(self):
        dic = {'a': 1, 'b': 2}
        dic['c'] = 3
        self.assertEqual(dic['c'], 3)
        del dic['a']
        self.assertNotIn('a', dic)

    # Тесты для стека (используем список как стек)
    def test_stack_operations(self):
        stack = []
        stack.append(1)  # push
        stack.append(2)  # push
        self.assertEqual(stack.pop(), 2)  # pop
        self.assertEqual(stack.pop(), 1)  # pop

if __name__ == '__main__':
    unittest.main()
