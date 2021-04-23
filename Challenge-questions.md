## Challenge questions of "Building a Spring Boot App" lab
(Spring Boot related)
- What are the main features of Spring Boot?
- What is a fat jar?  How does Spring Boot create one?
- How does Spring Boot helps with dependency management?
- What does `@SpringBootApplication` do?
(Spring related)
- When do you use @Component annotation?
- When do you use @Autowired annotation?
(Cloud native development)
- What is 12 factor app?  (Google it)
- One of the features of Spring Boot (actually through
  the Spring Boot Maven/Gradle plugin) is to create a fat jar
  that contains everything including Tomcat.
  Among the 12 factors, which factor is relevant to
  creating and deploying the same fat jar over different
  deployment environment?
(PCF related)
- Why do we use "--random-route" in our lab? What happens if you forget it?
- Why do we use "--no-start"?  What happens if you forget it?
- Try the following cf command

## Challenge questions of "Configuring an App" lab
(Please do these challenge questions after you do the Extra)
- Do we have to do “cf restage pal-tracker” when we set a
  new environment variable WELCOME_MESSAGE in PCF? Or
  Or would "cf restart pal-tracker" be sufficient?
- What could be the use cases where you will have to do
  “cf restage” (as opposed to “cf restart”)?
- (Related question to the above) What are the differences
  among 3 different ways of deploying an application
  on PCF - "pushing", "restaging", and "restarting"?
- What are the environment variables that PCF automatically
  create for your application instance?
- What are the examples of PCF log types? (Google “PCF log types”)
- Try to use “create-app-manifest” command to capture
  the metadata of your running app into a file and try
  to use that file to deploy the pal-tracker application again
- If you remove "random-route: true" from your manifest.yml
  file and then do "cf push", will it work or will it
  fail due to "The host is taken: pal-tracker" error? Why?
  What happens if you delete the pal-tracker application by
  "cf delete pal-tracker" first and then "cf push" again?

Configuration Drift
http://kief.com/configuration-drift.html
SnowflakeServer from Martin Fowler
https://martinfowler.com/bliki/SnowflakeServer.html
kief.com
Configuration Drift - kief.com
In my previous article on the server lifecycle I mentioned ConfigurationDrift. Configuration Drift is the phenomenon where servers in an …
martinfowler.commartinfowler.com
bliki: SnowflakeServer
a bliki entry for SnowflakeServer

## Challenge questions of "Deployment Pipelines" lab
(Cloud native development)
-   What is the factor (among the 12 factors) that is relevant to
    using a pipeline for deploying an application (instead of you
    manually "cf push'ing" yourself?
(Routing)
-   What makes up a route?  (It is made of [??]+ {??]).
-   We know multiple routes can be assigned to an application.
    Now can a route be assigned to multiple applications?
    [Ref: https://docs.cloudfoundry.org/devguide/deploy-apps/routes-domains.html]
-   Can a route exist without an application associated with it?
    (See “cf routes” and “cf create-route” commands.)
-   What could be the use case of "cf create-route"?
-   When you add a new route to an application using "map-route"
    command, do you have to "restart" or "restage" an application?
-   What is "cf" command to delete all routes that are not
    associated with any apps?-   Can you describe which PCF component (inside Diego Cell)
    in the following [picture - scroll down a bit to see it](https://docs.cloudfoundry.org/concepts/diego/diego-architecture.html) responsible for
    updating the routing table that is being used by "GoRouter"
    whenever a new instance is created
    or old instance gets destroyed?
(Blue Green deployment mechanics)
-   Anybody knows what “blue-green-deployment” is?
-   Speaking of “blue-green deployment”, anybody can think of conceptual
    steps you would take in order to achieve it in PCF environment?
-   How can we control the ratio of the traffic between V1.0.1 (blue)
    vs. V1.0.2 (green) in PCF environment?
-   There is a blue-green deployment cloud foundry plugin available to
    automate the process with smoke test
    [blue-green-deployment plugin](https://docs.cloudfoundry.org/devguide/deploy-apps/blue-green.html)
(Blue green deployment strategies)
-   Is blue-green deployment suitable for major feature change?
-   What are the challenges for doing blue-green deployment?
## Challenge exercise
-  Exercise blue-green deployment by creating "pal-tracker2"
   with WELCOME_MESSAGE of "Hello from the review environment2"
-  For the sake of quick deployment, use "cf push" command instead of using
   pipeline

https://martinfowler.com/bliki/ContinuousIntegrationCertification.html
martinfowler.commartinfowler.com
bliki: ContinuousIntegrationCertification
Jez Humble designed a simple, three-part certification test for people doing Continuous Integration. Few pass it.

## Challenge Questions of "REST" lab
**(Testing)**
-  What are the differences between unit testing and integration
   testing? Between integration testing and end-to-end testing?
   What are their trade-off's?
-  What is slice testing in the context of Spring testing framework?
   What are the examples of slice testing?
-  In “pal-tracker” project, which tests are unit tests?
   integrating tests or pusedo end-to-end tests?
-  Can you do “integration” or “pseudo end-to-end” testing as part
   of CI/CD pipeline?
-  From unit-testing standpoint, why constructor injection
   is preferred over field injection?
-  What is the difference between stubbing and mocking?
   When do you want use stubbing over mocking and vice-versa?
-  What are the down-sides of using test doubles such as
   stubbing or mocking?
**(Testing strategies)**
-  If you have classes with dependency relationship as following
   (Class A has dependencies class B and C and class B
   has a dependency D, in other words, class A and B has
   dependencies while class C has no dependencies),
   which class do you want to do Unit testing and
   which classes you want to do integration testing?
   ```
               ______
               | A  |
               ------
                 |
                 /\
                /  \
            -----  -----
            | B |  | C |
            -----  -----
              |
              /
            -----
            | D |
            -----
   ```
-  What about a class that depends on backing services such
   as databases? How will you perform the integration testing?
**(Spring testing)**
-  What are differences between `RestTemplate` vs `TestRestTemplate`?
-  When do you want to use `@SpringBootTest` vs
   `@ContextConfiguration` for your integration testing
   that involves Spring application context (so that your
   test code have access of Spring beans)?
-  Speaking of the testing of controller code, there are three
   different options you can use as following: What are the
   trade-off's of each testing scheme?
   - Option #1: create POJO test that just test the controller business logic
   - Option #2: use MockMvc to test the interaction with the Mvc layer
   - Option #3: use pseudo end-to-end testing using the
     `@SpringBootTest(webEnvironment = RANDOM_PORT)` and
     `TestRestTemplate`
**(pal-tracker codebase)**
-  Why `TimeEntryControllerTest` code needs mocking while
   `InMemoryTimeEntryRepositoryTesting` code doesn’t?
-  What is the reason controller `TimeEntryControllerTest` code
   has `verify` method?
**(Spring)**
-  What happens to the in-memory data when the application
   instances come and go?
-  What is the another way of creating `InMemoryTimeEntryRepository`
   bean other than using `@Bean` in the configuration class?
   What would be pros and cons of each approach?
**(Design principles)**
-  What does SOLID (design principles) stand for?
-  What are the examples of “Open for extension Closed
   for modification” design principle in the
   “pal-tracker” project?

Example code of Slice testings: Web slice, Service slice, Repository slice, Caching slice
https://github.com/sashinpivotal/spring-boot-tdd 

A couple of CF plugins I would recommend to install: “open” and “mysql” from https://plugins.cloudfoundry.org/
- “open”plugin opens a browser for you with the right route by typing “cf open pal-tracker”
- “mysql” plugin lets you access the mysql database service in the same way you were able to access your local mysql database by “cf mysql tracker-database”.
The installation instruction is right there in the website above. But they are as following:
```
cf install-plugin -r CF-Community "open"
cf install-plugin -r CF-Community "mysql-plugin"
```
```
$ cf mysql tracker-database
mysql> show databases;
+---------------------+
| Database            |
+---------------------+
| information_schema  |
| cf_metadata         |
| mysql               |
| performance_schema  |
| service_instance_db |
| sys                 |
+---------------------+
6 rows in set (0.05 sec)
mysql> use service_instance_db;
Reading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A
Database changed
mysql> show tables;
+-------------------------------+
| Tables_in_service_instance_db |
+-------------------------------+
| flyway_schema_history         |
| time_entries                  |
+-------------------------------+
2 rows in set (0.05 sec)
mysql> select * from time_entries;
Empty set (0.05 sec)

I meant to send the following reference materials regarding "REST" lab:
- [Understanding API-First development](https://tanzu.vmware.com/developer/guides/microservices/api-first-development/)
- [Modernization with Consumer Driven Contracts](https://tanzu.vmware.com/developer/guides/microservices/consumer-driven-contracts/)
- [Spring Cloud Contract](https://spring.io/projects/spring-cloud-contract) (edited) 
tanzu.vmware.comtanzu.vmware.com
Understanding API-First Development
API-First approach development allows API teams design-driven development, API governance, and agility in incorporating changes.

tanzu.vmware.com
Modernization with Consumer Driven Contracts
There are multiple approaches to modernizing applications and defining APIs. This guide describes the consumer driven contracts approach. The guide Understanding API-First Development describes an alternative approach. The consumer driven contracts approach may be useful when a team is building many related services at the same time as part of a modernization effort, and your team knows the “domain language” of the bounded context, but doesn’t know the individual properties of each aggregate and event payload. spring.io
Spring Cloud Contract
Level up your Java code and explore what Spring can do for you.

## Reference materials of Migration
(schema migration)
- [Evolutionary Database Design](https://martinfowler.com/articles/evodb.html)
- [Refactoring Databases: Evolutionary Databases Summary](https://databaserefactoring.com/SplitColumns.html)
- [Migration strategies](https://github.com/pivotal-bill-kable/spring-cloud-flyway-migration-demo)
(data migration)
- [Data Migration strategies and best practices](https://www.talend.com/resources/understanding-data-migration-strategies-best-practices/)
martinfowler.commartinfowler.com
Evolutionary Database Design
Techniques to allow you to evolve the schema and contents of a production database (55 kB)
https://martinfowler.com/articles/evodb/card.png
databaserefactoring.com
A collection of database refactoring patterns and database development practices to enable evolutionary database design. An essential practice to enable Continuous Delivery
Talend Real-Time Open Source Data Integration SoftwareTalend Real-Time Open Source Data Integration Software
Data Migration: Strategy and Best Practices - Talend
Data migration is the process of moving data from one system to another. See why it’s important, and get best practices and key steps.

## Referenece materials on JDBC lab
- [Domain-driven design with relational database using Spring Data JDBC](https://www.youtube.com/watch?v=GOSW911Ox6s&ab_channel=SpringDeveloper)
  - Talks about ORM complexities and they can be addressed by Spring Data JDBC
- [The new kid on the block: Spring Data JDBC] (https://www.youtube.com/watch?v=AnIouYdwxo0&ab_channel=SpringDeveloper)
- [Stop using JPA/Hibernate](https://www.stemlaur.com/blog/2021/03/30/tech-hibern-hate/)
YouTubeYouTube | SpringDeveloper
Domain-Driven Design with Relational Databases Using Spring Data JDBC 

YouTubeYouTube | SpringDeveloper
The New Kid on the Block: Spring Data JDBC 

https://tanzu.vmware.com/content/slides/pcf-platform-monitoring-with-prometheus-and-grafana
PCF Platform Monitoring with Prometheus and GrafanaPCF Platform Monitoring with Prometheus and Grafana
PCF Platform Monitoring with Prometheus and Grafana
SpringOne Platform 2017 Alan Strader, Northern Trust; Jamie Christian, Northern Trust "This presentation will cover Northern Trust's platform monitoring solution which is Grafana, Prometheus and Aler (73 kB)

If you get to the Auto Scaling lab, step 1 will tell you to download and install the plugin.  The link to the instructions is broken at the moment - you can install the plugin with the following steps on your remote desktop:
cd ~/Downloads
wget https://github.com/billkable/patch-cnd-remote-desktop/raw/main/autoscaler-for-pcf-cliplugin-linux64-binary-2.0.233
cf install-plugin autoscaler-for-pcf-cliplugin-linux64-binary-2.0.233 -f
cd ~/workspace/pal-tracker

App Continuum Slide deck
https://deck.appcontinuum.io/ (edited) 
4:39
App Continuum website:
https://www.appcontinuum.io/
Application continuum
Application continuum - evolution of a cloud native architecture
The application continuum describes the evolution of a cloud native architecture. This website and codebase will make you a better developer. (100 kB)
http://www.appcontinuum.io/images/app-continuum-logo-white.png

Sang Shin  4:57 PM
https://blogs.oracle.com/developers/fallacies-of-distributed-systems
blogs.oracle.comblogs.oracle.com
Fallacies of distributed systems
This post describes the eight fallacies of distributed systems. These fallacies were statements made by Peter Deutsch and others at Sun Microsystems, and they explain the false assumptions that people make about distributed systems. (363 kB)
https://cdn.app.compendium.com/uploads/user/e7c690e8-6ff9-102a-ac6d-e4aebca50425/01dcba6f-7a49-478a-ad50-cdba5f93e3d9/File/dfc559773262ac3d811e4e2303f8c715/photo_1547893547_7c2ab2cc9689.jpeg

Bill Kable  5:25 PM
TAS Overview Google Slides: https://docs.google.com/presentation/d/1tvXFgvV27bGYRVB3eqUIA8CcqdwjQc_HLt-0k-LrK0Y/edit#slide=id.g7ea4a9dfdf_0_1813

Larry Zhang  7:20 AM
HI, Bill, we chatted yesterday on the race condition on the update and you mentioned one tool call SOGA, can you spell it here? I think I got a spelling error so I can't find it out on the internet. Thx

Sang Shin  8:06 AM
It is "SAGA". https://microservices.io/patterns/data/saga.html
microservices.io
Microservices Pattern: Sagas
Implement transactions using a saga, which is sequence of local transactions (1 MB)
http://microservices.io/i/data/saga.jpg

AtchutaGowtham  8:53 AM
Hi Sang, Good Morning, what is the folder structure pattern name which you showed us yesterday ?


12 replies
Last reply today at 9:53 AMView thread

Sang Shin  10:04 AM
https://tanzu.vmware.com/developer/
tanzu.vmware.comtanzu.vmware.com
VMware Tanzu Developer Center
VMware Tanzu Developer Center provides tools for DevOps engineers, automation experts, and developers. Explore blog postings, guides, code samples, and more. (135 kB)


