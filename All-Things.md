References & Evolving Context, Exponential growth of Nodes/Edges:

1. **Connected:** - UI/UX Web, Mobile, Data, APIs, Desktop, Console, Voice, AR/VR, ...
- Apple, Stripe, Meta <-> +[AWS](https://aws.amazon.com/solutions/case-studies) 
- Walmart <-> +[Azure](https://azure.microsoft.com/en-us/resources/customer-stories/), +[GCP](https://cloud.google.com/customers)
- Shopify, Twitter <-> +GCP
- ...
- ...
- IoT <-> +\[AWS, Azure, GCP\]
- SpaceX/STARLINK <-> +GCP

2. **Infrastructure:**
- Stateless & Stateful Apps
- Synchronous, Serving System 
- Asynchronous, Event Driven System
- Global Load Balancing, DNS-based & SDN Anycast
- Caching & CDN
- CAP Theorem
- Edge & Cloud Computing
- Availability, Regions & Zones

**1. As a service:**
![](https://github.com/ankumar/Architecture/blob/main/images/Cumulative%20CAPEX.jpg)

Source: https://www.platformonomics.com/2021/02/follow-the-capex-cloud-table-stakes-2020-retrospective/

> hyperscalers (Amazon, Google and Microsoft) have moved far outside their initial niche of standard IT infrastructure services. In addition to providing services for developers to reduce time-to-market, they have built specialist services targeted at the major technology trends such as blockchain, 5G, machine learning, artificial intelligence and digital identity. Moreover, they are adding many industry-focused solutions.

* **Cloud Native DB's**
  * **Distributed SQL** - GCP Spanner,  YugaByte DB (PostgreSQL), MariaDB SkySQL, CockroachDB, ...
  * **Key/Value** - Migrating Amazon retail services to NoSQL, **DynamoDB** ; re:Invent & Twitch Talks from Rick Houlihan 

* **IAM** 
  * https://www.okta.com/ / https://auth0.com/  
  * https://www.authorizon.com/ 
  * https://authzed.com/ 
  
* **Kubernetes**
  * [Google Cloud Run - FAQ](https://github.com/ahmetb/cloud-run-faq)
  * https://www.slim.ai/

**2. Building:**

- The bottom half of the OSI reference model?
- Compute, Network, Storage
- Connected with a kernel
Example Infrastructure:
- (Compute) Server, Operating System, Container Runtime, Process
- (Storage) 💾Disk, Database, Memory
- (Network) Load Balancer, Firewall, Network Switch, Router

-- https://github.com/kris-nova/public-speaking/blob/main/presentations/2021-infrastructure-as-software/5-what-is.zomg

[@scale](https://atscaleconference.com/)

* [LogDevice](https://logdevice.io/)
* [Mcrouter (pronounced mc router)](https://github.com/facebook/mcrouter)
* https://db.cs.cmu.edu/archived-events/

---

**1. Publications:**

* [Deployment Archetypes for Cloud Applications](https://arxiv.org/abs/2105.00560)
* [Considerations for Mandating Open Interfaces](https://www.internetsociety.org/resources/doc/2020/white-paper-considerations-for-mandating-open-interfaces/)
* [100 Year Study on AI released its 2021 Report](https://ai100.stanford.edu/)
* [Our Journey towards Data-Centric AI: A Retrospective](https://ai.stanford.edu/blog/data-centric-ai-retrospective/)
* [Architecting the Future of Software Engineering: A National Agenda for Software Engineering Research & Development](https://resources.sei.cmu.edu/library/asset-view.cfm?assetID=741193)
* [Why AI is Harder Than We Think](https://arxiv.org/abs/2104.12871)
* [Cloud Infrastructure Services: An analysis of potentially anti-competitive practices](https://www.fairsoftwarestudy.com/)
* [From Cloud Computing to Sky Computing](https://sigops.org/s/conferences/hotos/2021/papers/hotos21-s02-stoica.pdf)
* [Why Google Stores Billions of Lines of Code in a Single Repository](https://cacm.acm.org/magazines/2016/7/204032-why-google-stores-billions-of-lines-of-code-in-a-single-repository/fulltext)
* [The Datacenter as a Computer](http://bnrg.eecs.berkeley.edu/~randy/Courses/CS294.F09/wharehousesizedcomputers.pdf)
* [Fail at Scale](https://queue.acm.org/detail.cfm?id=2839461)
* [Zero downtime deployments at Facebook](https://dl.acm.org/doi/abs/10.1145/3387514.3405885)
* [Pitfalls of Anycast](https://www.usenix.org/sites/default/files/conference/protected-files/srecon17emea_slides_murali_suriar.pdf)
* [Influence of heavy-tailed distributions on load balancing](http://www.cs.cmu.edu/~harchol/ISCA15show.pdf)
* [Akamai DNS: Providing Authoritative Answers to the World’s Queries](https://groups.cs.umass.edu/ramesh/wp-content/uploads/sites/3/2020/07/sigcomm2020-final289.pdf)
* [Monarch: Google’s Planet-Scale In-Memory Time Series Database](http://www.vldb.org/pvldb/vol13/p3181-adams.pdf)
* [Read-Write Quorum Systems Made Practical](https://mwhittaker.github.io/publications/quoracle.html)
* [Zanzibar: Google’s Consistent, Global Authorization System](https://news.ycombinator.com/item?id=26980254)
* [Colossus - Google’s Storage Foundation](https://www.infoq.com/news/2021/04/google-colossus/)
* [Designing a Serverless Cloud-Native Database-as-a-Service Based on Apache Cassandra™](https://www.datastax.com/sites/default/files/content/whitepaper/files/2021-06/Astra%20Serverless%20Whitepaper_0.pdf)
* [Maglev: A Fast and Reliable Software Network Load Balancer](https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/44824.pdf)
* [Sizeless: Predicting the Optimal Size of Serverless Functions](https://se.informatik.uni-wuerzburg.de/software-engineering-group/staff/simon-eismann/?tx_extbibsonomycsl_publicationlist[action]=download&tx_extbibsonomycsl_publicationlist[controller]=Document&tx_extbibsonomycsl_publicationlist[fileName]=MIDDLEWARE2021___Sizeless.pdf&tx_extbibsonomycsl_publicationlist[intraHash]=ececf0bdbba4e0517d68cb7dba7423e6&tx_extbibsonomycsl_publicationlist[userName]=simon.eismann&cHash=dd84cf187c8303334c8f4fde69bed2a2)

---

**2. Tech Talks:**

* [Quarantine Database Tech Talks (2020)](https://www.youtube.com/playlist?list=PLSE8ODhjZXjagqlf1NxuBQwaMkrHXi-iz)
* [New Directions in Cloud Programming](https://www.youtube.com/watch?v=FeRg-7Sr1L8)

**3. More Artifacts:**

* [An Introduction to Distributed Systems](https://github.com/aphyr/distsys-class)
* [the morning paper](https://blog.acolyer.org/)
* [Marc's Blog](https://brooker.co.za/blog/)
* [Client-side load balancing technique](https://blog.twitter.com/engineering/en_us/topics/infrastructure/2019/daperture-load-balancer.html)
* [DNS based GSLB](https://dropbox.tech/infrastructure/intelligent-dns-based-load-balancing-at-dropbox)
* [Shard Manager](https://engineering.fb.com/production-engineering/scaling-services-with-shard-manager/)
* [Consensus Algorithms at Scale](https://www.planetscale.com/blog/blog-series-consensus-algorithms-at-scale-1)
* [Steve Yegge’s Google Platforms Rant](https://gist.github.com/chitchcock/1281611)
* [Excel is still going strong, just became a Turing-complete programming language!](https://www.microsoft.com/en-us/research/blog/lambda-the-ultimatae-excel-worksheet-function/)
* [The Distributed Operating System Void](https://nivenly.com/lib/2021-04-02-operating-system-interface/)
* [COSI - The Common Operating System Interface](https://docs.google.com/document/d/1OuwTSsSsIPefDViheK-nzaF9xSOg1Mn62mwR2FmGPu8/edit#heading=h.1grxkjflkt7d)
* [Micah Lerner](https://www.micahlerner.com/)
* [Metadata](http://muratbuffalo.blogspot.com/)
* [TLA+](http://lamport.azurewebsites.net/tla/tla.html)
* [The P programming language](https://github.com/p-org/P)
* [Bento - Interactive Notebook that Empowers Development Collaboration & Best Practices]( https://developers.facebook.com/blog/post/2021/09/20/eli5-bento-interactive-notebook-empowers-development-collaboration-best-practices/)