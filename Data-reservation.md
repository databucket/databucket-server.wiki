# Data reservation
### Required user role: MEMBER
The **Reservation** feature must be enabled on the view.

Reserving a data row marks it as yours (you become its **owner**), so that other users and automated tests don't use it at the same time.

Reservation is most useful in buckets with the **Protect orphaned data** option enabled (see [Buckets](https://github.com/databucket/databucket-server/wiki/Buckets)). In such buckets, **MEMBER** users see only the data reserved by them, while users with the **ADMIN** role still see all data. To take another data row, a **MEMBER** reserves it.

![Reservation icon](https://github.com/databucket/databucket-server-wiki-resources/blob/master/resources/project/reservation-icon.png)

In the reservation dialog you choose:
* **Number of data rows** - how many rows to reserve at once (1 to 20),
* **Random data** - reserve randomly chosen rows instead of the first ones,
* **Target owner** - the user to reserve the data for (available only for users with the **ADMIN** role).

![Reservation form](https://github.com/databucket/databucket-server-wiki-resources/blob/master/resources/project/reservation-form.png)

Automated tests can reserve data through the API, see [Get started with API](https://github.com/databucket/databucket-server/wiki/Get-started-with-API).
