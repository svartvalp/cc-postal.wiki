# Описание сервиса ms-departure

## Interface summary
| Interface | Description |
| --------- | ----------- |
| DepartureMessageSender | |	 
| DepartureService | |

### Interface DepartureMessageSender

**Method summary**
| Modifier and Type | Method | Description |
| ----------------- | ------ | ----------- |
| void | sendToTopic​(DepartureDto departureDto, java.lang.String topic)| |

### Interface DepartureService

**Method summary**
| Modifier and Type | Method | Description |
| ----------------- | ------ | ----------- |
|DepartureDto |	createDeparture​(DepartureDto departureDto)| |	 
| void	| deleteDeparture​(java.lang.Long id)| |
| java.util.List<DepartureDto>	| getAllDeparturesByNearestUserId​(java.lang.Long nearestUserId) | |	 
| java.util.List<DepartureDto>	| getAllDeparturesByUserId​(java.lang.Long id)| |
| DepartureDto	| getDepartureById​(java.lang.Long id)| |	 
| void	| update​(DepartureDto departureDto)| |


## Class summary
| Class | Description |
| ----- | ----------- |
| DepartureMessageSenderImpl | Сервис для отправки сообщений об отправлениях в Kafka |
| DepartureServiceImpl       | Сервис по работе с отправлениями |
| MessageService| |

### Class DepartureMessageSenderImpl

**Constructor summary**
| Constructor | Description |
| ----- | ----------- |
| DepartureMessageSenderImpl() | |

**Method summary**
| Modifier and Type | Method | Description |
| ----------------- | ------ | ----------- |
| void | sendToTopic​(DepartureDto departureDto, java.lang.String topic)| |

### Class DepartureServiceImpl

**Constructor summary**
| Constructor | Description |
| ----- | ----------- |
| DepartureServiceImpl() | |

**Method summary**
| Modifier and Type | Method | Description |
| ----------------- | ------ | ----------- |
| DepartureDto | createDeparture​(DepartureDto departureDto) | Создать отправление |
| void | deleteDeparture​(java.lang.Long id) | Удалить отправление |
| java.util.List<DepartureDto> | getAllDeparturesByNearestUserId​(java.lang.Long nearestUserId) | Найти все отправления по id ближайшего пользователя |
| java.util.List<DepartureDto> | getAllDeparturesByUserId​(java.lang.Long userId) | Найти все отправления по id юзера |
| DepartureDto | getDepartureById​(java.lang.Long id) | Найти отправление по id |
| void | update​(DepartureDto departureDto) | Изменить отправление |

**Methods inherited from class java.lang.Object**
> clone, equals, finalize, getClass, hashCode, notify, notifyAll, toString, wait, wait, wait


### Class MessageService

**Constructor summary**
| Constructor | Description |
| ----- | ----------- |
| MessageService() | |

**Method summary**
| Modifier and Type | Method | Description |
| ----------------- | ------ | ----------- |
| java.lang.String | getMessage​(java.lang.String message, java.lang.Object... args)| |

**Methods inherited from class java.lang.Object**
> clone, equals, finalize, getClass, hashCode, notify, notifyAll, toString, wait, wait, wait