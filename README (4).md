# Лабораторна робота №6 (Варіант 9)

**Студент:** Кріль М. Б. **Група:** ІСТ-21/1

---

## Завдання 1 (Варіант 9)

Створити шаблонну функцію для сортування елементів за методом перестановок.

---

## Вихідний код програми (C++)

```cpp
#include <iostream>
#include <string>
#include <utility>
#include <windows.h>

using namespace std;

// Template function: sorting by the method of permutations (exchange sort)
template <typename T>
void permutationSort(T arr[], int n) {
    for (int i = 0; i < n - 1; i++)
        for (int j = i + 1; j < n; j++)
            if (arr[j] < arr[i])
                swap(arr[i], arr[j]);
}

template <typename T>
void printArray(const T arr[], int n) {
    for (int i = 0; i < n; i++) cout << arr[i] << " ";
    cout << "\n";
}

template <typename T, int N>
void demo(const string& title, T (&arr)[N]) {
    cout << "\n" << title << "\n------------------\n";
    cout << "  Before: "; printArray(arr, N);
    permutationSort(arr, N);
    cout << "  After:  "; printArray(arr, N);
}

int main() {
    SetConsoleOutputCP(65001);
    SetConsoleCP(65001);

    int a[] = {34, -7, 19, 0, 52, -7, 8};
    double b[] = {3.5, -1.2, 9.8, 0.4, 2.75};
    char c[] = {'k', 'r', 'i', 'l', 'a', 'b'};
    string d[] = {"Lviv", "Kyiv", "Odesa", "Dnipro"};

    demo("INT ARRAY", a);
    demo("DOUBLE ARRAY", b);
    demo("CHAR ARRAY", c);
    demo("STRING ARRAY", d);
    return 0;
}
```

РЕЗУЛЬТАТИ ВИКОНАННЯ ПРОГРАМИ

```text
INT ARRAY
------------------
  Before: 34 -7 19 0 52 -7 8 
  After:  -7 -7 0 8 19 34 52 

DOUBLE ARRAY
------------------
  Before: 3.5 -1.2 9.8 0.4 2.75 
  After:  -1.2 0.4 2.75 3.5 9.8 

CHAR ARRAY
------------------
  Before: k r i l a b 
  After:  a b i k l r 

STRING ARRAY
------------------
  Before: Lviv Kyiv Odesa Dnipro 
  After:  Dnipro Kyiv Lviv Odesa 
```

---

## Завдання 2 (Варіант 9)

Створити шаблонний клас для перетворення заданого масиву даних таким чином, щоб кожний елемент масиву був отриманий як квадрат кожного елемента (для типів `int`, `float`, `long`).

---

## Вихідний код програми (C++)

```cpp
#include <iostream>
#include <string>
#include <vector>
#include <limits>
#include <stdexcept>
#include <windows.h>

using namespace std;

// Template class: replaces every element of the array with its square
template <class T>
class SquareArray {
    vector<T> data;
public:
    SquareArray(const T arr[], int n) : data(arr, arr + n) {}

    void square() {
        // check all elements first, so the array is never changed only partly
        for (const T& x : data)
            if (static_cast<long double>(x) * x > (numeric_limits<T>::max)())
                throw overflow_error("Square is too large for this type");
        for (T& x : data) x *= x;
    }

    const vector<T>& get() const { return data; }

    void print() const {
        for (const T& x : data) cout << x << " ";
        cout << "\n";
    }
};

template <class T, int N>
void demo(const string& title, const T (&arr)[N]) {
    SquareArray<T> s(arr, N);
    cout << "\n" << title << "\n------------------\n";
    cout << "  Array:   "; s.print();
    try {
        s.square();
        cout << "  Squares: "; s.print();
    }
    catch (const overflow_error& e) {
        cout << "  Error: " << e.what() << "\n";
    }
}

int main() {
    SetConsoleOutputCP(65001);
    SetConsoleCP(65001);

    int a[] = {2, -3, 0, 7, 12};
    float b[] = {1.5f, -2.5f, 0.1f, 4.0f};
    long c[] = {1000L, -2500L, 40000L};
    int big[] = {50000};

    demo("INT ARRAY", a);
    demo("FLOAT ARRAY", b);
    demo("LONG ARRAY", c);
    demo("OVERFLOW CHECK (int)", big);
    return 0;
}
```

РЕЗУЛЬТАТИ ВИКОНАННЯ ПРОГРАМИ

```text
INT ARRAY
------------------
  Array:   2 -3 0 7 12 
  Squares: 4 9 0 49 144 

FLOAT ARRAY
------------------
  Array:   1.5 -2.5 0.1 4 
  Squares: 2.25 6.25 0.01 16 

LONG ARRAY
------------------
  Array:   1000 -2500 40000 
  Squares: 1000000 6250000 1600000000 

OVERFLOW CHECK (int)
------------------
  Array:   50000 
  Error: Square is too large for this type
```

# ВИСНОВОК:

Під час виконання лабораторної роботи було освоєно створення та використання шаблонів функцій і класів у C++. Реалізовано шаблонну функцію permutationSort, яка сортує за зростанням масиви різних типів, та шаблонний клас SquareArray, який замінює елементи масиву типів int, float і long їхніми квадратами з перевіркою на переповнення. Шаблони дали змогу один раз описати алгоритм і застосувати його до різних типів даних. Обмеження полягає в тому, що дані задаються в коді, а сортування має квадратичну складність і повільне на великих масивах, тому надалі можна додати введення з клавіатури та швидший алгоритм.
