// 1. Интерфейс для арифметических операций
interface ArithmeticOperations {
    // Сложение
    ArithmeticOperations add(ArithmeticOperations other);
    
    // Вычитание
    ArithmeticOperations subtract(ArithmeticOperations other);
    
    // Умножение
    ArithmeticOperations multiply(ArithmeticOperations other);
    
    // Деление
    ArithmeticOperations divide(ArithmeticOperations other);
    
    // Строковое представление
    String toString();
}

// 2. Класс для комплексных чисел
class Complex implements ArithmeticOperations {
    private double real; // действительная часть
    private double imaginary; // мнимая часть
    
    public Complex(double real, double imaginary) {
        this.real = real;
        this.imaginary = imaginary;
    }
    
    @Override
    public ArithmeticOperations add(ArithmeticOperations other) {
        Complex c = (Complex) other;
        return new Complex(this.real + c.real, this.imaginary + c.imaginary);
    }
    
    @Override
    public ArithmeticOperations subtract(ArithmeticOperations other) {
        Complex c = (Complex) other;
        return new Complex(this.real - c.real, this.imaginary - c.imaginary);
    }
    
    @Override
    public ArithmeticOperations multiply(ArithmeticOperations other) {
        Complex c = (Complex) other;
        double newReal = this.real * c.real - this.imaginary * c.imaginary;
        double newImag = this.real * c.imaginary + this.imaginary * c.real;
        return new Complex(newReal, newImag);
    }
    
    @Override
    public ArithmeticOperations divide(ArithmeticOperations other) {
        Complex c = (Complex) other;
        double denominator = c.real * c.real + c.imaginary * c.imaginary;
        double newReal = (this.real * c.real + this.imaginary * c.imaginary) / denominator;
        double newImag = (this.imaginary * c.real - this.real * c.imaginary) / denominator;
        return new Complex(newReal, newImag);
    }
    
    @Override
    public String toString() {
        if (imaginary >= 0) {
            return real + " + " + imaginary + "i";
        } else {
            return real + " - " + Math.abs(imaginary) + "i";
        }
    }
}

// 3. Класс для рациональных дробей
class Rational implements ArithmeticOperations {
    private int numerator; // числитель
    private int denominator; // знаменатель
    
    public Rational(int numerator, int denominator) {
        if (denominator == 0) {
            throw new IllegalArgumentException("Знаменатель не может быть нулем");
        }
        // Приводим к каноническому виду (сокращаем дробь)
        int gcd = gcd(Math.abs(numerator), Math.abs(denominator));
        this.numerator = numerator / gcd;
        this.denominator = denominator / gcd;
        
        // Убедимся, что знаменатель положительный
        if (this.denominator < 0) {
            this.numerator = -this.numerator;
            this.denominator = -this.denominator;
        }
    }
    
    // Вспомогательный метод для нахождения НОД (алгоритм Евклида)
    private int gcd(int a, int b) {
        while (b != 0) {
            int temp = b;
            b = a % b;
            a = temp;
        }
        return a;
    }
    
    @Override
    public ArithmeticOperations add(ArithmeticOperations other) {
        Rational r = (Rational) other;
        int newNumerator = this.numerator * r.denominator + r.numerator * this.denominator;
        int newDenominator = this.denominator * r.denominator;
        return new Rational(newNumerator, newDenominator);
    }
    
    @Override
    public ArithmeticOperations subtract(ArithmeticOperations other) {
        Rational r = (Rational) other;
        int newNumerator = this.numerator * r.denominator - r.numerator * this.denominator;
        int newDenominator = this.denominator * r.denominator;
        return new Rational(newNumerator, newDenominator);
    }
    
    @Override
    public ArithmeticOperations multiply(ArithmeticOperations other) {
        Rational r = (Rational) other;
        int newNumerator = this.numerator * r.numerator;
        int newDenominator = this.denominator * r.denominator;
        return new Rational(newNumerator, newDenominator);
    }
    
    @Override
    public ArithmeticOperations divide(ArithmeticOperations other) {
        Rational r = (Rational) other;
        if (r.numerator == 0) {
            throw new ArithmeticException("Деление на ноль");
        }
        int newNumerator = this.numerator * r.denominator;
        int newDenominator = this.denominator * r.numerator;
        return new Rational(newNumerator, newDenominator);
    }
    
    @Override
    public String toString() {
        return numerator + "/" + denominator;
    }
}

// 4. Пример использования
public class Main {
    public static void main(String[] args) {
        // Пример с комплексными числами
        System.out.println("Комплексные числа:");
        Complex c1 = new Complex(3, 4);
        Complex c2 = new Complex(1, 2);
        
        System.out.println("c1 = " + c1);
        System.out.println("c2 = " + c2);
        System.out.println("c1 + c2 = " + c1.add(c2));
        System.out.println("c1 - c2 = " + c1.subtract(c2));
        System.out.println("c1 * c2 = " + c1.multiply(c2));
        System.out.println("c1 / c2 = " + c1.divide(c2));
        
        System.out.println("\nРациональные дроби:");
        Rational r1 = new Rational(1, 2);
        Rational r2 = new Rational(3, 4);
        
        System.out.println("r1 = " + r1);
        System.out.println("r2 = " + r2);
        System.out.println("r1 + r2 = " + r1.add(r2));
        System.out.println("r1 - r2 = " + r1.subtract(r2));
        System.out.println("r1 * r2 = " + r1.multiply(r2));
        System.out.println("r1 / r2 = " + r1.divide(r2));
    }
}
