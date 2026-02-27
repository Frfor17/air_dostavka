Камера\LiDAR(sensor_msgs/Image, PointCloud2) - узел perception_node c OpenCV или YOLO для детекции посылок\людей

Навигация: Nav2 stack (move_base2) для планирования пути в помещение\улице, с AMCL для локализации

Манипуляция: MoveIt2 для рук\захватов, action-серверы типо PickAndPlaceAction


Для минимального нужно будте 8 нод точно
ну или меньше


Идеальный состав нод, излишний:

- perception_node: собирает данные с камер и лидаров, фильтрует
- localization_node: локализует робота по карте, публикует данные из сенсоров
- navigation_node: планирует путь от текущей позы к цели, управляет cmd_vel

- motion_control: преобразует cmd_vel в joint команды для ног\базы, публикует joint_states
- arm_controller_node: планирует траектории для рук, избегает коллизий

- gripper_node управляет захватом, проверяет силу\объект
- object_detector_node детектирует посылки\препятствия на image

- delivery_manager_node координирует ну доставки, подписан на все, направляет задачи
- safety_monitro_node мониторит тревоги


основная проблема не в коде, в стоимости железа