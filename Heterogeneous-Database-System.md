# Why?
I just wanted to end my over-extended stay at University with a bang. You know, something to tell the kids about.

Anyhow...

This project was made as a part of my Master's degree thesis. The thesis topic was *A heterogeneous database system*.
The idea of the thesis was to research the techniques and technologies which are (and could be) involved in developing such a system. 

The result of my research was a theoretical system architecture which I was supposed to follow in order to build a working prototype.

# A what now??
*A heterogeneous database system* is a database system that is tasked with integrating and homogenizing two or more database systems of different vendors (MySQL, PostgreSQL, DB2, MSSQL, etc.). It acts as an intermediary layer between a user application and a set of databases. This application sees the whole database set as a homogeneous whole (it can't tell whether a table is coming from a MySQL or PostgreSQL database).

![](https://github.com/JurajDoncevic/hdbs/blob/master/wiki/hdbs_general.png)

In layman's terms - I'm trying to trick you into thinking that you are working on a single (suspiciously large) database. I also have to make sure that the local databases and their local users don't notice anything looking awry.

If we are going to go all scientific on this - the system I developed is a **Centralized Heterogeneous Multi-Database System**. These kinds of systems fall into a few categories according to their distribution of access points, autonomy of local systems and heterogeneity of local systems. This is presented in the table below:


| Heterogeneity of local systems | Distribution of access points | Autonomy of local systems |
|-------------------------------|-------------------------------|---------------------------|
| Homogeneous                   | Centralized                   | Multi-Database            |
| Heterogeneous                 | Distributed                   | Federated                 |

And of course, theoretically, you can mix up these categories to get that special flavor you need.

To be precise about how my system should (and does) look like, here is a picture:

![](https://github.com/JurajDoncevic/hdbs/blob/master/wiki/hdbs_specific.png)

The system supports **MySQL** and **PostgreSQL** databases.

# How now, brown cow?
... was the exact same thing I asked myself when I signed my thesis forms. I was in for it now!

First off - the programming language. I used _Java_ because of its portability and ability to build a full stack system if needed (library, web service, desktop app). Above all needs, I used Java because of the [Apache MetaModel library](http://metamodel.apache.org/) which was really convenient for extracting database metadata.

I also used [Apache JEXL3](http://commons.apache.org/proper/commons-jexl/), [JGraphT](https://jgrapht.org/), [ANTLR 4](http://www.antlr.org/) and [Mindfusion's JDiagram for Swing](https://www.mindfusion.eu/java-diagram.html)

The system consists of three parts: a [library](https://github.com/JurajDoncevic/hdbs/tree/master/hdbs), a [web service](https://github.com/JurajDoncevic/hdbs/tree/master/hdbsWebAPI) and a [desktop app](https://github.com/JurajDoncevic/hdbs/tree/master/hdbsClient). 

![](https://github.com/JurajDoncevic/hdbs/blob/master/wiki/hdbs_detailed.png)

The web service was created using _Java Spring Boot_. The desktop client app was created using JavaFX and a bit of Swing. The metadata database is a SQLite database. 

I made my own SQL-like query language which is defined in EBNF. A Lexer and Parser were generated using ANTLR 4. You can find more about it [here](https://github.com/JurajDoncevic/hdbs/wiki/Global-SQL).

The _library_ takes care of things like:
* query parsing and execution
* query, schema and data translation 
* global query optimization

The _web service_ represents a possible real-world use-case of the library. The web service uses RESTful principles, but itself doesn't completely follow REST guidelines due to certain specifics of the system.

The _desktop client application_ represents a more human-user-friendly environment. It 'az all tha shiny gitz 'ummies like: a display of the global schema, a text area to enter queries, a table to see query results, a list of connections and a list of global relationships.

![](https://github.com/JurajDoncevic/hdbs/blob/master/wiki/client1.png)

![](https://github.com/JurajDoncevic/hdbs/blob/master/wiki/client2.png)