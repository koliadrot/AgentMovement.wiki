**Порядок настройки:**
1. Настроить анимацию перемещения по `Blend-Tree` системе;

![image](https://user-images.githubusercontent.com/31155244/208244272-e69a3a90-2329-4252-9d12-41335869e14d.png)

2. Пометить основной слой анимации галчокой `IK Pass`;

![image](https://user-images.githubusercontent.com/31155244/208244342-552044ba-8840-4cfb-8b42-63ba406f4590.png)

3. Установить на объект гуманоида компонент `Animator`, подключить сам аниматор и аватар;

![image](https://user-images.githubusercontent.com/31155244/208244417-83e42df2-d974-402c-b075-155e7bec418b.png)

4. `Apply Root Motion` автоматически будет выставлен, если на этом объекте будет расположен сценарий с методом `OnAnimatorMove`;

![image](https://user-images.githubusercontent.com/31155244/208244485-63807b12-7bc4-4ccd-928e-4d5facd033ca.png)

5. Обновлять позицию объекта получая данные через `Animator.rootPosition`;

![image](https://user-images.githubusercontent.com/31155244/208244598-aa7edf51-9063-4942-89bf-5d4d12906bde.png)

6. Перемещение возникает за счет следования за колладером агента, предварительно передав координаты в аниматор и проверяя расстояние до объекта с ограничением по его радиусу.

![image](https://user-images.githubusercontent.com/31155244/208244885-cca7c7ac-3f96-458c-a29d-71b14eee86e3.png)

**В проекте есть демо-сцена с виждом от 3-го лица и вид сверху для ознакомления**