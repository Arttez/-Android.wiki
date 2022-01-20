Декоратор
Шаблон Decorator динамически наделяет объект дополнительными обязанностями, расширяя его функциональность во время выполнения кода. Взгляните на пример ниже:

//1
interface Salad {
  fun getIngredient(): String
}

//2
class PlainSalad : Salad {
  override fun getIngredient(): String {
    return "Arugula & Lettuce"
  }
}

//3
open class SaladDecorator(protected var salad: Salad) : Salad {
  override fun getIngredient(): String {
    return salad.getIngredient()
  }
}

//4
class Cucumber(salad: Salad) : SaladDecorator(salad) {
  override fun getIngredient(): String {
    return salad.getIngredient() + ", Cucumber"
  }
}

//5
class Carrot(salad: Salad) : SaladDecorator(salad) {
  override fun getIngredient(): String {
    return salad.getIngredient() + ", Carrot"
  }
}
Вот что делает приведенный выше код:

Интерфейс Salad помогает узнать ингредиенты.
Каждому Salad нужна основа. Эта основа - Arugula & Lettuce, то есть PlainSalad.
SaladDecorator помогает добавить больше начинки в PlainSalad.
Cucumber наследуется от SaladDecorator.
Carrot наследуется от SaladDecorator.
Используя класс SaladDecorator, вы можете легко расширить свой салат, не изменяя PlainSalad. Вы также можете удалить или добавить любой декоратор салата во время выполнения. Вот как это использовать:

val cucumberSalad = Cucumber(Carrot(PlainSalad()))
print(cucumberSalad.getIngredient()) // Arugula & Lettuce, Carrot, Cucumber
val carrotSalad = Carrot(PlainSalad())
print(carrotSalad.getIngredient()) // Arugula & Lettuce, Carrot