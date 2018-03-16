
mRUBiS is an internet marketplace on which users sell or auction items. It is derived from [RUBiS](http://rubis.ow2.org), which is a case study and benchmark to evaluate the performance of application design patterns and application servers and which has become a popular case study to evaluate control theoretic adaptation (cf. Patikirikorala et al. "A Systematic Survey on the Design of Self-adaptive Software Systems Using Control Engineering Approaches." In: SEAMS'12. IEEE, pp. 33-42, [Paper](http://doi.org/10.1109/SEAMS.2012.6224389)).

Since RUBiS is monolithic and just runs one shop, we added new functionalities (e.g., the pipe of filters), _modularized_ the shop to 18 components, and extended it to a marketplace that hosts arbitrarily many shops. Each of these shops consists of the 18 components and belongs to a tenant (see figure below).
All shops share the same component types but each shop has its own, individually configured components (i.e., instances of component types)  Thus, the architecture of each shop is isolated from the architectures of the other shops (cf. _multi-tenancy_). We call such isolated architectures _tenant architectures_.
While the modularization enables architectural adaptations that are otherwise not possible with the monolithic RUBiS, the multi-tenancy setting enables scaling up the system and thus the architecture of mRUBiS.


## Tenant Architecture

The architecture of an individual shop (tenant) is depicted below. Hence, when mRUBiS runs multiple of such shops, such an architecture exists for each shop independently from the other shops and architectures.

<a href="./figs/TenantArchitecture.png">![Tenant Architecture](./figs/TenantArchitecture.png "Tenant Architecture")</a>

Legend: ![Component Syntax](./figs/ComponentSyntax.png "Component Syntax")

The architecture consists of 18 components to manage
the products (`Item Management Service`),
users (`User Management Service`),
auctions and purchases (`Bid and Buy Service`),
inventory (`Inventory Service`), and
rating of users (`Reputation Service`), and
components to authenticate users (`Authentication Service`) and
to persist (`Persistence Service`) and
retrieve data (`Query Service`) from the database.

To improve the quality of the results when users search for items (i.e., products) in a shop, a pipe of filter components is used.
This pipe follows the batch sequential pipe-and-filter architectural style. It iteratively filters the list of items obtained by the `Query Service` by removing items that are not considered as relevant for the specific user and search request. In other word, the `Query Service` retrieves all items from the database, and the resulting list of items is passed along the pipe of filters while each filter removes irrelevant items from this list. Hence, the size of this list decreases with each filter that processes this list so that at the end the list contains only high-quality search results. Thus, the pipe of filters aims for improved quality of search results while performing the filtering increases the response time for the user.

The ordering of the filter components in a pipe does not influence the functionality of the search and filtering as well as the quality of the search results. Each filter component operates independently from the other filter components and its position in the pipe can be individually changed with any other filter component.

The ordering of filter components in the pipe is determined by the performance of each filter component in terms of the fraction of filtered items with respect to all items received (_selection rate_) and the _local computation time_ for filtering the items (For both metrics, we consider the moving average to address outliers). Thus, filters that perform well, that is, they filter many items in a short amount of time, are located toward the front of the pipe while filters that perform worse are located toward the end of the pipe. Thus, a criterion for ordering the filter components in the pipe is the fraction of the selection rate divided by the local computation time. A filter component with a higher fraction performs better than a filter component with a lower fraction so that the former is located before the latter in the pipe. The rationale is that filter components that perform well should process more items (i.e., they should do more work) than filter components that perform worse.

## Architecture with Multiple Tenants
When mRUBiS runs multiple (`n`) shops, a tenant architecture exists for each shop independently from the other shops and architectures. This is illustrated by the following figure.

![Multi-Tenant Architecture](./figs/MultiTenantArchitecture.png "Multi-Tenant Architecture")

## Goals
The company running mRUBiS aims for high sales volumes by achieving customer satisfaction and encouraging customers to additional purchases. Therefore, the system should be highly available and the response times should be low or at least acceptable. To reach these properties, self-adaptation should be employed to automatically repair failures (i.e., self-healing or self-repair by detecting, diagnosing, and recovering from disruptions) and improve performance (i.e., self-optimization by reconfiguring the system).
For instance, to mitigate faulty components, they can be restarted, redeployed, or replaced with alternatives.
The response time of searching for items is mainly determined by the pipe of filter components. It can be improved by reconfiguring the pipe of filter components. Changing the number of filter components and reordering them result in different performance characteristics that are exploited for self-optimization.

Particularly, a pipe whose filter components are not well-ordered based on the performance of the filter components (e.g., since the characteristics of the data has changed over time) should be adapted to re-establish the proper ordering, which eventually improves the response time of the personalized search.
Moreover, the number of filter components in a pipe can be changed. More filters results in a higher response time when searching for items but also provide a higher quality of the search results. On the other hand, reducing the number of filters reduces the response time for the search but also the quality of the search results (e.g., the results contain items that do not properly match the users' expectations and that actually should be filtered by the removed filter components).
