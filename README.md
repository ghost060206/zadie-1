…:
import java.util.*;

public class Student implements Comparator<Student> {
    // Приватные поля класса
    private String fio, adress, fakulty;
    private int kurs;
    private int[] marks;
    
    // Конструктор с параметрами
    public Student(String fio, String adress, String fakulty, int kurs, int[] marks) {
        this.fio = fio;
        this.adress = adress;
        this.fakulty = fakulty;
        this.kurs = kurs;
        this.marks = marks;
    }
    
    // Конструктор по умолчанию
    public Student() {
        fio = "Иванов";
        adress = "Краснодар";
        fakulty = "ФКТиПМ";
        kurs = 2;
        marks = new int[5];
        for (int i = 0; i < 5; i++) 
            marks[i] = 3;
    }
    
    // Геттеры
    public String getFio() { return fio; }
    public int getKurs() { return kurs; }
    public String getAdress() { return adress; }
    public String getFakulty() { return fakulty; }
    public int[] getMarks() { return marks; }
    
    // Сеттеры
    public void setFio(String fio) { this.fio = fio; }
    public void setAdress(String adress) { this.adress = adress; }
    public void setFakulty(String fakulty) { this.fakulty = fakulty; }
    public void setKurs(int kurs) { this.kurs = kurs; }
    public void setMarks(int[] marks) { this.marks = marks; }
    
    // Метод для вычисления среднего балла
    public double sr() {
        double s = 0;
        for (int i = 0; i < marks.length; i++)
            s += marks[i];
        return s / marks.length;
    }
    
    // Метод для преобразования объекта в строку
    public String toString() {
        String s = " ";
        for (int i = 0; i < marks.length; i++) {
            s += String.valueOf(marks[i]);
            s += " ";
        }
        return "Студент " + fio + 
               "\n Адрес " + adress + 
               "\n Факультет " + fakulty + 
               "\n Курс " + kurs + 
               "\n Оценки " + s + 
               "\n Средний балл: " + String.format("%.2f", sr()) + "\n";
    }
    
    // ПЕРВЫЙ ВАРИАНТ КОМПАРАТОРА - реализация интерфейса Comparator
    public int compare(Student s1, Student s2) {
        return s1.getKurs() - s2.getKurs();
    }
    
    // ВТОРОЙ ВАРИАНТ - статические компараторы
    
    // Компаратор для сравнения по ФИО
    public static Comparator<Student> NameComparator = new Comparator<Student>() {
        public int compare(Student s1, Student s2) {
            return s1.getFio().compareTo(s2.getFio());
        }
    };
    
    // Компаратор для сравнения по курсу
    public static Comparator<Student> KursComparator = new Comparator<Student>() {
        public int compare(Student s1, Student s2) {
            return s1.getKurs() - s2.getKurs();
        }
    };
    
    // Компаратор для сравнения по среднему баллу
    public static Comparator<Student> AverageComparator = new Comparator<Student>() {
        public int compare(Student s1, Student s2) {
            return Double.compare(s1.sr(), s2.sr());
        }
    };
}

import java.util.*;

public class StudentGroup {
    private ArrayList<Student> students;
    
    // Конструктор
    public StudentGroup() {
        students = new ArrayList<Student>();
    }
    
    // Метод для добавления студента в группу
    public void add(Student s) {
        students.add(s);
        System.out.println("Добавлен студент: " + s.getFio());
    }
    
    // Метод для удаления студента по ФИО
    public void del(String fio) {
        int p = -1;
        for (int i = 0; i < students.size(); i++)
            if (fio.equalsIgnoreCase(students.get(i).getFio())) 
                p = i;
        
        if (p > -1) {
            String removedName = students.get(p).getFio();
            students.remove(p);
            System.out.println("Удалили студента: " + removedName);
        } else {
            System.out.println("Студент с ФИО '" + fio + "' не найден");
        }
    }
    
    // Метод для вывода всех студентов группы
    public void print() {
        if (students.isEmpty()) {
            System.out.println("В группе нет студентов");
            return;
        }
        
        System.out.println("\n=== СПИСОК СТУДЕНТОВ (всего: " + students.size() + ") ===");
        for (int i = 0; i < students.size(); i++) {
            System.out.println((i + 1) + ". " + students.get(i).toString());
        }
    }
    
    // Метод для получения количества студентов
    public int getSize() {
        return students.size();
    }
    
    // СОРТИРОВКИ С ИСПОЛЬЗОВАНИЕМ КОМПАРАТОРОВ
    
    // Сортировка по курсу (использует первый вариант компаратора)
    public void sortByKurs() {
        Student comparator = new Student();
        students.sort(comparator);
        System.out.println("Сортировка по курсу завершена");
    }
    
    // Сортировка по ФИО (использует статический компаратор)
    public void sortByFio() {
        students.sort(Student.NameComparator);
        System.out.println("Сортировка по ФИО завершена");
    }
    
    // Сортировка по среднему баллу
    public void sortByAverage() {
        students.sort(Student.AverageComparator);
        System.out.println("Сортировка по среднему баллу завершена");
    }
    
    // Геттер для списка студентов (может пригодиться)
    public ArrayList<Student> getStudents() {
        return students;
    }
}

import java.util.*;

public class StudentService {
    private Scanner scanner;
    
    public StudentService() {
        scanner = new Scanner(System.in);
    }
    
    // Метод для создания студента с вводом данных с клавиатуры
    public Student createStudentFromInput() {
        System.out.println("\n=== ВВОД ДАННЫХ СТУДЕНТА ===");
        
        System.out.println("Введите фамилию:");
        String fio = scanner.nextLine();
        
        System.out.println("Введите адрес:");
        String adress = scanner.nextLine();
        
        System.out.println("Введите факультет:");
        String fakulty = scanner.nextLine();
        
        System.out.println("Введите курс:");
        int kurs = scanner.nextInt();
        
        System.out.println("Введите количество оценок:");
        int k = scanner.nextInt();
        
        int[] marks = new int[k];
        System.out.println("Введите " + k + " оценок:");
        for (int i = 0; i < k; i++) {
            marks[i] = scanner.nextInt();
        }
        
        // Очистка буфера
        scanner.nextLine();
        
        return new Student(fio, adress, fakulty, kurs, marks);
    }
    
    // Метод для заполнения группы студентами
    public void fillGroup(StudentGroup group) {
        System.out.println("Введите количество студентов для добавления:");
        int n = scanner.nextInt();
        scanner.nextLine(); // очистка буфера
        
        for (int j = 0; j < n; j++) {
            System.out.println("\n--- Студент " + (j + 1) + " из " + n + " ---");
            Student student = createStudentFromInput();
            group.add(student);
        }
    }
    
    // Метод для удаления студента
    public void removeStudent(StudentGroup group) {
        System.out.println("Введите ФИО студента для удаления:");
        String fio = scanner.nextLine();
        group.del(fio);
    }
    
    // Метод для демонстрации сортировок
    public void demonstrateSorting(StudentGroup group) {
        if (group.getSize() == 0) {
            System.out.println("Нет студентов для сортировки");
            return;
        }
        
        // Сортировка по курсу
        System.out.println("\n--- Демонстрация сортировки по курсу ---");
        group.sortByKurs();
        group.print();
        
        // Сортировка по ФИО
        System.out.println("\n--- Демонстрация сортировки по ФИО ---");
        group.sortByFio();
        group.print();
        
        // Сортировка по среднему баллу
        System.out.println("\n--- Демонстрация сортировки по среднему баллу ---");
        group.sortByAverage();
        group.print();
    }
    
    // Метод для закрытия Scanner
    public void close() {
        scanner.close();
    }
    
    // Геттер для Scanner (на случай если понадобится)
    public Scanner getScanner() {
        return scanner;
    }
}

public class Main {
    public static void main(String[] args) {
        // Создаем объекты
        StudentGroup group = new StudentGroup();
        StudentService service = new StudentService();
        
        System.out.println("=== ПРОГРАММА ДЛЯ РАБОТЫ СО СТУДЕНТАМИ ===");
        System.out.println("Демонстрация работы компараторов\n");
        
        try {
            // Заполняем группу студентами
            service.fillGroup(group);
            
            // Выводим первоначальный список
            System.out.println("\n--- Первоначальный список студентов ---");
            group.print();
            
            // Удаляем студента
            service.removeStudent(group);
            
            // Выводим список после удаления
            System.out.println("\n--- Список после удаления ---");
            group.print();
            
            // Демонстрируем различные сортировки
            service.demonstrateSorting(group);
            
            System.out.println("\n=== ПРОГРАММА ЗАВЕРШЕНА ===");
            
        } finally {
            service.close();
        }
    }
}
