# CPF SQL schema

## Version implementation

1. each table contains version info.
    1. never update
    2. always insert and insert into version_history
    3. ideally, we don't need to remember to update existing "current" record (trigger?)
2. each table contains `cpf_id` foreign key
3. Current record is where version=max(version) or current<>0
    1. use trigger as necessary to avoid lots of update on insert
    2. use a view as necessary
    3. maybe simply use where clause and brute force the first implementation
4. table version_history has all version info for all users for all tables
   1. version_history has its own sequence because it is a special table

```
create table version_history (
    id int primary key default nextval('version_history_seq'),
    user int, -- fk to user.id
    date timestamp, -- now()
)



create table foo_internal (
       id int primary key default nextval('unique_id_seq'),,
       cpf_id int, -- fk to cpf.id
       data text,
       version int -- fk to version_history.id, sequence is unique foreign key 
       current int -- or bool, depending on implementation this field is optional
       );

-- Optional view to simplify queries by not requiring every where clause to use version=max(version)
create view foo select * from foo_internal where current;

-- Use the foo view, not table foo_internal
select * cpf,foo where cpf.id=foo.cpf_id and foo.version=max(foo.version);
```
