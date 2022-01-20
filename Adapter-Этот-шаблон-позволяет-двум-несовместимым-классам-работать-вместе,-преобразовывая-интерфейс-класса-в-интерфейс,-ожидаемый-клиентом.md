#Учитывайте бизнес-логику своего приложения. Это может быть Product, User или Tribble. То есть образно это квадратный стержень. Между тем, RecyclerView - это один и тот же базовый объект во всех приложениях Android. Этот шаблон позволяет двум несовместимым классам работать вместе, преобразовывая интерфейс класса в интерфейс, ожидаемый клиентом.
В этой ситуации вы можете использовать подкласс RecyclerView. Adapter и реализовать необходимые методы, чтобы все работало:

class TribbleAdapter(private val tribbles: List) : RecyclerView.Adapter() {
  override fun onCreateViewHolder(viewGroup: ViewGroup, i: Int): TribbleViewHolder {
    val inflater = LayoutInflater.from(viewGroup.context)
    val view = inflater.inflate(R.layout.row_tribble, viewGroup, false)
    return TribbleViewHolder(view)
  }

  override fun onBindViewHolder(viewHolder: TribbleViewHolder, itemIndex: Int) {
    viewHolder.bind(tribbles[itemIndex])
  }

  override fun getItemCount() = tribbles.size
}
#задача адаптера - обработать данные и отправить команду bind в правильный ViewHolder.