1. Добавить студента в группу - /enrollment/add В теле запроса находится объект student {Фамилия, Имя, Отчество, №Группы}
-.В теле запроса находится объект student {Фамилия, Имя, Отчество, №Группы}
1. Удалить студента из группы - /enrollment/delete {StudentId, GroupID}   (так как студент может быть в двух группах одновременно очно и заочно)
1. Изменить группу у студента - /enrollment/chngStudentGroup {StudentId, oldGroupId, newGroupId}
1. Изменить название группы - /enrollment/chngGroupName {GroupId, newGroupName}
1. Проверить название группы - /enrollment/checkGroupName {GroupID}
1. Отправить Список студентов выбранной группы (учитывая фильтры) - /enrollment/sendGroupStudents {Дата, курс, направление, названия групп}
1. Проверить наличие пустых групп - /enrollment/checkEmptyGroups
1. Сформировать список [группа, в которую будет переведен студент; студент] - /transfer/createListStudents
1. Перевести студентов согласно списку, сформированному выше - /transfer/
1. Сформировать список на отчисление (старшие курсы) - /expulsion/createListStudents
1. Отчислить студентов, согласно списку, сформированному выше - /expulsion/
1. Перевести систему в другой период (зачисление, перевод, отчисление) - /changeSystemPeriod