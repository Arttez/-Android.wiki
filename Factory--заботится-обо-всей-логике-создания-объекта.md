Factory
Как следует из названия, Factory заботится обо всей логике создания объекта. В этом шаблоне класс factory контролирует, какой объект создать. Шаблон factory пригодится при работе со многими обычными объектами. Вы можете использовать его там, где не хотите указывать конкретный класс.

Взгляните на код ниже:

// 1
interface HostingPackageInterface {
  fun getServices(): List
}

// 2
enum class HostingPackageType {
  STANDARD,
  PREMIUM
}

// 3
class StandardHostingPackage : HostingPackageInterface {
  override fun getServices(): List {
    return ...
  }
}

// 4
class PremiumHostingPackage : HostingPackageInterface {
  override fun getServices(): List {
    return ...
  }
}

// 5
object HostingPackageFactory {
  // 6
  fun getHostingFrom(type: HostingPackageType): HostingPackageInterface {
    return when (type) {
      HostingPackageType.STANDARD -> {
        StandardHostingPackage()
      }
      HostingPackageType.PREMIUM -> {
        PremiumHostingPackage()
      }
    }
  }
}
Давайте рассмотрим пошагово:

Это базовый интерфейс для всех планов хостинга.
Перечисление (энум) определяет все типы пакетов хостинга.
StandardHostingPackage соответствует интерфейсу и реализует требуемый метод для вывода списка всех служб.
PremiumHostingPackage соответствует интерфейсу и реализует требуемый метод для вывода списка всех сервисов.
HostingPackageFactory - это класс синглтона со вспомогательным методом.
getHostingFrom внутри HostingPackageFactory отвечает за создание всех объектов.
Вы можете использовать это так:

val standardPackage = HostingPackageFactory.getHostingFrom(HostingPackageType.STANDARD)
Это поможет сохранить создание объекта в одном классе. При неправильном использовании класс Factory может раздуться из-за чрезмерного количества объектов. Тестирование затруднится, поскольку класс factory сам отвечает за все объекты.