# `CHAPTER 1 - TRADE-OFFS IN DATA SYSTEMS ARCHITECTURE`
<i>There are no solutions; there are only trade-offs. […] But you try to get the best trade-off you
can get, and that’s all you can hope for.  
...Thomas Sowell, interview with Fred Barnes (2005)</i>

## `Introduction`
Small amounts of data, which can be stored and processed on a single machine, are
often fairly easy to deal with.<br/>However, as the data volume or the rate of queries
grows, it needs to be distributed across multiple machines, which introduces many
challenges.

## `Operational vs Analytical Systems`
### Quick definition
* **Operational System** : Consist of the backend and the infrastructure where data is created
* **Analytical System** : Read-Only sets or copy of data (From the Operational System) that especially serve the need of business domain specialist and data analysts

Operational and Analytical systems are kept separate for good reasons. As these systems have matured, two new specialized roles
have emerged: `Data Engineers` and `Analytics Engineers`.

![alt text](../images/oltp_vs_olap.png)

### Note: 
The meaning of online in OLAP is unclear; it probably indicates
that queries are not just for predefined reports, <br/> but that analysts
use the OLAP system interactively for explorative queries.

## `Data Warehousing`
Def : Separate database system for analytics purposes.
The data warehouse contains a read-only copy of the data from all the various OLTP
systems in the company.<br/>
Data is extracted from OLTP databases (using either a periodic data dump or a continuous stream of updates),<br/> 
transformed into an analysis-friendly schema, cleaned up, and then loaded into the data warehouse.
This process of getting data into the data warehouse is known as `extract–transform–load (ETL)`.

![alt text](../images/etl_explain.png)
So basically, we have diffenrent OLTP sources and then the Data warehouse is built by : <br/>
extracting data, transforming(denormalizing it) the data extracted and finally loading it in the Data warehouse.
Sometimes the loading process and tranformation process are swapped so the `Transformation`
process is done inside the Data warehouse.

### `Fom Data Warehouse to Data Lake`
What is a Data Lake ?
It's a `response to the ideal format` of the data extracted from Operational Systems via ETL for the use of Data analysis.
A Data Warehouse often uses a `relational data model` that is queries through SQL, or using specialized BI software.
This model works well for types of queries Business Analysts need to make, but it's less well suited to the needs of data 
scientists performing tasks such as these:
* Transforming data into a form that is suitable for training an `ML model` such as `vector`, `matrix`...
* Using `natural language processing (NLP)` techniques on textual data (e.g reviews of a product) <br/>to try to extract structured information from it (e.g. the sentiment of the author, or which topics they mention).

Although there have been efforts to add ML operators to a SQL data model and build efficient ML systems on top of relational foundation, many data scientists prefer not to work in a relational database such as a data warehouse.Instead, many prefer to use `Python data analysis libraries` such as `Pandas` and `scikit-learn`, `statistical analysis languages such as R`, and distributed analytics frameworks such as `Spark`.
The difference from a data warehouse is
that a data lake simply contains files, without imposing any particular file format, data model or schema. Files in a data lake might be collections of database records,
encoded using a file format such as `Avro` or `Parquet`. Besides being
more flexible, a data lake is also often `cheaper than relational data storage`.

## `Systems of Record and Derived Data Systems`
* <i>System of Record</i> : Also known as `Source of Truth`, holds the authoritative or canonical version of data. When new data comes in, for example as an user input, it's first written here.
* <i>Derived Data System</i> : It is the result of taking existing data from another system and transforming or processing it in some way.</br>
A classic example is <i>`cache`</i> : data can be served from cache if present, but if the cache doesn't contain what you need, you can falback to the underlying database.
</br>
Other examples in this caytegory : <i>Denormalized values, indexes, materialized views, transformed data representations, and models trained on a dataset also fall into this category.</i>

But technically speaking, derived data is <i>redundant</i>, in the sense that it duplicates existing information. However, this data is often essential for getting good performance on read queries.

So from this point of view, Analytical Systems ar often Derived Data Systems cause the are the results of processing data from another systems(Also consumers of data created elsewhere).The systems of record are the **<i>Primary Databases</i>** to which data is first written, whereas the derived data systems are the indexes and caches that speed up common read operations, especially for queries that the system of record cannot answer efficiently.</br>
`Note:` A database at it own is not a Derived Data Sysem or a System of Record. <i>The distinction between this two depends not on the tools, but on the way you use it in your application.</i>

## `Cloud Versus Self-Hosting`
With anything that an organization need to do, one of the first question is whether it should be done in house or outsourced.</br> <i>That's shoud you build or should you buy ?</i>

![alt text](../images/cloud_self_hosting.png)
Simply, services in the business domain which are the core subdomain for the company should be implemented <i>`in house`</i> cause they are made for competitive purposes, whereas things that are non-core, routine, or commonplace should be left to a vendor.
</br>To give an extreme example, <i>most companies do not fabricate their own CPUs, since it is cheaper to buy them from the semiconductor manufacturers.</i>

## `Pros and Cons of Cloud Services`
### `Pros`
- <i>Cloud Services</i> help you to scale your computing resources up or down in response to change in demand .
- Outsourcing the operation of a system to a company that specializes in running it can
potentially result in better service, since the provider gains operational expertise from
providing the service to many customer .
### `Cons`
The biggest downside of a cloud service is that you have no control over it:
- If it's lacking a feature you need, all you cna do is politely ask the Vendor; whether they will add it; you generally cannot implement it yourself.
- If the service goes down, all you can do is to wait for it to recover.
- If you are using a service in a way that triggers a bug or causes performance problems, diagnosing the issus will be difficult.</br>
<i>With software that you run
yourself, you can get performance metrics and debugging information from the
operating system to help you understand its behavior, and you can look at the
server logs. With a service hosted by a vendor, you usually do not have access to
these internals.</i>
- If the service shuts down or becomes unacceptably expensive, or if the vendor changes their product in a way you don’t like, you are at their mercy; continuing
to run an old version of the software is usually not an option, so you’ll be forced
to migrate to an alternative service.

Despite all these risks, it has become more and more popular for organizations to
build new applications on top of cloud services, or to adopt a hybrid approach in
which cloud services are used for some aspects of a system. However, cloud services
will not subsume all in-house data systems. Many older systems predate the cloud,
and for any services that have specialist requirements that existing cloud services
cannot meet, `in-house systems remain necessary`. For example, very latency-sensitive
applications such as high-frequency trading require full control of the hardware.

## `Separation of Storage and Compute`
In a traditional systems architecture, the same computer is responsible for both
<i>storage (disk) and computation (CPU and RAM)</i>, but in cloud native systems, these
two responsibilities have become somewhat separated, or disaggregated: for example, S3 only stores files, and if you want to analyze that data, you will have to run the analysis code somewhere outside of S3. This implies transferring the data over the `network`.</br>
<i>`Note:` S3 is an object storage services designed for long-term storage of fairly large files, ranging from hundreds of kilobytes to several gigabytes in size. Typically used in cloud native serivces.</i>

## `Distributed Versus Single-Node Systems`
A system that involves several machines communicating via a network is called a <i>Distributed System</i>. Each of the processes participating in a distributed system is called
a <i>node</i>. You might want to use this type of system for various reasons:
- Inherent distribution
- Requests between cloud services
- Fault tolerance/high availability
- Scalability
- Latency
- Elasticity
- Specialized hardware
- Legal compliance
- Substainability

These reasons apply to both services that you write yourself (application code) andservices consisting of off-the-shelf software (such as databases)
### `Problems with Distributed Systems`
Distributed systems also have downsides. Every request and API call that traverses the network needs to deal with the possibility of failure.The network may be interupted, or the service may be overloaded or crash, and therefore any request may time out without receiving a response. In this case, we don't know whether the service received the request, and simply retrying it might not be safe.</br>

## `Microservies and Serverless`
The most common way of distributing a system across multiple machines is to divide
them into clients and servers and `let the clients make requests to the servers`. The same process may be both a <i>server</i> (handling incoming requests) and a <i>client</i> (making outbound requests to other services).</br>
This way of building application has traditionally been called a `service-oriented architecture (SOA)`; more recently, the idea has been refined into a `microservices architecture`.</br>
In a microservices architecture, a service has one <i>well-defined purpose</i>; each service exposes an API that can be called by clients via the network and each service has one team that is reponsible for its maintenance.</br>

Dividing a complex piece of Software into multiple services has several advantages: 
- each service <i>can be updated independently</i>, reducing coordination and effort among teams;
- each service <i>can be assigned the hardware resources it needs</i>;
- it common for each service to <i>have its own databases and not to share databases between services</i>;

One the other hand, having many services can itself breed complexity. Microservices are primarily a technical solution to a people problem: allowing different teams to make progress independently without having to coordinate with each other. This is valuable in a large company, but in a small company with fewer teams, using microservices is likely to be unnecessary overhead, and implementing the application in the simplest way possible is preferable.

<i>`Serverless`</i>, or <i>function as a service (FaaS)</i>, is another approach to deploying services, in which the management of the infra is outsourced to a cloud vendor. Just as cloud storage replaced capacity planning (deciding in advance how many disks to buy) with a <i>metered billing</i> model, the serverless approach is bringing metered billing to code execution: `you pay only for the time that your application code is running rather than having to provision resources in advance`. The term “serverless” can also be misleading; each serverless function execution still runs on a server, but subsequent executions might run on a different one.</br>
What’s more, infrastructure services such as `BigQuery` and various `Kafka` offerings have adopted “serverless” terminology to signal that their services autoscale and that they bill by usage rather
than machine instances.

## `Summary`
The theme of this chapter has been to understand trade-offs. That is to recognize that many questions do not have one right answer, but several possibilities that each have pros and cons. We explored some of the most important choices that affect the architecture of data systems, and we introduced terminology that will be used throughout the rest of the journey.


