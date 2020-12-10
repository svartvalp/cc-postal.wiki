# Описание сервиса ms-navigation

## Interface summary

| Interface | Description |
| --------- | ----------- |
| DepartureMessageSender | |	 
| DepartureService | |	 
| DirectionsService | |	 
| GeocodeService | |	 
| GeoService | |	 
| MessageService | |	 
| UserListMessageSender | |

### Interface DepartureMessageSender

**Method summary**
| Modifier and Type | Method | Description |
| ----------------- | ------ | ----------- |
| void | sendToTopic​(DepartureDto departureDto, java.lang.String topic) | |

### Interface DepartureService

**Method summary**
| Modifier and Type | Method | Description |
| ----------------- | ------ | ----------- |
| void | countArrivingDateAndSend​(DepartureDto departureDto) | | 
| void | findNearestUserFromUsersAndSend​(UserListDto userListDto)| |	 
| Departure | saveDeparture​(DepartureDto departureDto) | | 

### Interface DirectionsService

**Method summary**
| Modifier and Type | Method | Description |
| ----------------- | ------ | ----------- |
| java.util.List<RouteDto> | getDirections​(java.lang.Double fromLongitude, java.lang.Double fromLatitude, java.lang.Double toLongitude, java.lang.Double toLatitude) | | 
| java.lang.Long	| getDuration​(java.lang.Double fromLongitude, java.lang.Double fromLatitude, java.lang.Double toLongitude, java.lang.Double toLatitude) | |

### Interface GeocodeService

**Method summary**
| Modifier and Type | Method | Description |
| ----------------- | ------ | ----------- |
| PointDto | getPointByCoordinates​(java.lang.Double longitude, java.lang.Double latitude) | |	 
| java.util.List<PointDto> | getPointsByName​(java.lang.String name) | |


### Interface GeoService
**Method summary**
| Modifier and Type | Method | Description |
| ----------------- | ------ | ----------- |
| java.util.List <RouteDto> | getDirections​(java.lang.Double fromLongitude, java.lang.Double fromLatitude, java.lang.Double toLongitude, java.lang.Double toLatitude) | |	 
| java.lang.Long | getDuration​(java.lang.Double fromLongitude, java.lang.Double fromLatitude, java.lang.Double toLongitude, java.lang.Double toLatitude) | |	 
| PointDto | getPointByCoordinates​(java.lang.Double longitude, java.lang.Double latitude) | |	 
| java.util.List<PointDto> | getPointsByName​(java.lang.String name) | |


### Interface MessageService

**Method summary**
| Modifier and Type | Method | Description |
| ----------------- | ------ | ----------- |
| java.lang.String | getMessage​(java.lang.String property) | |

### Interface UserListMessageSender

**Method summary**
| Modifier and Type | Method | Description |
| ----------------- | ------ | ----------- |
| void | sendToTopic​(UserListDto userListDto, java.lang.String topic) | |

## Class summary
| Class | Description |
| ----- | ----------- |
| DepartureMessageSenderImpl | Сервис для отправки информаации об отправлении в брокер сообщений Kafka |
| DepartureServiceImpl | Сервис по работе с отправлениями, подсчету даты, нахождению ближайшего пользователя |
| GeoServiceImpl | Сервис по работе с геоданными |
| MapboxDirectionsService | Сервис по определению пути между двумя точками |
| MapboxGeocodeService | Сервис по геокодингу |
| MessageServiceImpl | Сервис по локализацией сообщений |
| UserListMessageSenderImpl | Сервис по отправке информции о пользователе в Kafka| 


### Class DepartureMessageSenderImpl

**Constructor summary**
| Constructor | Description |
| ----- | ----------- |
| DepartureMessageSenderImpl()	 | |

**Method summary**
| Modifier and Type | Method | Description |
| ----------------- | ------ | ----------- |
| void | sendToTopic​(DepartureDto departureDto, java.lang.String topic) | |

**Methods inherited from class java.lang.Object**
> clone, equals, finalize, getClass, hashCode, notify, notifyAll, toString, wait, wait, wait

### Class DepartureServiceImpl

**Constructor summary**
| Constructor | Description |
| ----- | ----------- |
| DepartureServiceImpl() | |

**Method summary**
| Modifier and Type | Method | Description |
| ----------------- | ------ | ----------- |
| void | countArrivingDateAndSend​(DepartureDto departureDto) | Подсчет даты прибытия и отправка в Kafka |
| void | findNearestUserFromUsersAndSend​(UserListDto userListDto) | Нахождение ближайшего пользователя и отправка в Kafka |
| Departure | saveDeparture​(DepartureDto departureDto) | Сохранение отправления |

**Methods inherited from class java.lang.Object**
> clone, equals, finalize, getClass, hashCode, notify, notifyAll, toString, wait, wait, wait

### Class GeoServiceImpl

**Constructor summary**
| Constructor | Description |
| ----- | ----------- |
| GeoServiceImpl() | |

**Method summary**
| Modifier and Type | Method | Description |
| ----------------- | ------ | ----------- |
| java.util.List<RouteDto> | getDirections​(java.lang.Double fromLongitude, java.lang.Double fromLatitude, java.lang.Double toLongitude, java.lang.Double toLatitude) | Нахождение пути между двумя точками |
| java.lang.Long | getDuration​(java.lang.Double fromLongitude, java.lang.Double fromLatitude, java.lang.Double toLongitude, java.lang.Double toLatitude) |	 
| PointDto | getPointByCoordinates​(java.lang.Double longitude, java.lang.Double latitude) | Нахождение точки по координатам |
| java.util.List<PointDto> | getPointsByName​(java.lang.String name) | Нахождение точек по названию - геокодинг |


**Methods inherited from class java.lang.Object**
> clone, equals, finalize, getClass, hashCode, notify, notifyAll, toString, wait, wait, wait

### Class MapboxDirectionsService

**Constructor summary**
| Constructor | Description |
| ----- | ----------- |
| MapboxDirectionsService() | |

**Method summary**
| Modifier and Type | Method | Description |
| ----------------- | ------ | ----------- |
| java.util.List<RouteDto> | getDirections​(java.lang.Double fromLongitude, java.lang.Double fromLatitude, java.lang.Double toLongitude, java.lang.Double toLatitude) | Получение путей между двумя точками |
| java.lang.Long | getDuration​(java.lang.Double fromLongitude, java.lang.Double fromLatitude, java.lang.Double toLongitude, java.lang.Double toLatitude) | Нахождение длительности пути |

**Methods inherited from class java.lang.Object**
> clone, equals, finalize, getClass, hashCode, notify, notifyAll, toString, wait, wait, wait

### Class MapboxGeocodeService

**Constructor summary**
| Constructor | Description |
| ----- | ----------- |
| MapboxGeocodeService() | |

**Method summary**
| Modifier and Type | Method | Description |
| ----------------- | ------ | ----------- |
| PointDto | getPointByCoordinates​(java.lang.Double longitude, java.lang.Double latitude) | Получение точки по координатам |
| java.util.List<PointDto> | getPointsByName​(java.lang.String name) | Геокодинг - получение информации о точке по координатам |

**Methods inherited from class java.lang.Object**
> clone, equals, finalize, getClass, hashCode, notify, notifyAll, toString, wait, wait, wait

### Class MessageServiceImpl

**Constructor summary**
| Constructor | Description |
| ----- | ----------- |
| MessageServiceImpl() | |

**Method summary**
| Modifier and Type | Method | Description |
| ----------------- | ------ | ----------- |
| java.lang.String | getMessage​(java.lang.String property) | |

**Methods inherited from class java.lang.Object**
> clone, equals, finalize, getClass, hashCode, notify, notifyAll, toString, wait, wait, wait

### Class UserListMessageSenderImpl

**Constructor summary**
| Constructor | Description |
| ----- | ----------- |
| UserListMessageSenderImpl() | |

**Method summary**
| Modifier and Type | Method | Description |
| ----------------- | ------ | ----------- |
| void | sendToTopic​(UserListDto userListDto, java.lang.String topic) | |

**Methods inherited from class java.lang.Object**
> clone, equals, finalize, getClass, hashCode, notify, notifyAll, toString, wait, wait, wait