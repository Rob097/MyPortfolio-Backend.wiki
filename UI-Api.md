# Ui-Api Module
This is the wiki of the Ui-Api module. This module contains all the elements used from the BE to communicate properly with the FE and with the external world in general thanks to CRUD calls.

## Utils
In the utils folder there are a huge amount of classes and methods extremely useful used in this module. For example it contains all the interfaces used by controllers and mappers and views but also the cookieHelper and SortHelper and all the classes used to encapsulate some messages that we want to send to the FE along the response content itself.

## DTOs
The dto folder is divided in two macro categories: **Modules** and **Mappers**.
The **Modules** are the modules that represent the class for the FE side. In fact, as a convention, we don't want to use the same module to work in the BE and also to present the information to the FE so, we create a second class for each kind of object but only with the information that we actually want to send to the FE or in general to the caller. In order to pass from a DTO to a _value object_ (classes of BE) or vice versa, we use the mapper.
The **Mappers** are special classes used to create a DTO from a VO or to create a VO from a DTO. As you can see there are two kinds of mappers: **Mappers** and **RMappers**. The Mappers are used to transform a DTO into a brand-new VO while a RMapper is used to trasform a VO into a DTO.

## Controllers