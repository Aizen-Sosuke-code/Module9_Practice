using System;
using System.Collections.Generic;

namespace Module09_Practice
{
    // =========================================================
    // 1) FACADE
    // Қонақүй қызметтерін бір интерфейс арқылы басқару
    // =========================================================

    class RoomBookingSystem
    {
        public bool CheckAvailability(string roomType)
        {
            Console.WriteLine($"[RoomBookingSystem] {roomType} типті бөлменің қолжетімділігі тексерілді.");
            return true;
        }

        public void BookRoom(string guestName, string roomType)
        {
            Console.WriteLine($"[RoomBookingSystem] {guestName} үшін {roomType} типті бөлме брондалды.");
        }

        public void CancelRoomBooking(string guestName)
        {
            Console.WriteLine($"[RoomBookingSystem] {guestName} атына жасалған бөлме броні жойылды.");
        }
    }

    class RestaurantSystem
    {
        public void BookTable(string guestName, int persons)
        {
            Console.WriteLine($"[RestaurantSystem] {guestName} үшін {persons} адамға үстел брондалды.");
        }

        public void OrderFood(string guestName, string food)
        {
            Console.WriteLine($"[RestaurantSystem] {guestName} үшін тағамға тапсырыс берілді: {food}.");
        }

        public void CancelTableBooking(string guestName)
        {
            Console.WriteLine($"[RestaurantSystem] {guestName} атына жасалған үстел броні жойылды.");
        }
    }

    class EventManagementSystem
    {
        public void BookConferenceHall(string eventName, int participants)
        {
            Console.WriteLine($"[EventManagementSystem] '{eventName}' іс-шарасына {participants} адамдық зал брондалды.");
        }

        public void OrderEquipment(string equipment)
        {
            Console.WriteLine($"[EventManagementSystem] Құрал-жабдыққа тапсырыс берілді: {equipment}.");
        }

        public void CancelEvent(string eventName)
        {
            Console.WriteLine($"[EventManagementSystem] '{eventName}' іс-шарасы жойылды.");
        }
    }

    class CleaningService
    {
        public void ScheduleCleaning(string roomNumber, string time)
        {
            Console.WriteLine($"[CleaningService] {roomNumber} бөлмесіне уборка {time} уақытына жоспарланды.");
        }

        public void RequestImmediateCleaning(string roomNumber)
        {
            Console.WriteLine($"[CleaningService] {roomNumber} бөлмесіне жедел уборка сұралды.");
        }
    }

    class TaxiService
    {
        public void CallTaxi(string guestName, string destination)
        {
            Console.WriteLine($"[TaxiService] {guestName} үшін такси шақырылды. Бағыт: {destination}.");
        }
    }

    class HotelFacade
    {
        private readonly RoomBookingSystem roomBookingSystem;
        private readonly RestaurantSystem restaurantSystem;
        private readonly EventManagementSystem eventManagementSystem;
        private readonly CleaningService cleaningService;
        private readonly TaxiService taxiService;

        public HotelFacade()
        {
            roomBookingSystem = new RoomBookingSystem();
            restaurantSystem = new RestaurantSystem();
            eventManagementSystem = new EventManagementSystem();
            cleaningService = new CleaningService();
            taxiService = new TaxiService();
        }

        // Бөлме брондау + тамақ + уборка
        public void BookRoomWithFoodAndCleaning(
            string guestName,
            string roomType,
            string food,
            string roomNumber,
            string cleaningTime)
        {
            Console.WriteLine("\n=== Сценарий: Бөлме + тамақ + уборка ===");

            if (roomBookingSystem.CheckAvailability(roomType))
            {
                roomBookingSystem.BookRoom(guestName, roomType);
                restaurantSystem.OrderFood(guestName, food);
                cleaningService.ScheduleCleaning(roomNumber, cleaningTime);
            }
            else
            {
                Console.WriteLine("Бос бөлме табылмады.");
            }
        }

        // Іс-шара ұйымдастыру + қатысушыларға бөлме + құрал-жабдық
        public void OrganizeEventWithRooms(
            string eventName,
            int participants,
            List<string> participantNames,
            string roomType,
            string equipment)
        {
            Console.WriteLine("\n=== Сценарий: Іс-шара ұйымдастыру ===");

            eventManagementSystem.BookConferenceHall(eventName, participants);
            eventManagementSystem.OrderEquipment(equipment);

            foreach (string name in participantNames)
            {
                if (roomBookingSystem.CheckAvailability(roomType))
                {
                    roomBookingSystem.BookRoom(name, roomType);
                }
            }
        }

        // Ресторан + такси
        public void BookRestaurantWithTaxi(
            string guestName,
            int persons,
            string destination)
        {
            Console.WriteLine("\n=== Сценарий: Ресторан + такси ===");

            restaurantSystem.BookTable(guestName, persons);
            taxiService.CallTaxi(guestName, destination);
        }

        // Кеңейтілген функциялар
        public void CancelAllBookings(string guestName, string eventName = null)
        {
            Console.WriteLine("\n=== Сценарий: Броньдарды жою ===");

            roomBookingSystem.CancelRoomBooking(guestName);
            restaurantSystem.CancelTableBooking(guestName);

            if (!string.IsNullOrWhiteSpace(eventName))
            {
                eventManagementSystem.CancelEvent(eventName);
            }
        }

        public void RequestCleaning(string roomNumber)
        {
            Console.WriteLine("\n=== Сценарий: Сұраныс бойынша уборка ===");
            cleaningService.RequestImmediateCleaning(roomNumber);
        }
    }

    // =========================================================
    // 2) COMPOSITE
    // Ұйым құрылымын ағаш түрінде модельдеу
    // =========================================================

    abstract class OrganizationComponent
    {
        public string Name { get; protected set; }

        protected OrganizationComponent(string name)
        {
            Name = name;
        }

        public virtual void Add(OrganizationComponent component)
        {
            throw new NotImplementedException("Бұл элементке ішкі элемент қосуға болмайды.");
        }

        public virtual void Remove(OrganizationComponent component)
        {
            throw new NotImplementedException("Бұл элементтен ішкі элементті өшіруге болмайды.");
        }

        public abstract void Display(int depth);
        public abstract double GetBudget();
        public abstract int GetEmployeeCount();
        public abstract Employee FindEmployee(string name);
        public abstract void GetAllEmployees(List<Employee> employees);
    }

    class Employee : OrganizationComponent
    {
        public string Position { get; private set; }
        public double Salary { get; private set; }

        public Employee(string name, string position, double salary)
            : base(name)
        {
            Position = position;
            Salary = salary;
        }

        public virtual void ChangeSalary(double newSalary)
        {
            Salary = newSalary;
        }

        public override void Display(int depth)
        {
            Console.WriteLine($"{new string(' ', depth)}- Қызметкер: {Name}, Лауазымы: {Position}, Жалақысы: {Salary}");
        }

        public override double GetBudget()
        {
            return Salary;
        }

        public override int GetEmployeeCount()
        {
            return 1;
        }

        public override Employee FindEmployee(string name)
        {
            return Name.Equals(name, StringComparison.OrdinalIgnoreCase) ? this : null;
        }

        public override void GetAllEmployees(List<Employee> employees)
        {
            employees.Add(this);
        }
    }

    // Контрактор: санына кіреді, бірақ бюджетке кірмейді
    class Contractor : Employee
    {
        public Contractor(string name, string position, double fixedPayment)
            : base(name, position, fixedPayment)
        {
        }

        public override double GetBudget()
        {
            return 0;
        }

        public override void Display(int depth)
        {
            Console.WriteLine($"{new string(' ', depth)}- Контрактор: {Name}, Лауазымы: {Position}, Төлемі: бюджетке кірмейді");
        }
    }

    class Department : OrganizationComponent
    {
        private readonly List<OrganizationComponent> children = new List<OrganizationComponent>();

        public Department(string name) : base(name)
        {
        }

        public override void Add(OrganizationComponent component)
        {
            children.Add(component);
        }

        public override void Remove(OrganizationComponent component)
        {
            children.Remove(component);
        }

        public override void Display(int depth)
        {
            Console.WriteLine($"{new string(' ', depth)}+ Бөлім: {Name}");

            foreach (OrganizationComponent component in children)
            {
                component.Display(depth + 4);
            }
        }

        public override double GetBudget()
        {
            double total = 0;

            foreach (OrganizationComponent component in children)
            {
                total += component.GetBudget();
            }

            return total;
        }

        public override int GetEmployeeCount()
        {
            int count = 0;

            foreach (OrganizationComponent component in children)
            {
                count += component.GetEmployeeCount();
            }

            return count;
        }

        public override Employee FindEmployee(string name)
        {
            foreach (OrganizationComponent component in children)
            {
                Employee found = component.FindEmployee(name);
                if (found != null)
                    return found;
            }

            return null;
        }

        public override void GetAllEmployees(List<Employee> employees)
        {
            foreach (OrganizationComponent component in children)
            {
                component.GetAllEmployees(employees);
            }
        }
    }

    // =========================================================
    // 3) CLIENT CODE
    // =========================================================

    class Program
    {
        static void Main(string[] args)
        {
            Console.OutputEncoding = System.Text.Encoding.UTF8;

            // -------------------------------------------------
            // FACADE DEMO
            // -------------------------------------------------
            HotelFacade hotelFacade = new HotelFacade();

            hotelFacade.BookRoomWithFoodAndCleaning(
                guestName: "Magzhan",
                roomType: "Lux",
                food: "Палау мен шай",
                roomNumber: "101",
                cleaningTime: "16:00"
            );

            hotelFacade.OrganizeEventWithRooms(
                eventName: "IT Conference",
                participants: 3,
                participantNames: new List<string> { "Aruzhan", "Dias", "Nursultan" },
                roomType: "Standard",
                equipment: "Проектор, микрофон, колонка"
            );

            hotelFacade.BookRestaurantWithTaxi(
                guestName: "Aigerim",
                persons: 2,
                destination: "Әуежай"
            );

            hotelFacade.RequestCleaning("205");

            hotelFacade.CancelAllBookings(
                guestName: "Magzhan",
                eventName: "IT Conference"
            );

            // -------------------------------------------------
            // COMPOSITE DEMO
            // -------------------------------------------------
            Console.WriteLine("\n\n==========================================");
            Console.WriteLine("ҰЙЫМ ҚҰРЫЛЫМЫ (COMPOSITE)");
            Console.WriteLine("==========================================\n");

            Department company = new Department("Бас компания");

            Department itDepartment = new Department("IT бөлімі");
            Department hrDepartment = new Department("HR бөлімі");
            Department developmentDepartment = new Department("Development бөлімі");

            Employee emp1 = new Employee("Ali", "Backend Developer", 500000);
            Employee emp2 = new Employee("Amina", "Frontend Developer", 450000);
            Employee emp3 = new Employee("Dana", "HR Manager", 350000);
            Employee emp4 = new Employee("Miras", "System Administrator", 400000);
            Contractor contractor1 = new Contractor("Ruslan", "UI/UX Contractor", 300000);

            developmentDepartment.Add(emp1);
            developmentDepartment.Add(emp2);
            developmentDepartment.Add(contractor1);

            itDepartment.Add(developmentDepartment);
            itDepartment.Add(emp4);

            hrDepartment.Add(emp3);

            company.Add(itDepartment);
            company.Add(hrDepartment);

            Console.WriteLine("1) Ұйымның толық құрылымы:");
            company.Display(0);

            Console.WriteLine("\n2) Жалпы бюджет:");
            Console.WriteLine(company.GetBudget());

            Console.WriteLine("\n3) Жалпы қызметкерлер саны:");
            Console.WriteLine(company.GetEmployeeCount());

            Console.WriteLine("\n4) Қызметкерді іздеу:");
            Employee foundEmployee = company.FindEmployee("Ali");
            if (foundEmployee != null)
            {
                Console.WriteLine($"Табылды: {foundEmployee.Name}, {foundEmployee.Position}, {foundEmployee.GetBudget()}");
            }
            else
            {
                Console.WriteLine("Қызметкер табылмады.");
            }

            Console.WriteLine("\n5) Жалақыны өзгерту және бюджетті қайта есептеу:");
            emp1.ChangeSalary(550000);
            Console.WriteLine($"Ali жаңа жалақысы: {emp1.GetBudget()}");
            Console.WriteLine($"Компанияның жаңа бюджеті: {company.GetBudget()}");

            Console.WriteLine("\n6) IT бөліміндегі барлық қызметкерлер:");
            List<Employee> employeesInIT = new List<Employee>();
            itDepartment.GetAllEmployees(employeesInIT);

            foreach (Employee employee in employeesInIT)
            {
                Console.WriteLine($"- {employee.Name} / {employee.Position}");
            }
        }
    }
}
