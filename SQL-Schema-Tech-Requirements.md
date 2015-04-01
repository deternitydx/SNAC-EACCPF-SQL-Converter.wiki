# CPF SQL schema

1. each table contains version info.
    1. never update
    2. always insert and insert into version_history
2. each table contain cpf_id foreign key
3. Current record is where version=max(version) or current<>0
    1. use trigger as necessary to avoid lots of update on insert
    2. use a view as necessary

```
create table foo_internal (
       id int,
       cpf_id int, -- fk to cpf.id
       data text,
       version int -- fk to version_history.id, sequence is unique foreign key 
       current int -- or bool
       );

create view foo select * from foo_internal where current;

-- Use the foo view, not table foo_internal
select * cpf,foo where cpf.id=foo.cpf_id and foo.version=max(foo.version);
```