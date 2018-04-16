## Pre-requisite

* Downlaod and Install [Java](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) (JDK version 1.8 Windows x64)
* Download and Install [STS IDE](https://spring.io/tools/sts/all)
* Download and Install [Git](https://git-scm.com/)
* Download and Install [SourceTree](https://www.sourcetreeapp.com/) (recommended, we need to use Git Flow) 
* Download and Install [ConEmu](https://www.fosshub.com/ConEmu.html)
* Download and Install [Gradle](https://docs.gradle.org/4.6/userguide/installation.html) (Version 4.0 ++, manual installation recommended)


> **Learn more about gradle**
> 
> What is gradle ?
    Build automation tool 
> Common Usage:
    $ gradle --help
    $ gradle <task>
          example: gradle clean build –x test
    $ gradle  –P<projectproperties=properties>
          example: gradle  –PprojectName=demo


## Initialization
1.  Clone latest iBackendTemplate from git
    Git Repo ： [iBackendTemplate](http://git.pm.bwoilmarine.com/Brightoil-Marine-Online/iBackendTemplate)
2.  Run : `gradle initProject -PprojectName=YourProjectName`<br/>
    newly created project will be located in iBackendTemplate folder if successfully 
   ** Note: Project name only allow lower case letters**
    ![Execute initProject task](https://i.imgur.com/h5KQvj9.png)   
3.  Copy newly created project into your workspace and import into IDE 
    * Install iBackendInstrument on IDE if not installed before<br/>
        Double-click iBackendInstrument.jar<br/>
        Please refer to [install iBackendInstrument](https://projectlombok.org/setup/eclipse) for details
    * Uninstall iBackendInstrument on IDE<br/>
        Double-click iBackendInstrument.jar<br/>
        Click highlighted yellow below ![Uninstall lombok on IDE](https://i.imgur.com/mJzjKgY.png) 
4.  Copy env.properties into drive root directory where your project located

    * Example : if your project is located at D:\projects, copy env.properties to D:\
    * More about env.properties, environment properties file, including datasource configuration, will be replaced when deployed into SIT, UAT or production

    > **Learn more about iBackendInstrument**, pls refer to the end of current page

## Datasource set up

Note:  **(Primary key auto increment is prohibited !!!!!)** <br/>
      
        
#### prepare database schema
Note: Database shema name must the same with project name
```
CREATE SCHEMA `sample`
```

#### prepare city data
```
DROP TABLE IF EXISTS `city`;
CREATE TABLE `city` (
  `id` bigint(18) NOT NULL,
  `name` varchar(64) DEFAULT NULL,
  `img` varchar(128) DEFAULT NULL,
  `updated` timestamp NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

INSERT INTO `city` VALUES 
    (190367522158018562,'Singapore','/assets/singapore.jpg','2018-03-26 15:16:20'),
    (190367561232154626,'Johor Bahru','/assets/jb.jpg','2018-03-26 15:16:20'),
    (190367580274294786,'Kuala Lumpur','/assets/kl.jpg','2018-04-10 13:16:54'),
    (190367590122520578,'Bei Jing','/assets/bj.jpg','2018-03-24 18:22:59');
```

#### prepare weather data
```
DROP TABLE IF EXISTS `weather`;
CREATE TABLE `weather` (
  `id` varchar(64) NOT NULL,
  `city` varchar(64) DEFAULT NULL,
  `name` varchar(64) DEFAULT NULL,
  `img` varchar(128) DEFAULT NULL,
  `degree` varchar(32) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

INSERT INTO `weather` VALUES 
    ('190391294550343682','Singapore','Day Cloudy','https://image.ibb.co/hbAgtS/day_cloudy.gif','39'),
    ('190391304482455554','Johor Bahru','Night Shower','https://image.ibb.co/kVxSYS/night_shower.gif','35'),
    ('190391313038835714','Kuala Lumpur','Night Cloudy','https://image.ibb.co/kitO7n/night_cloudy.gif','34'),
    ('190391322769620994','Bei Jing','Day Shower','https://image.ibb.co/gTfQL7/day_shower.gif','32');
```

## Create Model
ORM generate entity from table
```
$ gradle table
``` 
ORM generate joint table record from sql file

```
$ gradle record -PfileName=TestRecord.sql
```
Note: '\src\test\resources\codegen\query' is the place to put .sql file
Constraints : 1 sql file per run, 1 sql statement in 1 sql file
               
## Create Dao
#### use native sql query
```
SQLQuery.sql(City.class,"select * from city LIMIT ? OFFSET ?" , pageSize, start).all();
SQLQuery.sql(City.class,"select * from city").all().size();
```
update() -- Issue a single SQL update operation (such as an insert, update or delete statement) via a prepared statement, binding the given arguments.

exec() -- Issue a single SQL execute, typically a DDL statement

#### use Active Record query

* **static method**

    ```
    City.where("name = ?", name).first();
    City.deleteById(190391294550343682L);
    City.findById(190391294550343682L);
    ```
        
* **object method**

    ```
    City city = new City ();

    city.saveOrUpdate();
    // get all non-deleted record
    city.where("deleted = ?", 0).all(); 
    // use match
    city.setName("Singapore");
    city.match().count();
    ```
        
## Create Service
As shown in sample project, following annotation is necessary

```
@Component
@Transactional
```
## Create Controller
As shown in sample project, following annotation is necessary

```
@RestController
@RequestMapping("{/cities}")
@Transactional
```
## Implement Listener
Sample for firing an event/cancel event

```
eventMgr.fireEvent("CreateCity", city);
eventMgr.cancelEvent("CreateCity", cityId);
```

Sample of an event listener. Implementation of interface EventListener and annotation of @Component, @EventName are required for this listener to function correctly.

```
@Component
@EventName("CreateCity")
@Transactional
public class CreateCityListener implements EventListener<City>{
	@Override
	public void onEvent(City city) {
        city.saveOrUpdate();
	}
}
```

Sample of an event cancel listener. Implementation of interface CancelEventListener and annotation of @Component, @EventName are required for this listener to function correctly.

```
@Component
@EventName("CreateCity")
@Transactional
public class CancelCreateCityListener implements CancelEventListener<Long>{
	@Override
	public void onCancel(Long id) {
		City.deleteById(id);
	}
}
```

## Start your application
#### Run
* **Command Line**
```
    gradle bootRun
```
* **IDE**
![Run through IDE](https://i.imgur.com/7w896mA.png)
#### Debug
![Debug through IDE](https://i.imgur.com/rEKgQQD.png)

## FAQ
#### Q1: Import error
![Error import](https://i.imgur.com/mhTv5os.png)

**Solution:**

![Import Solution](https://i.imgur.com/hi0cVVH.png)

#### Q2: CRUD mehtod is not auto-generated or @Id is not generated

**Solution:** primary key must be set in SQL script, and name must be 'id'

#### Learn more about iBackendInstrument
 > iBackendInstrument is a customized of Lombok.</br>
 > Lombok is powerful tool to reduce boilerplate code, code auto-generation 

 **Without Lombok annotation**
 ![Without Lombok](https://i.imgur.com/4Kc4hai.png)

 **Add @FieldDefaults**
 ![Add @FieldDefaults](https://i.imgur.com/4LC7I4M.png)

 **Add @Data**
 ![Add @Data](https://i.imgur.com/q78rsoE.png)

 **Add @Table**
 ![Add @Table](https://i.imgur.com/qVpfTT6.png)