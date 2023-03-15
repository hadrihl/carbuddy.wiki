
## Create tables

```sql
create table `role` (
	id bigint not null auto_increment,
    name varchar(20) not null,
    primary key (id)
);

create table `user` (
	id bigint not null auto_increment,
    username varchar(200) not null,
    email varchar(200) not null,
    password varchar(64) not null,
    primary key (id)
);

create table `users_roles` (
	`user_id` bigint not null,
    `role_id` bigint not null,
    key `user_fk_idx` (`user_id`),
    key `role_fk_idx` (`role_id`),
    constraint `user_fk` foreign key (`user_id`) references `user` (`id`) on delete cascade
);
```
