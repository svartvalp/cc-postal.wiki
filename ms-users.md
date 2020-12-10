#Описание сервиса ms-users

## Interface summary
| Interface | Description |
| --------- | ----------- |
| UserKafkaService | |	 
| UserService | |

### Interface UserKafkaService

**Method summary**
| Modifier and Type | Method | Description |
| ----------------- | ------ | ----------- |
| void | sendUserData​(UserListDto dto, java.lang.String topic) | |

### Interface UserService

**Method summary**
| Modifier and Type | Method | Description |
| ----------------- | ------ | ----------- |
| org.springframework.http.ResponseEntity<?> | authorization​(UserDto userDto) | |	 
| UserDto | deleteUserById​(java.lang.Integer id) | |	 
| java.util.List<UserDto> | getAllUsers() | |	 
| UserDto | getCurrentUser​(java.lang.String login) | |	 
| UserDto | getUserById​(java.lang.Integer id) | |	 
| UserDto | registerUser​(UserDto userDto) | |
| void | sendLostPassword​(java.lang.String login, java.lang.String userEmail, java.lang.String newPassword) | | 
| UserDto | updateUser​(UserDto userDto) | | 	 


## Class summary
| Class | Description |
| ----- | ----------- |
| MessageService | Сервис для получения локализованных сообщений. |
| UserKafkaServiceImpl | Сервис для отправки данных о пользователях в Kafka |
| UserServiceImpl	| Сервис для работы с пользователями |

### Class MessageService

**Constructor summary**
| Constructor | Description |
| ----- | ----------- |
| MessageService() | |

**Method summary**
| Modifier and Type | Method | Description |
| ----------------- | ------ | ----------- |
| java.lang.String | getMessage​(java.lang.String property) |

**Methods inherited from class java.lang.Object**
> clone, equals, finalize, getClass, hashCode, notify, notifyAll, toString, wait, wait, wait

### Class UserKafkaServiceImpl

**Constructor summary**
| Constructor | Description |
| ----- | ----------- |
| UserKafkaServiceImpl() | |

**Method summary**
| Modifier and Type | Method | Description |
| ----------------- | ------ | ----------- |
| void | sendUserData​(UserListDto dto, java.lang.String topic) |

**Methods inherited from class java.lang.Object**
> clone, equals, finalize, getClass, hashCode, notify, notifyAll, toString, wait, wait, wait

### Class UserServiceImpl

**Constructor summary**
| Constructor | Description |
| ----- | ----------- |
| UserServiceImpl() | |

**Method summary**
| Modifier and Type | Method | Description |
| ----------------- | ------ | ----------- |
| org.springframework.http.ResponseEntity<?> | authorization​(UserDto userDto) | Авторизация пользователя |
| UserDto | deleteUserById​(java.lang.Integer id) |Удаление пользователя по id |
| java.util.List<UserDto> | getAllUsers() | Получение списка всех пользователей |
| UserDto | getCurrentUser​(java.lang.String login) |Получение информации о пользователе |
| UserDto | getUserById​(java.lang.Integer id) | Поиск пользователя по id |
| UserDto | registerUser​(UserDto userDto) | Регистрация пользователя |
| void | sendLostPassword​(java.lang.String login, java.lang.String userEmail, java.lang.String newPassword) | Отправка нового пароля, если пользователь забыл пароль |
| void | sendMessage​(java.lang.String from, java.lang.String to, java.lang.String subject, java.lang.String text) | Отправка сообщения по электронной почте |
| UserDto | updateUser​(UserDto userDto)	| Изменение пользователя |

**Methods inherited from class java.lang.Object**
> clone, equals, finalize, getClass, hashCode, notify, notifyAll, toString, wait, wait, wait
