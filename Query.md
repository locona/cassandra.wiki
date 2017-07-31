## KeySpace 作成
```
CREATE KEYSPACE DEMO WITH REPLICATION = { 'class': 'SimpleStrategy', 'replication_factor': '1' };
```

## テーブル作成
```
create table sasi(
id uuid, 
first_name  text, 
last_name text, 
age int ,
height int, 
created_at bigint, 
primary key (id));
```

## インデックス作成

```
CREATE CUSTOM INDEX ON sasi (first_name) 
USING 'org.apache.cassandra.index.sasi.SASIIndex' WITH OPTIONS = { 
'analyzer_class': 'org.apache.cassandra.index.sasi.analyzer.NonTokenizingAnalyzer', 
'case_sensitive': 'false' 
};
```

```

CREATE CUSTOM INDEX ON sasi (last_name) USING 'org.apache.cassandra.index.sasi.SASIIndex'WITH OPTIONS = {
'mode': 'CONTAINS'
};

```

```
CREATE CUSTOM INDEX ON sasi (created_at) USING 'org.apache.cassandra.index.sasi.SASIIndex' WITH OPTIONS = {'mode': 'SPARSE'};
```