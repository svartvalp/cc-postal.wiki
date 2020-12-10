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