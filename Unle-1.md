# Пример кода: базовые арифметические операции над входным числом
def safe_float(value):
    try:
        return float(value)
    except ValueError:
        return None

def main():
    s = input("Введите число: ").strip()
    n = safe_float(s)
    if n is None:
        print("Ошибка: введено не число")
        return

    # Базовые операции
    square = n * n
    cube = n * n * n
    sqrt = None
    if n >= 0:
        sqrt = n ** 0.5

    print(f"Число: {n}")
    print(f"Квадрат: {square}")
    print(f"Куб: {cube}")
    if sqrt is not None:
        print(f"Квадратный корень: {sqrt:.6f}")
    else:
        print("Квадратный корень не определён для отрицательного числа")

    # Дополнительно — тригонометрические функции (по возможности)
    import math
    radians = math.radians(n)
    sin_v = math.sin(radians)
    cos_v = math.cos(radians)
    tan_v = math.tan(radians) if math.cos(radians) != 0 else None

    print(f"Синус(в радианах): {sin_v:.6f}")
    print(f"Косинус(в радианах): {cos_v:.6f}")
    if tan_v is not None:
        print(f"Тангенс(в радианах): {tan_v:.6f}")
    else:
        print("Тангенс не определён (должен быть cos(radians) != 0)")

if __name__ == "__main__":
    main()