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