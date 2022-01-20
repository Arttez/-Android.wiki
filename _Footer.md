В приведенном выше коде у вас есть:

Component, интерфейс Entity в шаблоне Composite.
Класс Team реализует Entity. Это Leaf.
Raywenderlich также реализует интерфейс Entity. Это Composite.
Логически и технически организация, в данном случае Raywenderlich, добавляет сущность в команду (Entity to the Team). Вот как вы это используете:

val composite = Raywenderlich("Ray")
val ericTeamComposite = Raywenderlich("Eric")
val aaqib = Team("Aaqib")
val vijay = Team("Vijay")
ericTeamComposite.addTeamMember(aaqib)
ericTeamComposite.addTeamMember(vijay)
composite.addTeamMember(ericTeamComposite)
print(composite.getEntityName()) // Ray, Eric, Aaqib, Vijay